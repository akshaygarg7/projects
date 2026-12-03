
### Hotel Happy Path


```mermaid
sequenceDiagram
    actor User
    participant UI as Hotel Booking Modal
    participant API
    participant DB
    participant TBO as TBO Hotel API
    participant Pay as Zaakpay
    participant Mail as Confirmation Email Worker

    User->>UI: Select room and enter guest details
    UI->>API: POST /api/tbo-hotels action=block
    API->>TBO: Validate booking code and price
    TBO-->>API: Confirmed booking code and price
    API-->>UI: Return confirmed code, price and guest validation requirements
    Note over UI: Validate required PAN or passport details, update the displayed price and cancellation terms without a blocking price prompt, then assemble the guest and room payload
    UI->>API: POST /api/bookings with pending booking and staged guest payload
    API->>DB: Create Booking(status=PENDING, paymentStatus=PENDING)
    DB-->>API: Booking record created
    API-->>UI: Return bookingId
    Note over UI: Store bookingId and show pending confirmation. Optionally PATCH /api/profile if save-to-profile is selected, then show checkout
    User->>UI: Pay for booking
    UI->>API: POST /api/checkout(bookingId)
    API->>DB: Insert Payment(status=PENDING)
    API->>Pay: Create Zaakpay order
    Pay-->>API: Checkout URL / merchant transaction ID
    API->>DB: Save Payment.orderId
    API-->>UI: Return paymentUrl and paymentPayload or checkoutUrl
    Note over UI,Pay: Submit the returned form payload or navigate to checkoutUrl
    Pay-->>API: Signed successful-payment webhook
    API->>DB: Transaction: update Booking PENDING to BOOKING and Payment to COMPLETED
    Note over API,DB: Both state changes commit or roll back together
    API->>DB: Update Booking with stable supplier client reference
    API->>TBO: Book with staged payload and client reference
    TBO-->>API: BookingId and confirmation details
    API->>DB: Update Booking with supplier reference/PNR, CONFIRMED status and no staged payload
    API->>DB: Upsert Invoice(status=PAID) by bookingId
    API->>Mail: Schedule confirmation email separately
    Note over DB,Pay: Gateway order creation and TBO booking are external calls, outside DB transactions
    API-->>Pay: 303 redirect to /payment/success with bookingId
    Pay-->>UI: Return browser to GoRASA payment status page
    loop Poll until payment and booking reach a terminal state
        UI->>API: GET /api/payment-status/:bookingId
        API-->>UI: Return payment and booking status
    end
    UI-->>User: Show confirmed hotel booking
```


#### Hotel Database State Map

| Event | `Booking` | `Payment` | `Invoice` | Atomicity |
|---|---|---|---|---|
| Save guests and supplier payload | `PENDING`, `paymentStatus=PENDING` | Not created by this request | — | Booking and staged payload saved in one create |
| Start checkout | Remains `PENDING` | Insert `PENDING`, then attach Zaakpay `orderId` | — | Payment insert/order create/orderId update are separate steps |
| Successful webhook | `PENDING → BOOKING`, `paymentStatus=COMPLETED` | `COMPLETED` | — | Booking claim and Payment update share one DB transaction |
| TBO confirms | `BOOKING → CONFIRMED`, supplier ref/PNR saved; staged payload removed | `COMPLETED` | Upsert `PAID` by unique `bookingId` | Supplier call, Booking update, and invoice upsert are not one transaction |
| Definite TBO rejection | `BOOKING → BOOKING_FAILED` (then cancelled/refunded if refund succeeds) | `REFUNDED` or `REFUND_FAILED` | No retail invoice | Refund is external; on success local Payment/Booking updates share a DB transaction |
| Failed gateway payment | Remains `PENDING`, `paymentStatus=FAILED` | `FAILED` | — | Payment and booking paymentStatus updates share a DB transaction |
| Supplier response/local outcome uncertain | Keep `BOOKING` for reconciliation/manual review | Do not refund automatically | No retail invoice until confirmed | Persist known supplier IDs/state separately; reconcile before refund |

### Hotel Failure and Recovery


```mermaid
sequenceDiagram
    actor User
    participant UI as Hotel Booking Modal
    participant API as Checkout/Webhook
    participant DB as GoRASA Database
    participant Pay as Zaakpay
    participant TBO as TBO Hotel API
    participant Cron as Reconciliation Cron

    User->>UI: Pay for staged hotel booking
    UI->>API: POST /api/checkout with bookingId
    API->>DB: Insert Payment(status=PENDING)
    API->>Pay: Create Zaakpay order
    Pay-->>API: Checkout URL and merchant transaction ID
    API->>DB: Save Payment.orderId
    API-->>UI: Return paymentUrl/paymentPayload or checkoutUrl
    Note over UI,Pay: Submit the returned form payload or navigate to checkoutUrl
    alt Payment fails
        Pay->>API: POST /api/webhooks/zaakpay with failed payment result
        API->>DB: Update Payment to FAILED and Booking paymentStatus to FAILED
    else Payment succeeds
        Pay->>API: POST /api/webhooks/zaakpay with successful payment result
        API->>DB: Transaction: update Payment to COMPLETED and claim Booking as BOOKING
        API->>TBO: Submit hotel booking with stable client reference
        alt Definite TBO rejection
            TBO-->>API: Explicit booking rejection
            API->>DB: Update Booking to BOOKING_FAILED with safe-to-refund marker
            API->>Pay: Initiate full refund (outside DB transaction)
            Pay-->>API: Refund result
            API->>DB: Update Payment to REFUNDED or REFUND_FAILED
        else TBO confirms booking and local save succeeds
            TBO-->>API: BookingId and confirmation details
            API->>DB: Update Booking with supplier reference and CONFIRMED status
        else TBO confirms booking but local save fails
            TBO-->>API: BookingId and confirmation details
            API->>DB: Retry updating Booking with supplier confirmation
            API->>TBO: Request cancellation if save still fails
            TBO-->>API: Cancellation request ID
            API->>TBO: Check cancellation status
            alt Cancellation confirmed
                TBO-->>API: Cancellation complete
                API->>Pay: Initiate refund after supplier cancellation is confirmed
                Pay-->>API: Refund result
                API->>DB: Update Booking and Payment with cancellation/refund outcome
            else Cancellation pending or unknown
                TBO-->>API: Pending/unknown
                API->>DB: Keep Booking in BOOKING and save known IDs without refund
                Cron->>DB: Find hotel recovery marker in Booking
                Cron->>TBO: Poll cancellation or get booking details by numeric BookingId
                TBO-->>Cron: Supplier status
                alt Supplier booking confirmed
                    Cron->>DB: Update Booking with recovered supplier reference and CONFIRMED status
                else Cancellation confirmed with refund authority
                    Cron->>Pay: Retry refund with recovery idempotency key
                    Pay-->>Cron: Refund result
                    Cron->>DB: Update Booking and Payment with CANCELLED/refund outcome
                else No BookingId or status remains unknown
                    Cron->>DB: Update Booking with manual-review state and no refund
                end
            end
        else TBO response is inconclusive
            TBO-->>API: Timeout or malformed response
            API->>DB: Keep Booking in BOOKING and record outcome unknown
            Note over API,Pay: Do not refund while supplier outcome is unknown.
            Note over API,DB: Automatic detail lookup requires a numeric TBO BookingId.
        end
    end
    API-->>Pay: 303 redirect to /payment/success or /payment/failed with bookingId
    Pay-->>UI: Return browser to payment result page
    Note over UI: Failure page shows the failure/retry state while supplier/refund reconciliation continues in the backend when needed
    opt Webhook result redirects to /payment/success?bookingId
        Note over UI: Read bookingId and start payment-status polling
        loop Poll while booking/payment is still processing
            UI->>API: GET /api/payment-status/:bookingId
            API-->>UI: Return payment and booking status
        end
    end
```



#### Hotel cancellation



```mermaid
sequenceDiagram
    actor User
    participant UI as Trips / Cancellation Dialog
    participant API as Cancellations API
    participant DB 
    participant TBO as TBO Hotel API
    participant Cron as Reconciliation Cron
    participant Pay as Zaakpay

    User->>UI: Request cancellation
    UI->>API: GET /api/cancellations?bookingId={bookingId}
    API->>DB: Read Booking to verify ownership and status
    API->>API: Estimate refund from saved hotel cancellation policy
    API-->>UI: Show estimated refund and fee
    Note over UI: Display the estimate and hotel-policy disclaimer, then wait for user confirmation and a reason
    User->>UI: Confirm cancellation and reason
    UI->>API: POST /api/cancellations with bookingId, quote and reason
    API->>API: Revalidate quote and create CancellationRequest(SUBMITTING)
    API->>TBO: Send hotel cancellation request
    alt TBO does not return a usable request ID
        TBO-->>API: Error or inconclusive response
        API->>DB: Update CancellationRequest to MANUAL_REVIEW
        API-->>UI: Cancellation outcome unknown with no refund issued
    else TBO returns change-request ID
        TBO-->>API: ChangeRequestId
        API->>DB: Create/update CancellationRequest with ID, supplier, quote and PENDING status
        API->>TBO: Get cancellation status
        alt Cancellation status is complete
            TBO-->>API: Status=2, actual refund and cancellation fee
            API->>DB: Claim CancellationRequest finalization
            API->>Pay: Issue idempotent refund up to amount paid
            Pay-->>API: Refund result
            API->>DB: Update Booking and Payment with cancelled/refund outcome
            API-->>UI: Show cancellation and refund result
        else Cancellation still pending or status lookup fails
            TBO-->>API: Pending or status unavailable
            API-->>UI: Show cancellation pending with no refund yet
            Note over UI: Display pending status and make clear that no refund has been issued
            Cron->>DB: Claim pending CancellationRequest
            Cron->>TBO: Poll saved ChangeRequestId
            TBO-->>Cron: Final status and actual refund details
            alt Cancellation completed
                Cron->>Pay: Retry idempotent refund
                Pay-->>Cron: Refund result
                Cron->>DB: Update Booking, Payment and CancellationRequest with cancelled/refund state
            else Still pending
                Cron->>DB: Keep CancellationRequest pending for next poll
            end
        end
    end
```

### End-to-End Flight Flow


### Flight Failure and Recovery

### Flight cancellation
