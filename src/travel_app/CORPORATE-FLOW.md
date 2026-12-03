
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
   API->>DB: Transaction: debit wallet, ledger, completed Payment, PENDING invoice
   DB-->>API: Payment committed; Booking(status=BOOKING)
   alt Hotel
      API->>TBO: Book with staged guest payload
      TBO-->>API: BookingId and confirmation number
   else Flight non-LCC
      API->>TBO: Book with passengers
      TBO-->>API: BookingId and PNR
      API->>DB: Persist supplier reference before ticketing
      API->>TBO: Ticket using BookingId and PNR
      TBO-->>API: Ticket confirmation
   else Flight LCC
      API->>TBO: Ticket directly with passengers and SSR
      TBO-->>API: Ticket confirmation
   end
   API->>DB: Save supplier confirmation; mark Booking CONFIRMED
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
   UI->>API: POST /api/checkout(bookingId)
   API->>DB: Debit wallet and persist payment/invoice
   API->>TBO: Submit post-payment booking/ticket request
   alt Definitive supplier rejection; no booking exists
      TBO-->>API: Explicit rejection
      API->>DB: Mark BOOKING_FAILED and refund pending
      API->>Wallet: Refund full corporate charge
      Wallet-->>API: Refund result
      API->>DB: Mark payment/invoice refunded, or record refund failure
      API-->>UI: Show failed booking and refund result
   else Ticket API fails or its result is uncertain
      TBO-->>API: Ticket request fails or times out
      API->>DB: Keep BOOKING with ticketing-pending/manual-review marker
      API-->>UI: Do not refund or cancel automatically
   else Failure after reservation but before ticket submission
      API->>TBO: Submit cancellation and check status
      alt Cancellation confirmed
         TBO-->>API: Cancellation complete
         API->>Wallet: Refund using stable idempotency key
         Wallet-->>API: Refund result
         API->>DB: Mark booking cancelled and record refund outcome
      else Cancellation pending or status unavailable
         TBO-->>API: Pending/unknown
         API->>DB: Keep booking in BOOKING; do not refund
         API-->>UI: Show pending/manual review
         Cron->>DB: Claim pending cancellation record
         Cron->>TBO: Poll saved cancellation request ID
         TBO-->>Cron: Final cancellation status
         opt Cancellation confirmed
            Cron->>Wallet: Retry idempotent refund / wallet credit
            Wallet-->>Cron: Refund result
            Cron->>DB: Finalize cancellation and refund state
         end
      end
   else Hotel response or local persistence is uncertain
      TBO-->>API: Timeout, unknown result, or local save failure
      API->>DB: Keep BOOKING and store client reference/known supplier ID
      API-->>UI: No refund; reconciliation/manual review
      Cron->>DB: Find hotel recovery marker
      Cron->>TBO: GetBookingDetail when numeric BookingId is known
      alt Supplier booking is confirmed
         TBO-->>Cron: Confirmed booking details
         Cron->>DB: Recover supplier reference and mark CONFIRMED
      else Supplier booking is cancelled with refund authority
         TBO-->>Cron: Cancelled booking or completed cancellation status
         Cron->>Wallet: Issue idempotent refund / wallet credit
         Wallet-->>Cron: Refund result
         Cron->>DB: Mark CANCELLED and record refund outcome
      else Supplier result cannot be verified
         TBO-->>Cron: Unknown or no booking ID available
         Cron->>DB: Keep manual-review marker; no refund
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
    UI->>API: GET /api/cancellations?bookingId
    API->>DB: Verify ownership and confirmed booking
    alt Hotel
        API->>API: Estimate refund from saved cancellation policy
    else Flight
        API->>TBO: GetCancellationCharges
        TBO-->>API: Refund estimate and cancellation fee
    end
    API-->>UI: Show estimated refund and fee
    User->>UI: Confirm quote and reason
    UI->>API: POST /api/cancellations with confirmed quote
    API->>API: Revalidate quote; create CancellationRequest(SUBMITTING)
    API->>TBO: Submit supplier cancellation
    alt No usable supplier ChangeRequestId
        TBO-->>API: Error or inconclusive response
        API->>DB: Mark MANUAL_REVIEW; do not refund
        API-->>UI: Show manual review
    else Supplier returns ChangeRequestId
        TBO-->>API: ChangeRequestId
        API->>DB: Persist supplier, request ID, quote; status=PENDING
        API->>TBO: Get cancellation status
        alt Cancellation completed
            TBO-->>API: Status=2 and final refund details when available
            API->>DB: Claim cancellation finalization
            API->>Wallet: Credit approved refund, capped at payment amount
            API->>DB: Write WalletLedger CREDIT and mark Payment REFUNDED
            API->>DB: Mark Booking CANCELLED; mark Invoice CANCELLED
            API-->>UI: Show cancellation and wallet refund result
        else Cancellation pending or status unavailable
            TBO-->>API: Pending / status unavailable
            API-->>UI: Show cancellation pending; no refund yet
            Cron->>DB: Claim pending cancellation request
            Cron->>TBO: Poll saved ChangeRequestId
            TBO-->>Cron: Final supplier status and refund amount
            alt Cancellation completed
                Cron->>Wallet: Credit company wallet once
                Cron->>DB: Write ledger; finalize payment, booking, invoice, request
            else Still pending
                Cron->>DB: Keep request pending for next poll
            end
        end
    end
```

