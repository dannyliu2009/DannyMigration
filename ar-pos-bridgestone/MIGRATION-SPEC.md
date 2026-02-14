# Bridgestone POS Web Migration Specification

## Background
- Migrating a WinForms POS plugin (IntegrateCRM, .NET Framework 4.8) to a React web app
- Current POS is VB6 with a plugin hosting model (BSI/AppDomain isolation)
- Customer: Bridgestone (tyre retail)
- Reference code location: `../reference/IntegrateCRM/`

## Architecture Decisions

### Extensible POS + Plugin Model
- Core POS is reusable across customers (Bridgestone first, more later)
- Plugin SDK replaces BSI messaging (typed events, React hooks, lazy loading)
- No AppDomain isolation needed — React module boundaries instead

### Repos
| Repo | Purpose |
|---|---|
| `ar-pos-web` | Core POS shell (Login, Sales Grid, Tender, Plugin SDK) |
| `ar-pos-bridgestone` | Bridgestone customer module |

### React Tech Stack
| Concern | Choice |
|---|---|
| Build tool | Vite |
| Language | TypeScript |
| UI library | MUI (Material UI) |
| Data grid | MUI X DataGrid Pro |
| Routing | React Router v7 |
| State management | Zustand |
| API calls | TanStack Query (React Query) |
| Forms | React Hook Form + Zod |

## Backend
- All existing REST APIs remain (ARES API, Bridgestone API, eJobCard WCF)
- No new BFF layer — React calls APIs directly
- OAuth2 authentication (client ID/secret + MS Entra, extendable for operator login)

## Database
- SQL Server, single HO database (online mode), hybrid HO+BO possible
- All DB access through APIs — no direct DB calls from frontend

## Bridgestone Features In Scope
1. ✅ CRM — Customer search, account details, contacts
2. ✅ CRM — Vehicle registration & lookup
3. ✅ eJobCard — Create/edit/view job cards
4. ✅ eJobCard — VIR (Vehicle Inspection Report)
5. ✅ Claims & Warranty (tyre claims, replacement)
6. ❌ Casing Calculator — REMOVED
7. ✅ Quotes (create/retrieve/convert to sale)
8. ✅ Bookings
9. ✅ BPCS integration (account lookup, debtor)
10. ✅ Digital Receipts (YReceipts)
11. ✅ Promo Engine (API consumer — calls ARES PE for pricing/claims)

## Core POS Screens (New Build)
1. Login
2. Sales Grid
3. Tender Payment

## Plugin SDK Design (Replaces BSI)
The SDK replaces `IBSIHandler` and BSI messaging. Key mappings:

| BSI Concept | Web Equivalent |
|---|---|
| `BSICommandType` enum (27 commands) | `PluginCommand` type union |
| `ExecuteBSICommand()` dispatch | Event bus — core POS dispatches, plugin subscribes |
| `Complete*Command()` callbacks | Promise/callback pattern |
| `BSIState` bag (XML serialized) | Zustand store slice via plugin context |
| `RequestHeaderType` (Branch, WS, Tx, Op) | `useTransactionContext()` hook |
| `CustomerLookupStateArgs` | `useCustomerState()` hook |
| `QuoteStateArgs` | `useQuoteState()` hook |
| Entity translators (CRM ↔ POS) | Not needed — unified TypeScript types |
| `LoadModule()` on-demand | React `lazy()` + `Suspense` |
| CAB `[EventPublication]`/`[EventSubscription]` | Typed event emitter |

### BSI Commands to Migrate as Plugin Events
- Customer_Lookup, JC_RHW, JC_Tyres, JC_Service, JC_Validate
- JC_Edit, JC_PRINT, JC_LineCalculator
- Delete (unregister item), Confirm, Abandon
- Retrieve_Allocation, Allocate, Cancel_Allocation
- New_Claim, Line_Credit
- New_Quote, Quote_Save, Quote_Print, Quote_Complete, Quote_Amend, Quote_AddOption
- Credit_Check, Ship_To_Address, Preload

## Reporting / Printing
- Crystal Reports replaced by DevExpress Reporting (existing online module)
- Receipt printing via DevExpress

## Out of Scope
- Multi-language support
- Hardware integration (POS core concern, not plugin)
- Offline mode (targeting fully online)

## Phases
1. **Foundation** — Plugin SDK, shell, auth, shared components
2. **Core POS** — Login, Sales Grid, Tender
3. **Bridgestone CRM** — Customer, Vehicle, Contact, BPCS
4. **Job Cards & Quotes** — eJobCard, VIR, Quotes, Bookings
5. **Claims & Finishing** — Claims/Warranty, Digital Receipts, Reports, E2E testing