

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
    participant DB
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



### Corporate Booking Sequence Diagrams

#### Happy Path


```mermaid
sequenceDiagram
   actor User
   participant UI as Hotel/Flight Modal
   participant API
   participant DB
   participant TBO as TBO Supplier
   participant Mail as Email Service

   User->>UI: Select hotel or flight and enter traveler details
   alt Hotel
      UI->>API: Block / PreBook selected room
      API->>TBO: PreBook booking code
      TBO-->>API: Confirmed booking code and price
   else Flight
      UI->>API: FareQuote selected itinerary
      API->>TBO: FareQuote with TraceId and ResultIndex
      TBO-->>API: Verified fare
   end
   UI->>API: Save pending booking and staged supplier payload
   API->>DB: Create Booking(status=PENDING, paymentStatus=PENDING)
   DB-->>API: bookingId
   API-->>UI: Pending booking saved

   User->>UI: Confirm corporate checkout
   UI->>API: POST /api/checkout(bookingId)
   API->>DB: Transaction: update Company, insert WalletLedger, complete Payment, create Invoice, update Booking
   DB-->>API: Payment committed and Booking(status=BOOKING)
   alt Hotel
      API->>TBO: Book with staged guest payload
      TBO-->>API: BookingId and confirmation number
   else Flight non-LCC
      API->>TBO: Book with passengers
      TBO-->>API: BookingId and PNR
      API->>DB: Update Booking with supplier reference before ticketing
      API->>TBO: Ticket using BookingId and PNR
      TBO-->>API: Ticket confirmation
   else Flight LCC
      API->>TBO: Ticket directly with passengers and SSR
      TBO-->>API: Ticket confirmation
   end
   API->>DB: Update Booking with supplier confirmation and CONFIRMED status
   API->>Mail: Schedule booking confirmation
   Note over API,DB: Zoho invoice issue email is sent after asynchronous invoice sync
   API-->>UI: Confirmed booking and supplier reference
   UI-->>User: Show confirmation
```

#### Failure and Recovery Path


```mermaid
sequenceDiagram
   actor User
   participant UI as Hotel/Flight Modal
   participant API as Checkout API
   participant DB
   participant TBO as TBO Supplier
   participant Cron as Reconciliation Cron
   participant Wallet as Company Wallet / Zaakpay

   User->>UI: Confirm corporate checkout
   UI->>API: POST /api/checkout with bookingId
   API->>DB: Update Company wallet and persist WalletLedger, Payment, Invoice and Booking
   API->>TBO: Submit post-payment booking/ticket request
   alt Definitive supplier rejection with no booking created
      TBO-->>API: Explicit rejection
      API->>DB: Update Booking to BOOKING_FAILED and Payment to refund pending
      API->>Wallet: Refund full corporate charge
      Wallet-->>API: Refund result
      API->>DB: Update Payment and Invoice as refunded, or record refund failure
      API-->>UI: Return bookingFailed and refund outcome
      Note over UI: Show failed booking and refund outcome without marking it confirmed
   else Ticket API fails or its result is uncertain
      TBO-->>API: Ticket request fails or times out
      API->>DB: Update Booking with ticketing-pending/manual-review marker
      API-->>UI: Return bookingProcessing/manual-review outcome
      Note over UI: Show processing or manual-review state without claiming a refund
   else Failure after reservation but before ticket submission
      API->>TBO: Submit cancellation and check status
      alt Cancellation confirmed
         TBO-->>API: Cancellation complete
         API->>Wallet: Refund using stable idempotency key
         Wallet-->>API: Refund result
         API->>DB: Update Booking, Payment and WalletLedger with cancellation/refund outcome
         API-->>UI: Return cancellation and refund outcome
      else Cancellation pending or status unavailable
         TBO-->>API: Pending/unknown
         API->>DB: Keep Booking in BOOKING and do not refund
         API-->>UI: Show pending/manual review
         Note over UI: Display pending supplier cancellation without showing a refund as complete
         Cron->>DB: Claim CancellationRequest
         Cron->>TBO: Poll saved cancellation request ID
         TBO-->>Cron: Final cancellation status
         opt Cancellation confirmed
            Cron->>Wallet: Retry idempotent refund / wallet credit
            Wallet-->>Cron: Refund result
            Cron->>DB: Update CancellationRequest, Booking, Payment, Invoice and WalletLedger
         end
      end
   else Hotel response or local persistence is uncertain
      TBO-->>API: Timeout, unknown result, or local save failure
      API->>DB: Update Booking to keep BOOKING and store client reference/known supplier ID
      API-->>UI: Return bookingProcessing/manual-review outcome
      Note over UI: Show pending/manual review without showing a refund as complete
      Cron->>DB: Find hotel recovery marker in Booking
      Cron->>TBO: GetBookingDetail when numeric BookingId is known
      alt Supplier booking is confirmed
         TBO-->>Cron: Confirmed booking details
         Cron->>DB: Update Booking with recovered supplier reference and CONFIRMED status
      else Supplier booking is cancelled with refund authority
         TBO-->>Cron: Cancelled booking or completed cancellation status
         Cron->>Wallet: Issue idempotent refund / wallet credit
         Wallet-->>Cron: Refund result
         Cron->>DB: Update Booking, Payment, Invoice and WalletLedger with cancellation/refund outcome
      else Supplier result cannot be verified
         TBO-->>Cron: Unknown or no booking ID available
         Cron->>DB: Update Booking with manual-review marker and no refund
      end
   end
```

### Corporate Customer-Requested Cancellation

```mermaid
sequenceDiagram
    actor User
    participant UI as Trips / Cancellation Dialog
    participant API as Cancellations API
    participant DB
    participant TBO as TBO Supplier
    participant Cron as Reconciliation Cron
    participant Wallet as Company Wallet

    User->>UI: Request cancellation
    UI->>API: GET /api/cancellations?bookingId={bookingId}
    API->>DB: Read Booking to verify ownership and confirmed status
    alt Hotel
        API->>API: Estimate refund from saved cancellation policy
    else Flight
        API->>TBO: GetCancellationCharges
        TBO-->>API: Refund estimate and cancellation fee
    end
    API-->>UI: Show estimated refund and fee
    Note over UI: Display the quote and hotel-estimate disclaimer when present, then wait for user confirmation and a reason
    User->>UI: Confirm quote and reason
    UI->>API: POST /api/cancellations with bookingId, quote and reason
    API->>API: Revalidate quote, then create CancellationRequest with SUBMITTING status
    API->>TBO: Submit supplier cancellation
    alt No usable supplier ChangeRequestId
        TBO-->>API: Error or inconclusive response
        API->>DB: Update CancellationRequest to MANUAL_REVIEW and do not refund
        API-->>UI: Show manual review
    else Supplier returns ChangeRequestId
        TBO-->>API: ChangeRequestId
        API->>DB: Create/update CancellationRequest with supplier, request ID, quote and PENDING status
        API->>TBO: Get cancellation status
        alt Cancellation completed
            TBO-->>API: Status=2 and final refund details when available
            API->>DB: Claim CancellationRequest finalization
            API->>Wallet: Credit approved refund, capped at payment amount
            API->>DB: Insert WalletLedger CREDIT and update Payment to REFUNDED
            API->>DB: Update Booking and Invoice to CANCELLED
            API-->>UI: Show cancellation and wallet refund result
        else Cancellation pending or status unavailable
            TBO-->>API: Pending / status unavailable
            API-->>UI: Show cancellation pending with no refund yet
            Cron->>DB: Claim pending CancellationRequest
            Cron->>TBO: Poll saved ChangeRequestId
            TBO-->>Cron: Final supplier status and refund amount
            alt Cancellation completed
                Cron->>Wallet: Credit company wallet once
                Cron->>DB: Insert WalletLedger and update Payment, Booking, Invoice and CancellationRequest
            else Still pending
                Cron->>DB: Keep CancellationRequest pending for next poll
            end
        end
    end
```
