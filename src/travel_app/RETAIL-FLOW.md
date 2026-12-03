
### Hotel Happy Path
```mermaid
sequenceDiagram
    actor User
    participant UI as Hotel Booking Modal
    participant API as GoRASA API
    participant DB as GoRASA Database
    participant TBO as TBO Hotel API
    participant Pay as Zaakpay
    participant Mail as Confirmation Email Worker

    User->>UI: Select room and enter guest details
    UI->>API: Block / PreBook room
    API->>TBO: Validate booking code and price
    TBO-->>API: Confirmed booking code and price
    UI->>API: Save pending booking and staged guest payload
    API->>DB: Create Booking(status=PENDING, paymentStatus=PENDING)
    DB-->>UI: bookingId
    User->>UI: Pay for booking
    UI->>API: POST /api/checkout(bookingId)
    API->>DB: Insert Payment(status=PENDING)
    API->>Pay: Create Zaakpay order
    Pay-->>API: Checkout URL / merchant transaction ID
    API->>DB: Save Payment.orderId
    API-->>UI: Redirect to Zaakpay
    Pay-->>API: Signed successful-payment webhook
    API->>DB: In a transaction claim Booking PENDING to BOOKING and mark Payment COMPLETED
    Note over API,DB: Both state changes commit or roll back together
    API->>DB: Persist stable supplier client reference
    API->>TBO: Book with staged payload and client reference
    TBO-->>API: BookingId and confirmation details
    API->>DB: Save supplier reference and PNR, mark Booking CONFIRMED, remove staged payload
    API->>DB: Upsert retail Invoice(status=PAID) by bookingId
    API->>Mail: Schedule confirmation email separately
    Note over DB,Pay: Gateway order creation and TBO booking are external calls, outside DB transactions
    API-->>UI: Payment and booking confirmed
    UI-->>User: Show confirmed hotel booking
```

#### Atomicity and Idempotency

- **Atomic payment claim:** The success webhook updates `Booking` and `Payment` in one Prisma transaction. A conditional `Booking.status=PENDING` update claims finalization; only the request that updates one row proceeds to TBO. A duplicate success webhook cannot claim the same pending booking again.
- **Not end-to-end atomic:** Zaakpay order creation, TBO Book, local confirmation persistence, invoice creation, and email delivery are separate operations. A database transaction cannot roll back a gateway order or supplier booking. The flow therefore persists state and uses recovery/manual-review paths for uncertain outcomes.
- **Supplier correlation:** Before TBO Book, the finalizer saves a stable `postPaymentClientReferenceId` and sends it with the supplier request. It supports request correlation, but does not guarantee exactly-once TBO booking or automatic lookup if TBO returns no numeric BookingId.
- **Invoice idempotency:** After supplier confirmation, retail invoice creation uses an upsert keyed by the unique `bookingId`. If the booking is already confirmed, a repeated finalizer can retry the missing invoice without creating a second invoice.
- **Checkout boundary:** The `Payment(PENDING)` insert, Zaakpay order creation, and subsequent `orderId` update are sequential rather than one transaction. A failure can leave a pending Payment without a saved order ID, or an external order without its local ID. Repeating checkout rejects an already-completed payment but replaces a prior non-completed Payment; it is not an idempotent request keyed by a client idempotency token.
- **Refund boundary:** A hotel supplier failure refund is a Zaakpay call followed by local payment/booking updates; the provider call cannot be part of the database transaction. The post-payment hotel rejection path does not pass an explicit refund idempotency key, so uncertain refund outcomes require careful reconciliation.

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

Refund attempts follow a definite supplier rejection or confirmed TBO cancellation. A timeout or unknown supplier outcome remains pending/manual review and is not automatically refunded.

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
    UI->>API: POST /api/checkout
    API->>DB: Create pending payment and order
    API-->>Pay: Redirect to gateway
    alt Payment fails
        Pay-->>API: Failed payment webhook
        API->>DB: Mark Payment FAILED and keep Booking unpaid
        API-->>UI: Show payment failure without supplier booking or refund
    else Payment succeeds
        Pay-->>API: Successful payment webhook
        API->>DB: Mark Payment COMPLETED and claim Booking as BOOKING
        API->>TBO: Submit hotel booking with stable client reference
        alt Definite TBO rejection
            TBO-->>API: Explicit booking rejection
            API->>DB: Mark BOOKING_FAILED and safe-to-refund marker
            API->>Pay: Initiate full refund (outside DB transaction)
            Pay-->>API: Refund result
            API->>DB: Record REFUNDED or REFUND_FAILED
        else TBO confirms booking and local save succeeds
            TBO-->>API: BookingId and confirmation details
            API->>DB: Save supplier reference and mark CONFIRMED
        else TBO confirms booking but local save fails
            TBO-->>API: BookingId and confirmation details
            API->>DB: Retry saving confirmation
            API->>TBO: Request cancellation if save still fails
            TBO-->>API: Cancellation request ID
            API->>TBO: Check cancellation status
            alt Cancellation confirmed
                TBO-->>API: Cancellation complete
                API->>Pay: Initiate refund after supplier cancellation is confirmed
                Pay-->>API: Refund result
                API->>DB: Record cancelled booking and refund outcome
            else Cancellation pending or unknown
                TBO-->>API: Pending/unknown
                API->>DB: Keep BOOKING and save known IDs without refund
                API-->>UI: Show pending/manual review
                Cron->>DB: Find hotel recovery marker
                Cron->>TBO: Poll cancellation or get booking details by numeric BookingId
                TBO-->>Cron: Supplier status
                alt Supplier booking confirmed
                    Cron->>DB: Recover supplier reference and mark CONFIRMED
                else Cancellation confirmed with refund authority
                    Cron->>Pay: Retry refund with recovery idempotency key
                    Pay-->>Cron: Refund result
                    Cron->>DB: Record CANCELLED and refund outcome
                else No BookingId or status remains unknown
                    Cron->>DB: Keep manual-review state without refund
                end
            end
        else TBO response is inconclusive
            TBO-->>API: Timeout or malformed response
            API->>DB: Keep BOOKING and record outcome unknown
            Note over API,Pay: Do not refund while supplier outcome is unknown.
            API-->>UI: Show pending/manual review
            Note over API,DB: Automatic detail lookup requires a numeric TBO BookingId.
        end
    end
```


#### Hotel cancellation

This sequence covers confirmed, paid hotel bookings. An unpaid `PENDING` hold is cancelled locally without a supplier cancellation or refund.

The customer first reviews the cancellation estimate based on the policy saved with the booking. The supplier's completed cancellation status provides the final refund amount. A cancellation request is saved before contacting TBO; once TBO returns a change-request ID, that ID and the confirmed quote are persisted before the first status poll.

```mermaid
sequenceDiagram
    actor User
    participant UI as Trips / Cancellation Dialog
    participant API as Cancellations API
    participant DB as GoRASA Database
    participant TBO as TBO Hotel API
    participant Cron as Reconciliation Cron
    participant Pay as Zaakpay

    User->>UI: Request cancellation
    UI->>API: GET /api/cancellations?bookingId
    API->>DB: Verify ownership and booking status
    API->>API: Estimate refund from saved hotel cancellation policy
    API-->>UI: Show estimated refund and fee
    User->>UI: Confirm cancellation and reason
    UI->>API: POST /api/cancellations with quote
    API->>API: Revalidate quote and create CancellationRequest(SUBMITTING)
    API->>TBO: Send hotel cancellation request
    alt TBO does not return a usable request ID
        TBO-->>API: Error or inconclusive response
        API->>DB: Mark MANUAL_REVIEW
        API-->>UI: Cancellation outcome unknown with no refund issued
    else TBO returns change-request ID
        TBO-->>API: ChangeRequestId
        API->>DB: Persist ID, supplier, and confirmed quote with status PENDING
        API->>TBO: Get cancellation status
        alt Cancellation status is complete
            TBO-->>API: Status=2, actual refund and cancellation fee
            API->>DB: Claim finalization
            API->>Pay: Issue idempotent refund up to amount paid
            Pay-->>API: Refund result
            API->>DB: Mark booking cancelled and save refund outcome
            API-->>UI: Show cancellation and refund result
        else Cancellation still pending or status lookup fails
            TBO-->>API: Pending or status unavailable
            API-->>UI: Show cancellation pending with no refund yet
            Cron->>DB: Claim pending cancellation request
            Cron->>TBO: Poll saved ChangeRequestId
            TBO-->>Cron: Final status and actual refund details
            alt Cancellation completed
                Cron->>Pay: Retry idempotent refund
                Pay-->>Cron: Refund result
                Cron->>DB: Finalize cancelled booking and refund state
            else Still pending
                Cron->>DB: Keep request pending for next poll
            end
        end
    end
```

- Hotel cancellation quotes shown before confirmation are estimates; TBO's completed status supplies the final refunded amount and fee.
- Zaakpay refunds are capped at the payment amount and keyed by the cancellation request ID to make retries idempotent.
- A refund failure remains `REFUND_FAILED` and is retried by reconciliation; it is not presented as a successful refund.
- If TBO accepts a cancellation but GoRASA never receives a change-request ID, automatic status polling is not possible. The request is sent to manual review without issuing a refund.


### End-to-End Flight Flow


### Flight Failure and Recovery

### Flight cancellation
