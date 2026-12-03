# GoRASA CORP Booking Flow — Architecture Reference

> Single source of truth for the corporate (B2B) end-to-end booking system.
> Covers Hotel + Flight flows from search through TBO API → GoRASA DB → Corporate Checkout → Invoice.
> **Last updated:** 2026-12-03 (multi-leg flight fulfillment and Zoho invoice lifecycle)
> Historical supplier test results are reference snapshots, not current live-provider verification; the flow below reflects the current implementation.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [End-to-End Hotel CORP Flow](#2-end-to-end-hotel-corp-flow)
3. [End-to-End Flight CORP Flow](#3-end-to-end-flight-corp-flow)
4. [Data Flow Diagram](#4-data-flow-diagram)
5. [Corporate Checkout Deep Dive](#5-corporate-checkout-deep-dive)
   - [Corporate Customer-Requested Cancellation](#corporate-customer-requested-cancellation)
6. [Verification and Current Constraints](#6-verification-and-current-constraints)
7. [Voucher Handling](#7-voucher-handling)
8. [Data Model](#8-data-model)
9. [Recommendations](#9-recommendations)
10. [File Map](#10-file-map)

---

## 1. Architecture Overview

### Dual Endpoint Architecture (TBO Hotel API)

| Endpoint Group | Base URL | Purpose |
|---|---|---|
| **Search/PreBook** | `https://affiliate.tektravels.com/HotelAPI` | Hotel search, city lookup, pre-book |
| **Book/Voucher/Cancel** | `https://HotelBE.tektravels.com/hotelservice.svc/rest` | Hotel booking, voucher, cancellation |
| **Flight API** | `https://api.tektravels.com/BookingEngineService_Air/AirService.svc/rest` | Flight search, FareQuote, Book, Ticket |
| **Static Data** | `http://api.tbotechnology.in/TBOHolidays_HotelAPI` | Hotel codes, city lists, hotel details |

### Corporate User Flow Summary

```
User (with companyId) → Search → PreBook/FareQuote → Save pending booking →
Corporate Checkout (wallet debit + local invoice) → TBO Book/Ticket →
Confirmation; Zoho invoice sync/issue runs asynchronously
```

### Corporate Account Rules

- Company wallet and credit limit are checked together; the wallet is debited at checkout.
- Corporate discounts come from active `CorporateRate` rules and stack with promo/admin discounts, capped by the booking markup.
- Invoice due date uses `Company.paymentTermsDays` (checkout fallback: 45 days).

---

## 2. End-to-End Hotel CORP Flow

### Step-by-Step (Payment-first phases)

```
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 1: SEARCH                                                     │
│  User → /hotels → CitySearchDropdown(mode="hotel") → /api/cities/tbo │
│  → /api/tbo-hotels (action=search)                                   │
│  → tbo-hotel-client.searchHotels()                                   │
│    → resolveHotelCodes() → TBO GetHotelCodeList                      │
│    → TBO Search (affiliate.tektravels.com)                           │
│    → fetchHotelImages() (parallel)                                   │
│    → toDisplay() with calculatePrice() markup                        │
│  → Returns: hotel list with marked-up prices                         │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 2: PRE-BOOK (Block)                                           │
│  HotelBookingModal → /api/tbo-hotels (action=block)                  │
│  → tbo-hotel-client.preBook(bookingCode)                             │
│  → TBO PreBook (affiliate.tektravels.com)                            │
│  → Returns: confirmedBookingCode, netAmount, roomRate, roomTax,      │
│     validationInfo (PAN/passport requirements),                       │
│     lastCancellationDeadline, taxBreakup                             │
│  → If isPriceChanged: prompt user to accept new price                │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 3: SAVE PENDING BOOKING                                       │
│  HotelBookingModal → POST /api/bookings                              │
│  → Creates Booking record:                                           │
│     type: "HOTEL"                                                    │
│     itemName: hotel.name                                             │
│     price: hotel.price (marked-up)                                   │
│     originalPrice: room.totalFare (raw TBO)                          │
│     markupAmount: hotel.price - room.totalFare                       │
│     metadata: { hotelCode, roomName, postPaymentBook }                │
│     status: "PENDING"                                                │
│     paymentStatus: "PENDING"                                         │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 4: CORPORATE CHECKOUT                                         │
│  HotelBookingModal → handleCorporateConfirm()                        │
│  → POST /api/checkout { bookingId }                                  │
│  → Transaction: wallet debit, completed Payment, PENDING Invoice     │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 5: TBO BOOK, CONFIRMATION & INVOICE                           │
│  → After payment, call TBO Book (HotelBE) with staged guest payload   │
│  → On TBO success, save supplierBookingRef/confirmationNo and mark   │
│    Booking "CONFIRMED"; definite failure can be refunded              │
│  → Unknown supplier outcome stays "BOOKING" for reconciliation        │
│  → Local corporate Invoice remains PENDING with dueDate              │
│  → Zoho invoice creation/issue email runs asynchronously             │
│  → UI shows: booking confirmation, invoice number,                   │
│     corporate discount, remaining wallet balance                     │
└──────────────────────────────────────────────────────────────────────┘
```

### Historical Verified Hotel Booking Results

| Hotel | BookingId | ConfirmationNo | RoomRate | Tax | NetAmount | Status |
|---|---|---|---|---|---|---|
| Fairmont The Palm | 2165349 | 7393315967034 | ₹20,041.11 | ₹4,756.43 | ₹24,655.88 | Confirmed |
| Astoria Hotel | 2165370 | 7132452512436 | ₹4,678.46 | ₹1,134.02 | ₹5,783.32 | Confirmed |
| Lotus Grand Hotel | 2165375 | 7272102692029 | ₹5,758.24 | ₹1,351.84 | ₹7,066.64 | Confirmed |
| Cert Case 1 (Domestic 1A) | 2165799 | — | — | — | — | Confirmed |
| Cert Case 3 (Domestic 2R) | 2165800 | — | — | — | — | Confirmed |
| Cert Case 5 (Intl 1A) | 2165801 | — | — | — | — | Confirmed |

### Recorded TBO Hotel Certification Cases (Session 38)

| Case | Type | Rooms | Pax | Status |
|---|---|---|---|---|
| 1 | Domestic | Room 1 | 1 Adult | ✅ BookingId 2165799 |
| 2 | Domestic | Room 1 | 2 Adults + 2 Children | ✅ Search works |
| 3 | Domestic | 2 Rooms | 1 Adult each | ✅ BookingId 2165800 |
| 4 | Domestic | Room 1 + Room 2 | 1A+2C / 2A | ✅ Search works |
| 5 | International | Room 1 | 1 Adult | ✅ BookingId 2165801 |
| 6 | International | Room 1 | 2 Adults + 2 Children | ✅ Search works |
| 7 | International | 2 Rooms | 1 Adult each | ✅ Search works |
| 8 | International | Room 1 + Room 2 | 1A+2C / 2A | ✅ Search works |

### Multi-Room Booking Support (Session 38)

`HotelBookingModal` now supports multi-room bookings:
- Accepts `rooms[]` and `roomConfigs[]` props
- `roomPassengers` state tracks passengers per room
- `hotelRoomsDetails` builder creates TBO-compliant multi-room request
- Each room gets its own passenger form in the booking modal

---

## 3. End-to-End Flight CORP Flow

### Step-by-Step (6 phases)

```
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 1: SEARCH                                                     │
│  User → /flights → CitySearchDropdown(mode="flight") → airport list  │
│  → /api/tbo (action=search)                                          │
│  → tbo-flight-client.searchFlights()                                 │
│    → TBO Search (api.tektravels.com)                                 │
│    → toDisplay() with calculatePrice() markup                        │
│  → Returns: flight list with marked-up prices                        │
│  → Verified: 111 flights found (DEL→MAA)                             │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 2: FARE QUOTE (Price Verification)                            │
│  FlightBookingModal → /api/tbo (action=fare-quote)                   │
│  → tbo-flight-client.getFareQuote(traceId, resultIndex)              │
│  → TBO FareQuote (api.tektravels.com)                                │
│  → Returns: confirmed fare, isPriceChanged, updated traceId          │
│  → If isPriceChanged: dialog to accept/cancel                        │
│  → Verified: ₹10,100 confirmed                                      │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 3: SAVE PENDING BOOKING                                       │
│  FlightBookingModal → POST /api/bookings                             │
│  → Saves passenger, fare/fare-breakdown, TraceId, ResultIndex,        │
│     SSR selections and each return-itinerary leg                     │
│  → status: PENDING; paymentStatus: PENDING                           │
│  → No TBO Book or Ticket request is sent before payment              │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 4: CORPORATE CHECKOUT                                         │
│  FlightBookingModal → POST /api/checkout                              │
│  → Deduct wallet/credit, write ledger, completed Payment, and invoice  │
│  → Booking enters BOOKING while supplier fulfillment runs             │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 5: TBO BOOK AND TICKET (AFTER PAYMENT)                        │
│  → One-way: non-LCC Book then Ticket; LCC Ticket directly             │
│  → Return itinerary: process each leg, retaining each BookingId/PNR    │
│  → LCC ticket request includes selected SSR (return: first leg only)  │
│  → On success, save supplier reference(s) and mark CONFIRMED          │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  PHASE 6: CONFIRMATION                                               │
│  → Return booking reference(s)/PNR(s); send booking confirmation      │
│  → Zoho invoice sync/issue email runs separately                      │
└──────────────────────────────────────────────────────────────────────┘
```

### Historical Verified Flight Booking Result

| Flight | Route | BookingId | PNR | Fare | Status |
|---|---|---|---|---|---|
| Air India 2885 | DEL→MAA (Jul 30) | 2165345 | 98NLJB | ₹10,100 | ✅ Ticketed |

### Flight vs Hotel Key Differences

| Aspect | Flight | Hotel |
|---|---|---|
| Price verification | FareQuote per selected itinerary leg | PreBook (block action) |
| Booking steps | Per leg: Book → Ticket (non-LCC); Ticket directly (LCC) | Book (1 step, IsVoucherBooking) |
| LCC handling | Skip Book, go directly to Ticket | N/A |
| SSR add-ons | Baggage, meals, seats, and special services where selected (LCC) | N/A |
| Voucher | N/A | GenerateVoucher (post-book) |
| Cancel flow | Via TBO SendChangeRequest | Via TBO SendChangeRequest |

---

## 4. Data Flow Diagram

### System-Level Data Flow

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   USER       │     │   GoRASA         │     │   TBO API        │
│   (Browser)  │     │   (Next.js)      │     │   (Supplier)     │
└──────┬──────┘     └────────┬─────────┘     └────────┬─────────┘
       │                     │                         │
       │  1. Search          │                         │
       │────────────────────>│  2. Auth + Search       │
       │                     │────────────────────────>│
       │                     │  3. Results             │
       │                     │<────────────────────────│
       │  4. Display         │                         │
       │<────────────────────│                         │
       │                     │                         │
       │  5. Select room/    │                         │
       │     flight          │                         │
       │────────────────────>│  6. PreBook/FareQuote   │
       │                     │────────────────────────>│
       │                     │  7. Confirmed price     │
       │                     │<────────────────────────│
       │  8. Price shown     │                         │
       │<────────────────────│                         │
       │                     │                         │
      │  9. Enter details   │                         │
      │     + Confirm       │                         │
      │────────────────────>│                         │
      │                     │  10. Save PENDING      │
      │                     │      booking + payload │
      │                     │───┐                     │
      │                     │   │ Booking record      │
      │                     │<──┘                     │
      │  11. Corporate      │                         │
      │      Checkout       │                         │
      │────────────────────>│                         │
      │                     │  12. Verify company +  │
      │                     │      calculate amount  │
      │                     │───┐                     │
      │                     │<──┘                     │
      │                     │  13. Transaction:      │
      │                     │      - Deduct wallet   │
      │                     │      - WalletLedger    │
      │                     │      - Payment         │
      │                     │      - PENDING invoice │
      │                     │───┐                     │
      │                     │<──┘                     │
      │                     │  14. Book/Ticket TBO   │
      │                     │────────────────────────>│
      │                     │  15. BookingId / PNR   │
      │                     │<────────────────────────│
      │                     │  16. Confirm booking   │
      │                     │      or refund/recover │
      │                     │                         │
      │  17. Confirmation   │                         │
      │      + Invoice #    │                         │
      │<────────────────────│                         │
```

### Database Write Map

| Phase | Table | Operation | Key Fields |
|---|---|---|---|
| Save booking | `Booking` | INSERT | type, itemName, price, staged supplier payload, companyId, markupAmount |
| Checkout | `Company` | UPDATE | walletBalance (decrement) |
| Checkout | `WalletLedger` | INSERT | type=DEBIT, amount, balanceAfter, referenceType=BOOKING |
| Checkout | `Booking` | UPDATE | paymentStatus=COMPLETED; supplier-backed booking remains PENDING until finalization claims BOOKING |
| Checkout | `Payment` | INSERT | amount, method=corporate_wallet, gateway=corporate |
| Checkout | `Invoice` | INSERT | companyId, bookingId, local number, amount, taxAmount, totalAmount, status=PENDING, dueDate |
| Supplier finalization | `Booking` | UPDATE | supplierBookingRef, PNR/confirmationNo, status=CONFIRMED |
| Invoice sync | `Invoice` | UPDATE | Zoho invoice number/ID/provider/URL; invoice issue email tracked separately |

---

## 5. Corporate Checkout Deep Dive

### Source: `src/app/api/checkout/route.ts`

### Flow Diagram

```
POST /api/checkout { bookingId }
        │
        ▼
┌─ Auth check ─────────────────────────┐
│ getCurrentUser() → must have user    │
└──────────────────────────────────────┘
        │
        ▼
┌─ Booking validation ─────────────────┐
│ - Booking exists                     │
│ - status === "PENDING"               │
│ - Not expired (expiresAt check)      │
│ - Has supplierBookingRef or staged  │
│   post-payment hotel/flight payload  │
└──────────────────────────────────────┘
        │
        ▼
┌─ Corporate path (user.companyId) ────┐
│ 1. Company lookup + isActive check   │
│ 2. Get corporate discount:           │
│    category = HOTEL | FLIGHT | ALL   │
│    remainingMarkup = max(0,          │
│      markupAmount - promoCost)       │
│    → getCorporateDiscount()          │
│    → reads CorporateRate table       │
│ 3. Calculate final amount:           │
│    promoDiscount = promoCost         │
│    corporateDiscount = from step 2   │
│    adminDiscount = discountApplied   │
│    totalDiscount = sum (capped at    │
│      markup if markup > 0)           │
│    finalAmount = price - totalDiscount│
│ 4. Calculate markup/tax allocation:  │
│    Checkout uses the saved booking   │
│    price; IGST_RATE is 18%           │
│    Remaining markup is tax-inclusive │
│    and the payable total stays the   │
│    discounted booking price         │
│ 5. Wallet check:                     │
│    available = walletBalance +       │
│      creditLimit                     │
│    if available < payable → 400      │
│ 6. Set due date:                     │
│    dueDate = now + paymentTermsDays  │
│    (45-day fallback)                 │
│ 7. Transaction (prisma.$transaction):│
│    a. Company: walletBalance -= payable│
│    b. WalletLedger: DEBIT entry      │
│    c. Booking: paymentStatus=COMPLETED,│
│       staged bookings remain PENDING │
│       corporateDiscount, totalDiscount│
│    d. Payment: corporate_wallet,     │
│       status=COMPLETED               │
│    e. Local invoice: PENDING with    │
│       payment terms/due date         │
│ 8. Claim hotel/flight as BOOKING     │
│ 9. Submit TBO booking/ticket request │
│ 10. On success, mark CONFIRMED and   │
│     schedule booking confirmation    │
│ 11. On definite failure, refund; on │
│     uncertain result, hold for review│
└──────────────────────────────────────┘
```

### Corporate Invoice Lifecycle (Zoho)

- Checkout records the company-wallet debit and a completed `Payment`, but creates the corporate `Invoice` as `PENDING` with its due date. The invoice is not marked paid merely because checkout used the wallet.
- Checkout currently uses `IGST_RATE = 18`; remaining markup is treated as an inclusive-tax fee line for Zoho. `Company.taxRate` remains in the schema but is not read by this checkout path. Zoho selects CGST+SGST for UP billing state and IGST otherwise.
- The authenticated `/api/cron/create-invoices` job syncs recent `PENDING`, `OVERDUE`, and `PAID` invoices to Zoho. It reuses/creates the Zoho customer mapping, creates an idempotent invoice, verifies the Zoho total against the local total, then stores the external invoice ID/provider, Zoho invoice number, and URL.
- Corporate invoice sync can also be started by an admin through `/api/invoices/:id/sync` with provider `zoho`; the `mark_paid` action records an external customer payment and only then marks the local invoice paid.
- Invoice-issued email is sent after the Zoho invoice is linked. The cron tracks its send time and retries failures. Zoho API configuration or total mismatches fail sync visibly for retry/investigation.
- `BillingCustomerMapping` stores the company-to-Zoho customer ID; `Invoice.externalInvoiceProvider`, `externalInvoiceId`, and `url` store the provider link.

### Corporate Booking Sequence Diagrams

#### Happy Path

Supplier booking and ticketing happen only after the corporate wallet debit and payment/invoice transaction succeeds.

```mermaid
sequenceDiagram
   actor User
   participant UI as Hotel/Flight Modal
   participant API as GoRASA API
   participant DB as GoRASA Database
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

Refund only when the supplier definitively rejected the booking or cancellation is confirmed. Unknown supplier outcomes remain pending/manual review and are not automatically refunded.

```mermaid
sequenceDiagram
   actor User
   participant UI as Hotel/Flight Modal
   participant API as Checkout API
   participant DB as GoRASA Database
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

This sequence covers a confirmed corporate hotel or flight booking. The supplier's completed cancellation status controls the final refund amount. Corporate refunds are credited to the company wallet and recorded in `WalletLedger`; they are not sent to the employee's payment card.

```mermaid
sequenceDiagram
    actor User
    participant UI as Trips / Cancellation Dialog
    participant API as Cancellations API
    participant DB as GoRASA Database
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

- Hotel quotes are policy-based estimates; TBO supplies the final refund amount after cancellation completes. Flight quotes are fetched per supplier booking ID and aggregated for multi-leg bookings.
- Multi-leg flight cancellation submits a request for each supplier booking ID and reconciliation waits for every saved change-request status before completing the wallet refund.
- The wallet credit is capped at the captured corporate payment amount and is transactionally paired with a `WalletLedger` credit.
- If the refund transaction fails, the request remains `REFUND_FAILED` for reconciliation; a completed supplier cancellation is not reported as a successful refund.
- An unpaid pending hold is cancelled locally without a supplier cancellation or wallet refund.

### Discount Stacking (DISC-05 Enforcement)

```
Total discount = promoCost + corporateDiscount + adminDiscount
Clamped: totalDiscount ≤ markupAmount (never exceeds markup)

finalAmount = max(0, booking.price - totalDiscount)
```

### Example: Fairmont The Palm Corporate Checkout

```
Booking price (marked-up):     ₹24,655.88
Original TBO room rate:        ₹20,041.11
Markup:                        ₹4,614.77

Assume corporate discount:     5% → ₹1,232.79
Promo/admin discount:          ₹0
Remaining markup/fee:          ₹3,381.98

Checkout payable:               ₹23,423.09
Local Invoice.amount:           ₹20,041.11
Local Invoice.taxAmount:        ₹3,381.98 (remaining markup/fee line)
Local Invoice.totalAmount:      ₹23,423.09

Wallet deduction:               ₹23,423.09
```

Zoho receives the remaining markup/fee as an 18%-taxed inclusive line item, so the tax is not added on top of the checkout payable. The `taxAmount` value returned by the checkout API is the extracted 18/118 tax portion; the local invoice field stores the full remaining markup/fee line:

```
Remaining markup/fee:          ₹3,381.98
Extracted 18/118 tax portion:    ₹515.90
```

---

## 6. Verification and Current Constraints

### Historical CLI Validation Snapshots

The following supplier results are historical test evidence and do not assert current provider availability:

| Component | Historical result |
|---|---|
| Hotel booking | 6 confirmed in recorded test session (3 Dubai + 3 certification) |
| Multi-room hotel cases | 8 certification scenarios recorded |
| Flight search | 111 DEL→MAA results recorded |
| Flight FareQuote/ticket | ₹10,100 quote; BookingId 2165345, PNR 98NLJB |
| Hotel supplier routing | Search/PreBook via affiliate endpoint; Book/Voucher/Cancel via HotelBE |

Current code paths such as wallet checkout, Zoho invoice sync, discount caps, and supplier recovery are described above; this historical test table is not a test result for those paths.

### Current Constraints and Configuration

| Follow-up | Priority | Details |
|---|---|---|
| Voucher generation environment behavior | Low | Prior TBO test runs reported "Booking under cancellation." Voucher generation is manual and non-blocking; verify provider behavior per environment. |
| Invoice tax configuration | Medium | Zoho sync requires configured HSN/SAC and tax IDs; corporate billing state selects CGST+SGST for UP or IGST otherwise. |
| Checkout price refresh | Informational | Checkout uses the saved price; hotel PreBook and flight FareQuote perform supplier price verification before saving. |
| Staged-booking guard | Implemented | Checkout requires either a supplier reference or the staged post-payment payload for hotel/flight booking. |
| Multi-currency support | Low | All amounts in INR. International bookings may need currency conversion. |
| Cancellation refund flow | Implemented | Corporate refunds return to the company wallet; pending TBO cancellation requests are polled by reconciliation. |
| Company domain assignment | Informational | Admins can manage `Company.domain`; automatic user-company assignment by email domain is not implemented. |
| Corporate rate management UI | Low | `CorporateRate` rules are read by pricing, but the B2B admin screen does not manage those rule rows. |

---

## 7. Voucher Handling

### Current Implementation

In `src/lib/tbo-hotel-client.ts`:
```typescript
export async function bookHotel(params) {
  const req: TBOHotelBookRequest = {
    IsVoucherBooking: true,  // ← Already set
    ...
  };
}
```

The user can request a voucher from the confirmed booking UI. It calls `POST /api/tbo-hotels` with `action: "generate-voucher"` and the TBO booking ID. Voucher generation is not automatically run during post-payment booking finalization.

### Voucher Provider Behavior

**Observed in prior test runs:** TBO returned `"Booking under cancellation"` when voucher generation was attempted.

This is a provider/environment outcome; confirm current test and production behavior with TBO rather than assuming it is universal.

Voucher failure is non-fatal to the confirmed booking. The user can retry the manual action; automatic retries/status tracking are not implemented.

### Recommendation

1. Treat voucher failure as non-fatal; the UI reports that the voucher is unavailable.
2. Consider a `voucherStatus` field on Booking if operational tracking is needed:
   - `PENDING` — voucher not yet generated
   - `GENERATED` — voucher successfully generated
   - `FAILED` — generation failed (retry possible)
   - `NOT_APPLICABLE` — booking type doesn't support vouchers

---

## 8. Data Model

### Key Tables (from `prisma/schema.prisma`)

#### Company
```prisma
model Company {
  id              String          @id @default(cuid())
  name            String
  domain          String?
  walletBalance   Float           @default(0)
  creditLimit     Float           @default(0)
  discountRate    Float           @default(0)
  taxRate         Float           @default(0)
  paymentTermsDays Int            @default(30)
  isActive        Boolean         @default(true)
  corporateRates  CorporateRate[]
  employees       User[]
  invoices        Invoice[]
  walletLedger    WalletLedger[]
}
```

#### CorporateRate
```prisma
model CorporateRate {
  id            String   @id @default(uuid())
  companyId     String
  category      String   @default("ALL")   // HOTEL | FLIGHT | ALL
  destination   String?
  discountType  String                      // FLAT | PERCENT
  discountValue Float
  maxDiscount   Float?
  isActive      Boolean  @default(true)
}
```

#### Booking (corporate-relevant fields)
```prisma
model Booking {
  companyId         String?
  corporateDiscount Float    @default(0)
  totalDiscount     Float    @default(0)
  supplierBookingRef String?
  baseRate          Float?
  markupAmount      Float?
  metadata          Json?
}
```

#### Invoice
```prisma
model Invoice {
  companyId               String?   // null for retail
  bookingId               String    @unique
  number                  String    @unique
  amount                  Float
  taxAmount               Float     @default(0)
  totalAmount             Float
  status                  String    @default("PENDING")
  dueDate                 DateTime?
  paidAt                  DateTime?
  paidAmount              Float?
  externalInvoiceProvider String?
  externalInvoiceId       String?
  url                     String?
}
```

`BillingCustomerMapping` persists the Zoho customer ID per company/provider. Invoice states also include `OVERDUE`, `CANCELLED`, and `REFUNDED`; failed refunds are tracked on `Payment`.

#### WalletLedger
```prisma
model WalletLedger {
  companyId     String
  type          String          // CREDIT | DEBIT
  amount        Float
  balanceAfter  Float
  referenceType String?         // BOOKING | TOPUP | REFUND
  referenceId   String?         // bookingId or admin-topup id
  description   String?
  performedBy   String?         // userId who performed the action
}
```

---

## 9. Recommendations

### High Priority

1. **Checkout price refresh**
   - Current behavior uses the saved price at checkout; hotel PreBook and flight FareQuote verify supplier pricing before the booking is saved.
   - If checkout-time revalidation is introduced later, require explicit customer acceptance of any changed price before charging.

2. **Cancellation → company wallet refund**
   - Implemented: corporate cancellation refunds credit `Company.walletBalance` and write a `WalletLedger` credit; reconciliation retries pending outcomes.

3. **Invoice tax amount accuracy**
   - Configure Zoho HSN/SAC and tax IDs and keep company billing state/GST details current.
   - Zoho sync verifies the provider invoice total against the local invoice total; investigate any mismatch rather than treating sync as complete.

### Medium Priority

4. **Corporate booking approval workflow**
   - For large amounts, add an approval step before wallet deduction.
   - Company admin receives notification, approves/rejects.
   - Booking stays in PENDING_APPROVAL status until approved.

5. **Monthly invoice consolidation**
   - Admin consolidation is available through `POST /api/admin/invoices/consolidate`; confirm its operational billing policy before using it as the customer billing model.

6. **Corporate rate management UI**
   - Admin UI to manage `CorporateRate` entries per company.
   - Support category-specific rates (HOTEL vs FLIGHT vs ALL).
   - Support destination-specific rates.

7. **Credit limit enforcement**
   - Current: `creditLimit` is added to wallet balance for available balance check.
   - Enhancement: Track credit utilization separately. Add `creditUsed` field to Company.
   - When wallet hits 0, start using credit. Track outstanding credit balance.

### Low Priority

8. **Company.domain auto-assignment**
   - The company domain field is admin-managed; automatically linking users by email domain is not implemented.
   - Add domain matching and an explicit assignment policy only if automatic enrollment is desired.

9. **Multi-currency invoices**
   - Support USD/EUR/AED for international bookings.
   - Store `currency` on Invoice, use exchange rates from pricing-service.

10. **Audit trail for corporate actions**
    - Log all corporate booking actions: who booked, who approved, who cancelled.
    - Extend `WalletLedger` or create separate `CorporateAuditLog` table.

---

## 10. File Map

### Core Booking Flow

| File | Purpose |
|---|---|
| `src/lib/tbo-hotel-client.ts` | Hotel API client (search, preBook, bookHotel, generateVoucher, cancel) |
| `src/lib/tbo-flight-client.ts` | Flight API client (search, fareQuote, book, ticket, getBookingDetail) |
| `src/lib/tbo-hotel-api.ts` | Raw TBO hotel HTTP calls |
| `src/lib/tbo-flight-api.ts` | Raw TBO flight HTTP calls |
| `src/lib/fetch-with-retry.ts` | Exponential-backoff helper used by flight API calls |
| `src/components/HotelBookingModal.tsx` | Hotel selection, PreBook, passenger details, checkout and voucher UI |
| `src/components/FlightBookingModal.tsx` | Flight booking UI (fare quotes, passenger details, SSR and return legs) |
| `src/lib/complete-post-payment-hotel.ts` | Post-wallet hotel booking, confirmation, and recovery |
| `src/lib/complete-post-payment-flight.ts` | Post-wallet flight booking/ticketing, multi-leg fulfillment, and recovery |
| `src/lib/payment/payment-service.ts` | Zaakpay webhook payment state, supplier finalization, and refund handling |

### Corporate Checkout

| File | Purpose |
|---|---|
| `src/app/api/checkout/route.ts` | Corporate checkout (wallet deduction, discount, invoice) |
| `src/lib/pricing/pricing-service.ts` | getCorporateDiscount(), calculatePrice(), validatePromoCode() |
| `src/lib/email.ts` | Booking and invoice email templates |
| `src/lib/zoho-invoice-sync.ts` | Zoho invoice line items, tax selection, and total verification |
| `src/lib/zoho-invoice-client.ts` | Zoho API client for customers, invoices, and payments |
| `src/app/api/cron/create-invoices/route.ts` | Zoho invoice sync and issued-invoice email |
| `src/app/api/invoices/[id]/sync/route.ts` | Admin Zoho sync / mark-paid actions |

### Data Layer

| File | Purpose |
|---|---|
| `prisma/schema.prisma` | Company, CorporateRate, Booking, Invoice, WalletLedger models |
| `src/lib/prisma.ts` | Prisma client singleton |

### Admin UI

| File | Purpose |
|---|---|
| `src/app/admin/b2b/page.tsx` | Company management, wallet top-up |
| `src/app/admin/invoices/page.tsx` | Invoice dashboard |
| `src/app/admin/users/page.tsx` | User-company assignment |

### User-Facing

| File | Purpose |
|---|---|
| `src/app/trips/page.tsx` | Trip history with invoice display |
| `src/components/InvoiceModal.tsx` | Invoice viewer modal |
| `src/components/CheckoutButton.tsx` | Standard (non-corporate) checkout button |

### API Routes

| Endpoint | Auth | Purpose |
|---|---|---|
| `POST /api/checkout` | User | Corporate + standard checkout |
| `POST /api/bookings` | User | Save booking to DB |
| `POST /api/tbo-hotels` | User | Hotel API proxy (search, block, book, voucher, detail) |
| `POST /api/tbo` | User | Flight API proxy (search, fare-quote, book, ticket, SSR) |
| `GET /api/cron/create-invoices` | CRON_SECRET | Sync eligible local invoices to Zoho and send issue emails |
| `POST /api/invoices/:id/sync` | Admin | Create/sync Zoho invoice or record provider payment |
| `POST /api/admin/invoices/consolidate` | Admin | Consolidate selected corporate invoices |
| `POST /api/wallet/topup` | Admin | Company wallet top-up |
| `GET /api/wallet/ledger` | Admin | Wallet transaction history |
| `GET /api/companies/:id` | User/Admin | Company details |
| `GET /api/invoices/user/:bookingId` | User | Invoice for booking |

---

## Appendix: Verified Booking Values

### Hotel Bookings (Dubai + Certification)

| Property | TBO BookingId | ConfirmationNo | RoomRate | Tax | NetAmount |
|---|---|---|---|---|---|
| Fairmont The Palm | 2165349 | 7393315967034 | ₹20,041.11 | ₹4,756.43 | ₹24,655.88 |
| Astoria Hotel | 2165370 | 7132452512436 | ₹4,678.46 | ₹1,134.02 | ₹5,783.32 |
| Lotus Grand Hotel | 2165375 | 7272102692029 | ₹5,758.24 | ₹1,351.84 | ₹7,066.64 |
| Cert Case 1 (Domestic 1A) | 2165799 | — | — | — | — |
| Cert Case 3 (Domestic 2R) | 2165800 | — | — | — | — |
| Cert Case 5 (Intl 1A) | 2165801 | — | — | — | — |

**Total verified hotel bookings:** 6 (3 Dubai + 3 certification)

### Flight Booking

| Airline | Route | Date | TBO BookingId | PNR | Fare |
|---|---|---|---|---|---|
| Air India 2885 | DEL→MAA | Jul 30 | 2165345 | 98NLJB | ₹10,100 |

**Total verified bookings:** ₹47,605.84
