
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

