# GoRASA Retail Booking Flow — Architecture Reference

> **Last updated:** 2026-12-03 (post-payment flight ticketing, multi-leg itineraries, and Zoho invoice sync)
> Retail here means an authenticated user without a `companyId`.

---

## Table of Contents

1. [End-to-End Hotel Non-CORP Flow](#1-end-to-end-hotel-non-corp-flow)
2. [Hotel Happy Path](#hotel-happy-path)
3. [Hotel Failure and Recovery](#hotel-failure-and-recovery)
4. [End-to-End Flight Non-CORP Flow](#4-end-to-end-flight-non-corp-flow)
5. [Standard Checkout and Invoice Lifecycle](#5-standard-checkout-and-invoice-lifecycle)
6. [Customer-Requested Cancellations](#customer-requested-cancellations)

---

## 1. End-to-End Hotel Non-CORP Flow

For a user without a `companyId`, the room is pre-booked and its supplier booking payload is saved with a pending local booking. The user pays through the configured standard gateway (Zaakpay by default); only after successful payment does the webhook create the supplier booking.

### Step-by-Step (5 phases)

```
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 1: SEARCH                                                     │
│  User → /hotels → CitySearchDropdown(mode="hotel") → /api/cities/tbo │
│  → /api/tbo-hotels (action=search) → tbo-hotel-client.searchHotels() │
│  → TBO Search + hotel images + calculatePrice() markup               │
│  → Returns: hotel list with marked-up prices                         │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 2: PRE-BOOK (Block)                                           │
│  HotelBookingModal → /api/tbo-hotels (action=block)                  │
│  → tbo-hotel-client.preBook(bookingCode) → TBO PreBook               │
│  → Returns confirmed booking code, price/tax, cancellation deadline, │
│     and guest validation requirements                                │
│  → User is prompted if the pre-book price changed                    │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 3: SAVE PENDING BOOKING                                       │
│  HotelBookingModal → POST /api/bookings                              │
│  → Creates Booking with type=HOTEL, marked-up price, original price, │
│     markup/promo, PNR, dates, room and post-payment supplier payload  │
│  → status: PENDING; paymentStatus: PENDING                            │
│  → UI shows booking details and proceeds to checkout                  │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 4: STANDARD PAYMENT CHECKOUT                                  │
│  CheckoutButton → POST /api/checkout { bookingId, gateway }          │
│  → Route validates state and expiry; staged hotel payload is required│
│  → Applies eligible discounts (bounded by markup) to saved price     │
│  → createCheckout() creates Payment(status=PENDING) and Zaakpay order│
│  → Browser redirects to the returned gateway checkout URL            │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 5: PAYMENT RESULT & TBO BOOK                                  │
│  Zaakpay → /api/webhooks/zaakpay                                     │
│  → Success: Payment=COMPLETED; atomically claim staged hotel booking │
│  → Call TBO Book; success saves TBO ID and sets Booking=CONFIRMED    │
│  → Send confirmation email only after supplier confirmation          │
│  → Failure: Payment=FAILED; booking paymentStatus=FAILED             │
│  → Definite supplier failure triggers a full payment refund           │
│  → Uncertain supplier result stays BOOKING; no automatic refund       │
└──────────────────────────────────────────────────────────────────────┘
```

### Hotel Happy Path

```mermaid
sequenceDiagram
    actor User
    participant UI as Hotel Booking Modal
    participant API as GoRASA API
    participant DB as GoRASA Database
    participant Pay as Zaakpay
    participant TBO as TBO Hotel API
    participant Mail as Email Service

    User->>UI: Select room and enter guest details
    UI->>API: Block / PreBook room
    API->>TBO: Validate booking code and price
    TBO-->>API: Confirmed booking code and price
    UI->>API: Save pending booking and staged guest payload
    API->>DB: Create Booking(status=PENDING, paymentStatus=PENDING)
    DB-->>UI: bookingId
    User->>UI: Pay for booking
    UI->>API: POST /api/checkout(bookingId)
    API->>DB: Create pending Payment and Zaakpay order
    API-->>Pay: Redirect user to payment
    Pay-->>API: Successful payment webhook
    API->>DB: Mark Payment COMPLETED; claim Booking as BOOKING
    API->>TBO: Book using staged payload and stable client reference
    TBO-->>API: BookingId and confirmation details
    API->>DB: Save supplier reference; mark Booking CONFIRMED
    API->>DB: Create PAID retail invoice from captured payment
    API->>Mail: Send booking confirmation
    API-->>UI: Payment and booking confirmed
    UI-->>User: Show confirmed hotel booking
```

### Hotel Failure and Recovery

Refunds are issued for definite supplier rejection or after TBO cancellation is confirmed. A timeout or unknown supplier outcome remains pending/manual review and is not automatically refunded.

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
        API->>DB: Mark Payment FAILED; keep Booking unpaid
        API-->>UI: Show payment failure; no supplier booking or refund
    else Payment succeeds
        Pay-->>API: Successful payment webhook
        API->>DB: Mark Payment COMPLETED; claim Booking as BOOKING
        API->>TBO: Submit hotel booking with stable client reference
        alt Definite TBO rejection
            TBO-->>API: Explicit booking rejection
            API->>DB: Mark BOOKING_FAILED and refund pending
            API->>Pay: Initiate idempotent full refund
            Pay-->>API: Refund result
            API->>DB: Record REFUNDED or REFUND_FAILED
        else TBO confirms booking; local save succeeds
            TBO-->>API: BookingId and confirmation details
            API->>DB: Save supplier reference; mark CONFIRMED
        else TBO confirms booking; local save fails
            TBO-->>API: BookingId and confirmation details
            API->>DB: Retry saving confirmation
            API->>TBO: Request cancellation if save still fails
            TBO-->>API: Cancellation request ID
            API->>TBO: Check cancellation status
            alt Cancellation confirmed
                TBO-->>API: Cancellation complete
                API->>Pay: Initiate idempotent refund
                Pay-->>API: Refund result
                API->>DB: Record cancelled booking and refund outcome
            else Cancellation pending or unknown
                TBO-->>API: Pending/unknown
                API->>DB: Keep BOOKING; save known IDs; do not refund
                API-->>UI: Show pending/manual review
                Cron->>DB: Find hotel recovery marker
                Cron->>TBO: Poll cancellation or get booking details by numeric BookingId
                TBO-->>Cron: Supplier status
                alt Supplier booking confirmed
                    Cron->>DB: Recover supplier reference and mark CONFIRMED
                else Cancellation confirmed with refund authority
                    Cron->>Pay: Retry idempotent refund
                    Pay-->>Cron: Refund result
                    Cron->>DB: Record CANCELLED and refund outcome
                else No BookingId or status remains unknown
                    Cron->>DB: Keep manual-review state; no refund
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

### Non-CORP Payment Notes

- Standard checkout currently uses the booking's saved price; checkout does not call TBO to revalidate it.
- `Pay Later` leaves the booking pending. Checkout rejects expired bookings and marks them `EXPIRED`.
- A failed gateway payment marks `paymentStatus` as `FAILED`; the webhook leaves the booking status `PENDING`.
- Successful payment triggers TBO Book; confirmation email is sent only after TBO confirms.
- A definite TBO booking rejection triggers a full refund. If the supplier outcome is uncertain, the booking remains in `BOOKING` and no refund is issued until cancellation or absence is established.
- If TBO’s response is lost before GoRASA receives a numeric BookingId, the hotel detail API cannot automatically look it up by client reference; that case remains manual review.
- Corporate wallet/ledger and company invoice terms do not apply to retail. Retail's paid invoice and Zoho sync are described in section 5.

### Customer-Requested Cancellations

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
        API-->>UI: Cancellation outcome unknown; no refund issued
    else TBO returns change-request ID
        TBO-->>API: ChangeRequestId
        API->>DB: Persist ID, supplier, and confirmed quote; status=PENDING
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
            API-->>UI: Show cancellation pending; no refund yet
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

#### Flight cancellation

- The cancellation quote calls TBO `GetCancellationCharges` for each supplier booking ID and aggregates the refund/fee for a multi-leg itinerary. The confirmed quote is refreshed and checked when the customer submits the request.
- GoRASA submits a cancellation for each supplier booking ID, persists the returned change-request IDs and quote, then checks each supplier status. The booking stays pending and no refund is issued until every leg is confirmed cancelled.
- Reconciliation polls the saved IDs. Once all legs are cancelled, finalization refunds the captured Zaakpay payment and updates booking/invoice state. A partial/unknown supplier result or missing request ID is held for review without refund.

## 4. End-to-End Flight Non-CORP Flow

The flight modal uses the same staged-booking pattern as hotels: it verifies fares before payment, stores the supplier payload locally, and sends Book/Ticket requests only after the payment webhook succeeds.

```text
1. SEARCH
   /flights → POST /api/tbo (search) → TBO flight results and marked-up fares

2. FARE QUOTE
   FlightBookingModal → POST /api/tbo (fare-quote) for each selected leg
   → Save quoted fare/fare breakdown; prompt before accepting a changed fare

3. SAVE PENDING BOOKING
   POST /api/bookings → Booking(status=PENDING, paymentStatus=PENDING)
   → metadata.postPaymentFlight holds TraceId/ResultIndex, passenger payload,
     fare breakdown, LCC SSR selections, and each return-itinerary leg

4. STANDARD CHECKOUT
   POST /api/checkout → validate pending/unexpired booking and saved payload
   → Apply saved discounts, create pending Payment and Zaakpay order
   → Browser redirects to gateway; no TBO booking is sent yet

5. PAYMENT WEBHOOK
   Zaakpay success → mark Payment COMPLETED and claim Booking as BOOKING
   → completePostPaymentFlightBooking() starts supplier fulfillment

6. SUPPLIER BOOK/TICKET
   Non-LCC: TBO Book → persist BookingId/PNR → TBO Ticket
   LCC: TBO Ticket directly with selected SSR
   Return itinerary: process each leg and retain the supplier references/PNRs

7. CONFIRMATION
   Save ticket references/passenger details → Booking=CONFIRMED
   → Create local PAID retail invoice and send booking confirmation
```

Passenger fare breakdown is retained and applied to each return leg. LCC selections may include baggage, meals, seats, and special services. Final ticketing/SSR support is determined by the selected itinerary and TBO response.
For a multi-leg return booking, the current finalizer forwards selected SSR data with the first leg's ticket request only.

### Flight Failure and Recovery

- A definite rejection before any reservation is created is marked `BOOKING_FAILED` and is eligible for a full gateway refund.
- If a non-LCC reservation exists but ticketing fails, the booking and supplier reference remain in `BOOKING` for manual/reconciliation review; the current finalizer does not automatically cancel or refund that ticketing-API failure.
- If a reservation exists and the failure occurs before ticket submission (for example, a post-book fare/schedule change), the finalizer submits cancellation and checks the supplier status. Refund is allowed only after cancellation is confirmed.
- Timeouts, malformed responses, partial return-itinerary fulfillment, or unknown supplier status remain pending/manual review without an automatic refund.

## 5. Standard Checkout and Invoice Lifecycle

- `/api/checkout` routes users with `companyId` to corporate wallet checkout; retail users use the configured gateway (`Zaakpay` by default). Checkout authenticates the user and validates booking state/expiry. Hotel/flight bookings must include the staged post-payment supplier payload unless already supplier-confirmed.
- Standard checkout uses the locally saved price; its current revalidation helper returns that saved price and does not call TBO. Fare verification happens in the hotel PreBook or flight FareQuote step.
- On a successful Zaakpay webhook, payment and booking state are updated transactionally before the hotel/flight finalizer runs. Hotel and flight local invoices are created as `PAID` only after a paid booking is supplier-confirmed.
- `GET /api/cron/create-invoices` also syncs eligible individual invoices to Zoho, creates/gets an individual customer by email, links the Zoho invoice to the local record, verifies totals, and sends the invoice-issued email. Failed provider sync remains visible for retry.
- Corporate wallet debit/invoice terms, company customer mapping, and corporate Zoho payment handling are documented in `CORPORATE-FLOW.md`; these do not apply to retail checkout.

### Implementation References

| File | Responsibility |
|---|---|
| `src/components/HotelBookingModal.tsx` | Hotel PreBook, staged guest payload, retail checkout |
| `src/components/FlightBookingModal.tsx` | FareQuote, passenger/SSR data, and one-/return-leg payload |
| `src/app/api/checkout/route.ts` | Standard gateway checkout and Zaakpay order creation |
| `src/lib/payment/payment-service.ts` | Zaakpay webhook, payment state, refund handling, and finalizer dispatch |
| `src/lib/complete-post-payment-hotel.ts` | Post-payment hotel booking and recovery |
| `src/lib/complete-post-payment-flight.ts` | Post-payment flight Book/Ticket and recovery |
| `src/lib/individual-booking-invoice.ts` | Retail paid invoice creation after supplier confirmation |
| `src/app/api/cron/create-invoices/route.ts` | Retail/corporate Zoho invoice sync and issue email |
