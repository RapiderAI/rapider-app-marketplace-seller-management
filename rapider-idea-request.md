<!-- Rapider Official App SOW & Specification | App #126: Marketplace Seller Management (marketplace-seller-management) | Domain: COM -->

# #126 Marketplace Seller Management (`marketplace-seller-management`) — Scope of Work (SOW)

- **App Number & Name:** `#126` — Marketplace Seller Management
- **Proposed App Key:** `marketplace-seller-management`
- **Suite / Domain Key & Model Prefix:** `COM` (`Com*`)
- **Function Category:** 13. E-Commerce & Retail
- **Representative Product (`P1`):** ChannelEngine
- **Combined Feature Catalog:** [../combined-features/126-marketplace-seller-management-features.md](../combined-features/126-marketplace-seller-management-features.md)
- **Target Release Posture:** Full-Lifecycle Multichannel Marketplace Syndication, Offer Ringfencing, Order SLA Sync & Settlement Reconciliation Microapplication

---

## 1. Executive Outcome & Target Audience

### 1.1 Business Problem Solved
Merchants and brands selling across Amazon, Walmart, eBay, TikTok Shop, Zalando, Bol, and Mirakl-powered retail marketplaces struggle with catalog taxonomy rejections, cross-channel stock overselling, margin-destroying fee structures, missed ship-by SLAs, and opaque multi-currency payout deductions. **Rapider Marketplace Seller Management (`marketplace-seller-management`)** acts as the central multichannel control plane on top of Rapider's canonical `productcatalog`, `inventory`, `ordermanagement`, and `acc` suites—publishing compliant listings, ringfencing available-to-promise (ATP) stock, ingesting marketplace orders idempotently, and reconciling item-by-item settlement statements down to net contribution margin.

### 1.2 Target Personas & Progressive Disclosure
- **SME Fast-Path Defaults (E-Commerce Founders, Channel Managers):** Connect an Amazon or eBay seller account via OAuth, auto-map categories from existing `ComProduct` records, apply a global 2-unit safety stock buffer and 15% commission markup over `ComPriceList`, and immediately sync orders into `OpsCustomerOrder` with automatic tracking write-back.
- **Enterprise Progressive Disclosure (Global Marketplace Directors, Merchandising Ops, Revenue Accountants):** Unlock multi-region seller accounts, locale-specific title/attribute transformation pipelines, FBA/WFS/MCF vs. FBM hybrid fulfillment matrices, MAP/margin-floor circuit breakers, Seller SLA suspension monitors, and line-level multi-currency settlement reconciliation into `FinJournalEntry`.

### 1.3 Measurable Business Outcomes
- **>= 99.8% Oversell Prevention:** Event-driven `OpsInventoryPosition` delta propagation with channel safety buffers and pending-order stock holds eliminates stockout cancellations that trigger marketplace account suspensions.
- **65% Faster New-Channel Onboarding:** Reusable taxonomy maps (`ComChannelCategoryMap`) and grounded AI attribute extraction cut 10,000-SKU marketplace launches from weeks to hours.
- **100% Payout-to-Order Financial Traceability:** Automated parsing of referral fees, fulfillment charges, Marketplace Facilitator taxes, reserves, and refunds exposes hidden profit leaks and un-reimbursed fee overcharges.

### 1.4 Benchmark Summary (`P1`–`P6`)
Synthesizes the global channel syndication, margin-aware offer rules, and itemized settlement engine of **`P1` ChannelEngine**, enterprise feed transformation and multi-DC orchestration of **`P2` Rithum**, AI taxonomy harmonization and SLA governance of **`P3` Mirakl Connect**, sub-minute oversell protection and FBA/MCF stock visibility of **`P4` Linnworks**, omnichannel inventory reservation rigor of **`P5` Salesforce Commerce Cloud**, and ERP-to-accounting payout reconciliation of **`P6` Odoo Marketplace Connectors**.

---

## 2. In-Scope, Out-of-Scope & Suite Ownership Boundaries

### 2.1 In-Scope Capabilities
1. Multi-account, multi-region marketplace connection registry (`ComMarketplaceAccount`) with credential health, currency/locale settings, and Seller SLA scorecards (LSR, ODR, VTR, cancellation rate).
2. Channel category & mandatory attribute transformation mappings (`ComChannelCategoryMap`) plus channel-tailored listing overrides and parent-child variation family builders (`ComMarketplaceListing`).
3. Pre-flight schema/GTIN validation and asynchronous channel feed submission & error remediation queues (`ComFeedSubmission`).
4. Real-time channel offer management (`ComMarketplaceOffer`) applying ATP safety buffers, max-listed caps, FBA/WFS external stock snapshots, commission-uplift pricing, Buy Box telemetry, and hard `Decimal128` minimum margin floors.
5. Bi-directional marketplace order synchronization (`ComMarketplaceOrderSync`) bridging external channel orders into canonical `OpsCustomerOrder` records, separating Marketplace Facilitator taxes, and pushing carrier-mapped tracking numbers back within SLA windows.
6. Multi-currency marketplace settlement ingestion and line-by-line order/fee reconciliation (`ComMarketplaceSettlement`, `ComSettlementLine`) with balanced accounting handoff to `FIN`.

### 2.2 Out-of-Scope Capabilities (Delegated to Adjacent Rapider Apps)
- **Master product/variant SKU catalog, PIM media library, and base price lists:** Owned by `productcatalog` (`ComProduct`, `ComVariant`, `ComPriceList`).
- **First-party D2C storefront checkout and shopping carts:** Owned by `ecommerce` and `website` (`ComSite`, `ComPage`, `ComCart`).
- **Physical warehouse bin ledgers, pick-pack-ship wave execution, and carrier rate shopping / ZPL label printing:** Owned by `inventory` (`OpsInventoryItem`, `OpsInventoryPosition`), `warehouse` (`OpsWarehouseTask`), and `#127 Shipping Label & Fulfillment Management` (`shipping-label-and-fulfillment-management`).
- **Cross-competitor web scraping, price elasticity modeling, and automated algorithmic repricing wars:** Owned by `#131 Dynamic Pricing Optimization` (`dynamic-pricing-optimization`), which publishes recommended prices consumed under `ComMarketplaceOffer` floor guards.
- **Physical RMA inspection grading and customer exchange portals:** Owned by `#130 Returns & Exchanges Management` (`returns-and-exchanges-management`).
- **General ledger chart of accounts and bank feed reconciliation:** Owned by `acc` (`FinAccount`, `FinJournalEntry`).

### 2.3 Cross-Suite Ownership & Integration Contract

| Domain / App | Owns (Canonical Models) | Integration Contract with `marketplace-seller-management` |
| :--- | :--- | :--- |
| **`marketplace-seller-management` (`#126` — This App)** | `ComMarketplaceAccount`, `ComChannelCategoryMap`, `ComMarketplaceListing`, `ComMarketplaceOffer`, `ComFeedSubmission`, `ComMarketplaceOrderSync`, `ComMarketplaceSettlement`, `ComSettlementLine` | Orchestrates channel syndication, buffered stock/offer sync, marketplace order bridge, tracking write-back, and payout fee reconciliation. |
| **`productcatalog` (`COM` Suite)** | `ComProduct`, `ComVariant`, `ComPriceList` | Read-only master SKU attributes, GTINs, dimensions, images, and base prices; channel overrides never overwrite master catalog fields. |
| **`inventory` & `warehouse` (`OPS` Suite)** | `OpsInventoryItem`, `OpsInventoryPosition`, `OpsWarehouseTask` | Subscribes to `ops.inventory.position_updated` to recalculate buffered channel ATP; reads unit COGS for net contribution margin reporting. |
| **`ordermanagement` (`OPS` Suite)** | `OpsCustomerOrder` | Guarded creation of canonical `OpsCustomerOrder` from verified `ComMarketplaceOrderSync` records; consumes cancellation and shipment status updates. |
| **`shipping-label-and-fulfillment-management` (`#127`)** | `ComShipment`, `ComShippingLabel`, `ComTrackingEvent` | Consumes `com.shipment.label_purchased` and `com.shipment.dispatched` events to translate carrier codes and push valid tracking numbers to marketplaces. |
| **`dynamic-pricing-optimization` (`#131`)** | `ComPricingRule`, `ComPriceRecommendation` | Shares Buy Box telemetry (`ComMarketplaceOffer.buyBoxWon`) and accepts recommended offer prices strictly bounded by `ComMarketplaceOffer.minAllowedPrice`. |
| **`returns-and-exchanges-management` (`#130`)** | `ComReturnRequest`, `ComReturnLine` | Bi-directionally syncs marketplace-initiated return authorizations and refund triggers so stock and settlement deductions reconcile cleanly. |
| **`acc` & `billing` (`FIN` Suite)** | `FinJournalEntry`, `FinInvoice`, `FinSupplierBill` | Posts reconciled `ComMarketplaceSettlement` summaries separating gross proceeds, Marketplace Facilitator tax, channel fees, reserves, and net cash payout. |
| **Rapider Platform Services** | Identity/RBAC, Home `WorkItem`, `projectChannelMessage`, Kafka/OpenWhisk | Routes SLA breach warnings, MAP/floor override approvals, and payout discrepancies to Home `WorkItem`s; hosts AI copilot threads in `projectChannelMessage`. |

---

## 3. Primary Web Pages & Sidebar Navigation Architecture (12 Pages)

Every visible sidebar section strictly enforces Rapider's **Minimum 3 Visible Items Rule** (`Overview`: 3 items, `Catalog & Offers`: 3 items, `Orders & Settlements`: 3 items; detail/drawer routes set `displayOnMenu: false`).

| # | Route | Page Title | Sidebar Section | Menu Visible | Key Components & UX |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `dashboard` | Marketplace Command Center | `Overview` | `true` (Order 1) | KPI cards via `countSWR`/`findSWR` (GMV by Channel, Buy Box Win %, Active Feed Errors, Ship-By SLA At-Risk Orders, Unreconciled Payouts), channel health matrix, and quick-action toolbar. |
| 2 | `accounts` | Connected Channels | `Overview` | `true` (Order 2) | Searchable table + health cards of `ComMarketplaceAccount`s (Amazon, Walmart, eBay, TikTok Shop, Mirakl), OAuth token status, SLA gauges (ODR/LSR/VTR), `#activeFilterTagsBar`, and drawer to connect/edit accounts. |
| 3 | `profitability` | Channel Margin Analytics | `Overview` | `true` (Order 3) | SKU-by-channel net contribution waterfall (Gross Sales -> Referral Fees -> FBA/Fulfillment Fees -> Refunds -> COGS -> Net Margin `\$` & `%`) with channel/date/brand filters. |
| 4 | `listings` | Channel Listings | `Catalog & Offers` | `true` (Order 1) | Bulk `findSWR` table & `<rapider-kanban>` lifecycle board (`DRAFT`, `READY`, `SUBMITTED`, `LIVE`, `SUPPRESSED`, `REJECTED`), `#activeFilterTagsBar` with `Clear all`, clickable listing SKU link -> `listing-detail`. |
| 5 | `category-mappings` | Taxonomy & Attribute Maps | `Catalog & Offers` | `true` (Order 2) | Interactive `ComChannelCategoryMap` mapper linking internal `ComProduct` categories to channel browse nodes, mandatory attribute completion meters, and AI auto-map suggestions. |
| 6 | `offers` | Offers, Stock & Buy Box | `Catalog & Offers` | `true` (Order 3) | High-density `ComMarketplaceOffer` grid showing Base Price, Channel Price, Min Floor (`\$`), Buffered ATP, FBA/WFS Stock, Buy Box badge (`WON`/`LOST`/`SUPPRESSED`), and inline drawer edit. |
| 7 | `feed-diagnostics` | Feed Queue & Errors | `Orders & Settlements` | `true` (Order 1) | `ComFeedSubmission` monitor with channel error code grouping, affected SKU counts, one-click retry, and AI error remediation drawer. |
| 8 | `order-sync` | Marketplace Orders & SLAs | `Orders & Settlements` | `true` (Order 2) | `ComMarketplaceOrderSync` table with live Ship-By SLA countdown badges, fulfillment mode (`FBM`/`FBA`/`MCF`), tracking push status, and clickable link -> `order-sync-detail` & canonical `OpsCustomerOrder`. |
| 9 | `settlements` | Payouts & Reconciliation | `Orders & Settlements` | `true` (Order 3) | `ComMarketplaceSettlement` table showing settlement period, gross proceeds, total channel fees, withheld taxes, reserve delta, variance status (`MATCHED`/`VARIANCE_FLAGGED`/`POSTED`), and link -> `settlement-detail`. |
| 10 | `listing-detail` | Listing & Variation Inspector | *(Hidden)* | `false` | Full `ComMarketplaceListing` inspector: localized title/bullets diff vs. `ComProduct`, parent-child `ComVariant` matrix, image compliance preview, feed history, and `Back to Listings` state restoration. |
| 11 | `order-sync-detail` | Marketplace Order Bridge Detail | *(Hidden)* | `false` | Side-by-side marketplace payload vs. `OpsCustomerOrder` mapping, Marketplace Facilitator tax breakdown, carrier tracking push log, and manual tracking re-sync button. |
| 12 | `settlement-detail` | Settlement Statement Workbench | *(Hidden)* | `false` | Line-level `ComSettlementLine` explorer filtering matched vs. unmatched lines, fee overcharge flags, variance resolution workflow (`WorkItem` link), and guarded `Post to Accounting` action. |

**UI Standards Compliance:**
- All initial reads use `findSWR` and `countSWR` with defensive in-memory `item.isDeleted !== true` filtering and zero redundant `isDeleted` API query clauses.
- Every list/board view implements `#activeFilterTagsBar` with HTML-escaped dismissible chips and `Clear all`.
- Data tables never render a standalone `View` button in `Actions`: primary identifiers (Account Name, Listing SKU, Channel Order Ref, Settlement Ref) navigate directly to detail routes; row actions strictly use icon+text `Edit` and icon-only `Delete` (`title="Delete" aria-label="Delete"`).
- Primary and danger buttons enforce `!text-white text-white` with `style="color: #ffffff !important;"`; zero native `window.alert`/`confirm`/`prompt` dialogs exist; seller support contact numbers use `<rapider-phone-input>`.

---

## 4. Canonical Data Models (`Com*` — 8 Models)

All models omit `projectId` (enforced by platform tenancy), use platform UUID primary keys (`00000000-xxxx-xxxx-xxxx-xxxxxxxxxxxx` for sample seeds), enforce optimistic concurrency `version`, and store all monetary/percentage values as `Decimal128`.

| Model Name | Key Fields & Types | Relationships & External Refs | Invariants & Lifecycle |
| :--- | :--- | :--- | :--- |
| **`ComMarketplaceAccount`** | `id` (UUID), `accountCode` (String), `name` (String), `channelType` (Enum: `AMAZON`, `WALMART`, `EBAY`, `TIKTOK_SHOP`, `ZALANDO`, `BOL`, `MIRAKL`, `CUSTOM`), `regionCode` (String), `currencyCode` (String), `defaultFulfillmentMode` (Enum), `safetyStockBuffer` (Int), `maxListedQty` (Int), `supportPhone` (E.164 String), `lateShipmentRatePct` (`Decimal128`), `orderDefectRatePct` (`Decimal128`), `authStatus` (Enum: `CONNECTED`, `EXPIRED`, `PAUSED`), `version` (Int) | References `ComPriceList.id` (`defaultPriceListId`) and warehouse pool IDs from `inventory` | `safetyStockBuffer >= 0`; credential secrets stored in platform vault reference only (never plaintext in model). |
| **`ComChannelCategoryMap`** | `id` (UUID), `marketplaceAccountId` (UUID), `sourceCategoryCode` (String), `externalBrowseNodeId` (String), `externalCategoryPath` (String), `attributeMappingsJson` (JSON: source field, transform rule, fallback, required flag), `variationTheme` (String), `completenessScorePct` (`Decimal128`), `status` (Enum: `DRAFT`, `VERIFIED`, `DEPRECATED`), `version` (Int) | `marketplaceAccountId` -> `ComMarketplaceAccount.id`; maps `ComProduct` category taxonomy | Must validate all mandatory channel attributes before associated listings can transition to `READY`. |
| **`ComMarketplaceListing`** | `id` (UUID), `marketplaceAccountId` (UUID), `productId` (UUID), `variantId` (UUID, nullable for parent), `parentListingId` (UUID, nullable), `categoryMapId` (UUID), `channelSku` (String), `externalItemId` (String: ASIN/WPID/ItemID), `gtin` (String), `titleOverride` (String), `bulletPoints` (Array<String>), `descriptionOverride` (String), `mappedAttributes` (JSON), `listingStatus` (Enum: `DRAFT`, `READY`, `SUBMITTED`, `LIVE`, `SUPPRESSED`, `REJECTED`, `ARCHIVED`), `lastRejectionReason` (String), `version` (Int) | `productId` -> `ComProduct.id`, `variantId` -> `ComVariant.id`, `categoryMapId` -> `ComChannelCategoryMap.id` | Unique `(marketplaceAccountId, channelSku)`; child variation must share `variationTheme` of `parentListingId`. |
| **`ComMarketplaceOffer`** | `id` (UUID), `marketplaceAccountId` (UUID), `listingId` (UUID), `variantId` (UUID), `fulfillmentMode` (Enum: `MERCHANT_FULFILLED`, `CHANNEL_FULFILLED_FBA_WFS`, `MULTI_CHANNEL_MCF`, `DROPSHIP_3PL`), `currencyCode` (String), `basePrice` (`Decimal128`), `channelPrice` (`Decimal128`), `promoPrice` (`Decimal128`, nullable), `minAllowedPrice` (`Decimal128`), `estimatedFeePct` (`Decimal128`), `rawAtpQty` (Int), `bufferedListedQty` (Int), `externalChannelQty` (Int), `buyBoxWon` (Boolean), `buyBoxWinningPrice` (`Decimal128`, nullable), `offerState` (Enum: `ACTIVE`, `OUT_OF_STOCK_PAUSED`, `FLOOR_BLOCKED`, `INACTIVE`), `version` (Int) | `listingId` -> `ComMarketplaceListing.id`, `variantId` -> `ComVariant.id` | Hard invariant: `channelPrice >= minAllowedPrice` (and `promoPrice >= minAllowedPrice` when set) unless an approved Home `WorkItem` override reference is attached; `bufferedListedQty = max(0, min(maxListedQty, rawAtpQty - safetyStockBuffer))`. |
| **`ComFeedSubmission`** | `id` (UUID), `feedNumber` (String), `marketplaceAccountId` (UUID), `feedType` (Enum: `CATALOG_LISTING`, `PRICE_UPDATE`, `INVENTORY_ALLOCATION`, `ORDER_FULFILLMENT`), `externalFeedId` (String), `submittedCount` (Int), `acceptedCount` (Int), `rejectedCount` (Int), `errorSummaryJson` (JSON), `status` (Enum: `QUEUED`, `PROCESSING`, `COMPLETED`, `COMPLETED_WITH_ERRORS`, `FAILED`), `submittedAt` (DateTime), `completedAt` (DateTime), `version` (Int) | `marketplaceAccountId` -> `ComMarketplaceAccount.id` | Append-only submission audit once `COMPLETED*` or `FAILED`; links rejected items back to `ComMarketplaceListing` or `ComMarketplaceOffer`. |
| **`ComMarketplaceOrderSync`** | `id` (UUID), `marketplaceAccountId` (UUID), `channelOrderId` (String), `customerOrderId` (UUID, nullable while `PENDING_PAYMENT`), `fulfillmentMode` (Enum), `currencyCode` (String), `grossTotalAmount` (`Decimal128`), `marketplaceFacilitatorTaxAmount` (`Decimal128`), `sellerTaxAmount` (`Decimal128`), `estimatedCommissionAmount` (`Decimal128`), `shipByDeadlineAt` (DateTime), `deliverByDeadlineAt` (DateTime), `syncState` (Enum: `PENDING_PAYMENT`, `RELEASED_TO_OMS`, `SHIPPED_SYNCED`, `CANCELLED`, `SYNC_ERROR`), `carrierCodeSent` (String), `trackingNumberSent` (String), `version` (Int) | `marketplaceAccountId` -> `ComMarketplaceAccount.id`, `customerOrderId` -> `OpsCustomerOrder.id` | Unique `(marketplaceAccountId, channelOrderId)` guarantees zero duplicate `OpsCustomerOrder` creation across webhook retries and polling overlaps. |
| **`ComMarketplaceSettlement`** | `id` (UUID), `settlementRef` (String), `marketplaceAccountId` (UUID), `externalSettlementId` (String), `periodStartAt` (DateTime), `periodEndAt` (DateTime), `payoutDate` (DateTime), `currencyCode` (String), `grossOrderProceeds` (`Decimal128`), `refundsTotal` (`Decimal128`), `commissionFeesTotal` (`Decimal128`), `fulfillmentFeesTotal` (`Decimal128`), `otherFeesAndAdsTotal` (`Decimal128`), `withheldFacilitatorTaxTotal` (`Decimal128`), `reserveHoldbackDelta` (`Decimal128`), `netPayoutAmount` (`Decimal128`), `varianceAmount` (`Decimal128`), `reconciliationStatus` (Enum: `IMPORTED`, `MATCHED`, `VARIANCE_FLAGGED`, `POSTED`), `journalEntryId` (UUID, nullable), `version` (Int) | `marketplaceAccountId` -> `ComMarketplaceAccount.id`, `journalEntryId` -> `FinJournalEntry.id` | Immutable once `reconciliationStatus = POSTED`; exact balance invariant: `grossOrderProceeds - refundsTotal - commissionFeesTotal - fulfillmentFeesTotal - otherFeesAndAdsTotal - withheldFacilitatorTaxTotal + reserveHoldbackDelta == netPayoutAmount + varianceAmount`. |
| **`ComSettlementLine`** | `id` (UUID), `settlementId` (UUID), `orderSyncId` (UUID, nullable for account-level fees), `externalTransactionId` (String), `lineType` (Enum: `ORDER_PRINCIPAL`, `SHIPPING_CREDIT`, `REFERRAL_FEE`, `FBA_FULFILLMENT_FEE`, `STORAGE_FEE`, `AD_SPEND`, `FACILITATOR_TAX_WITHHELD`, `REFUND_PRINCIPAL`, `REFUND_COMMISSION_CREDIT`, `RESERVE_MOVEMENT`, `REIMBURSEMENT`), `currencyCode` (String), `amount` (`Decimal128`), `expectedAmount` (`Decimal128`, nullable), `feeVarianceAmount` (`Decimal128`), `matchState` (Enum: `MATCHED`, `UNMATCHED_ORDER`, `FEE_OVERCHARGE`, `RESOLVED`), `version` (Int) | `settlementId` -> `ComMarketplaceSettlement.id`, `orderSyncId` -> `ComMarketplaceOrderSync.id` | Immutable once parent `ComMarketplaceSettlement` is `POSTED`. |

---

## 5. Core End-to-End User Journeys (6 Journeys)

### Journey 1: SME Fast-Path Channel Onboarding & 500-SKU Assortment Launch
1. Channel Manager opens `#/accounts`, clicks `Connect Channel`, selects `Amazon North America`, completes OAuth consent, sets a 3-unit safety stock buffer and links base `ComPriceList` with a +15% referral-fee uplift, and saves (drawer auto-closes, table updates optimistically).
2. Manager navigates to `#/category-mappings`, selects `Apparel -> Footwear`, triggers grounded AI attribute mapping against `ComProduct` specs, reviews 100% mandatory attribute completion, and clicks `Verify Mapping`.
3. In `#/listings`, Manager filters eligible SKUs, clicks `Publish Selected to Feed`, passes pre-flight GTIN/image checks, and watches `ComFeedSubmission` transition listings to `LIVE`.

### Journey 2: Cross-Channel Oversell Prevention & Replenishment Auto-Resume
1. A D2C checkout in `ecommerce` reduces `OpsInventoryPosition` for SKU `BOOT-BLK-42` from `5` to `3` units.
2. `marketplace-seller-management` consumes `ops.inventory.position_updated`, computes `bufferedListedQty = max(0, 3 - 3) = 0`, immediately transitions `ComMarketplaceOffer` on Amazon, Walmart, and eBay to `OUT_OF_STOCK_PAUSED`, and dispatches high-priority inventory zero-out feeds.
3. Two days later, `warehouse` receives a PO replenishment (+40 units); offers automatically recalculate `bufferedListedQty = 37`, push inventory updates, and resume `ACTIVE` status without human intervention.

### Journey 3: Marketplace Order Ingestion -> Warehouse Label Print -> SLA Tracking Push
1. Walmart US emits a released customer order (`WP-992841`) with `\$129.00` merchandise total and `\$10.64` Marketplace Facilitator sales tax.
2. `ComMarketplaceOrderSync` ingests `WP-992841` idempotently, flags `\$10.64` as facilitator-remitted tax (zero seller tax liability), creates canonical `OpsCustomerOrder` with a 24-hour `shipByDeadlineAt`, and reserves inventory.
3. Warehouse prints a UPS Ground label in `#127 Shipping Label & Fulfillment Management`, emitting `com.shipment.label_purchased`. `marketplace-seller-management` maps internal `UPS_GROUND` to Walmart's strict `UPS` carrier code, pushes tracking number `1Z999AA10123456784`, and marks `ComMarketplaceOrderSync` as `SHIPPED_SYNCED` with 18 hours of SLA buffer remaining.

### Journey 4: Below-Floor Price Block & Home `WorkItem` Exception Approval
1. An external promotional schedule or `#131 Dynamic Pricing Optimization` recommendation proposes `\$44.99` on Amazon for SKU `JACKET-PRO`, whose `minAllowedPrice` floor (COGS + 15% Amazon referral fee + `\$6.50` FBA fee + 10% min margin) is `\$48.50`.
2. `ComMarketplaceOffer` blocks the feed publish (`FLOOR_BLOCKED`) to prevent selling at a loss and raises a Rapider Home `WorkItem` assigned to the Merchandising Director showing the exact `\$3.51` margin shortfall.
3. If the Director approves a temporary clearance override in Home `WorkItem`s, the guarded command records the `WorkItem` authorization ID and releases the `\$44.99` price feed; if rejected, the offer stays protected at `\$48.50`.

### Journey 5: Bi-Weekly Multi-Currency Settlement Reconciliation & Accounting Handoff
1. Amazon deposits `\$41,820.45` and publishes bi-weekly settlement report `AMZ-SETTLE-2026-10B` (`\$54,200.00` gross proceeds, `-\$3,100.00` refunds, `-\$8,130.00` referral commissions, `-\$4,210.55` FBA fees, `+\$3,061.00` released reserve).
2. `#/settlements` parses 1,420 `ComSettlementLine` items, auto-matching 1,417 lines to `ComMarketplaceOrderSync` records while flagging 3 lines (`\$84.00` dimensional weight FBA fee overcharge on SKU `TENT-4P`) as `VARIANCE_FLAGGED` with a Home `WorkItem`.
3. Revenue Accountant inspects `#/settlement-detail?id=...`, generates the FBA fee claim packet for the `\$84.00` variance, and clicks `Post to Accounting`, creating an immutable `FinJournalEntry` in `acc` and locking `ComMarketplaceSettlement` as `POSTED`.

### Journey 6: Click-Through Inspection & Filter State Restoration
1. Merchandiser enters `"BOOT"` in `#/listings` search and selects status pill `SUPPRESSED`, displaying `#activeFilterTagsBar` with `Search: "BOOT" ✕` and `Status: "SUPPRESSED" ✕`.
2. Merchandiser clicks primary SKU link `BOOT-BRN-41`, navigating to `#/listing-detail?id=...`, fixes the missing `heel_height_cm` attribute via inline edit drawer, and clicks `Back to Listings`—returning to `#/listings` with active filter tags and scroll context intact.

---

## 6. Consolidated Feature Priorities & Work Packages (`P0`, `P1`, `P2`)

### 6.1 `P0` Foundation Work Packages (Must-Have Launch Core)
- **WP-P0-1 — Channel Account Registry & Assortment Selection (`MSM-001`, `MSM-002`):** `ComMarketplaceAccount` CRUD, OAuth credential vault bindings, assortment eligibility filters against `ComProduct`/`ComVariant`.
- **WP-P0-2 — Taxonomy Mapper, Listing Overrides & Pre-Flight Feed Engine (`MSM-005`, `MSM-006`, `MSM-007`, `MSM-008`):** `ComChannelCategoryMap`, `ComMarketplaceListing` parent-child variation builder, GTIN/schema validator, and `ComFeedSubmission` queue.
- **WP-P0-3 — Buffered ATP Sync & Margin-Floor Offer Guard (`MSM-010`, `MSM-011`, `MSM-012`):** `ComMarketplaceOffer` engine consuming `OpsInventoryPosition` and `ComPriceList`, safety stock ringfencing, zero-stock auto-pause, and `Decimal128` `minAllowedPrice` circuit breaker.
- **WP-P0-4 — Idempotent Order Bridge & Carrier Tracking Push (`MSM-017`, `MSM-018`, `MSM-019`):** `ComMarketplaceOrderSync` deduplication, pending-payment stock holds, `OpsCustomerOrder` handoff, and carrier-mapped tracking write-back.
- **WP-P0-5 — Settlement Ingestion & Line Matching (`MSM-023`, `MSM-024`):** `ComMarketplaceSettlement` and `ComSettlementLine` parser with deterministic order-to-payout variance detection.

### 6.2 `P1` Scale & Enterprise Governance Work Packages
- **WP-P1-1 — Seller SLA Scorecard & Hybrid Fulfillment Matrix (`MSM-003`, `MSM-004`, `MSM-015`, `MSM-022`):** Account-level ODR/LSR/VTR threshold monitors, SKU-level FBM/FBA/WFS/MCF switching, external FBA/WFS inventory snapshot ingestion, and MCF dispatch routing.
- **WP-P1-2 — Buy Box Telemetry & Virtual Bundle ATP (`MSM-013`, `MSM-014`):** Featured Offer win/loss ingestion, `#131` pricing signal integration, and component-bottleneck ATP math for virtual multi-packs.
- **WP-P1-3 — Facilitator Tax, Cancellations & Accounting Posting (`MSM-020`, `MSM-021`, `MSM-025`, `MSM-026`):** Marketplace Facilitator tax separation, bi-directional buyer cancellation/return sync with `#130`, `FinJournalEntry` settlement posting, and SKU/channel contribution margin analytics.

### 6.3 `P2` Adjacent & Grounded AI Work Packages
- **WP-P2-1 — Grounded AI Taxonomy & Feed Copilot (`MSM-009`, `MSM-028`):** AI browse-node matching, verified `ComProduct` attribute extraction, localized title drafting (human-reviewed), and feed error / payout variance explanations in `projectChannelMessage`.
- **WP-P2-2 — MAP Breach Governance & FBA Fee Claim Assistant (`MSM-016`, `MSM-027`):** Automated MAP/floor escalation via Home `WorkItem`s and FBA dimensional-fee / lost-inventory claim packet assembly.

---

## 7. Roles, Permissions & Field-Level Governance

| Role | Permitted Actions | Restricted / Field-Level Boundaries |
| :--- | :--- | :--- |
| **Marketplace Specialist / Merchandiser** | Create/edit `ComChannelCategoryMap` and `ComMarketplaceListing` copy/attributes; submit catalog feeds; inspect feed errors and Buy Box status. | Cannot alter OAuth credentials, lower `minAllowedPrice` margin floors, or post `ComMarketplaceSettlement` entries to `FIN`. |
| **Channel Operations Manager** | Full control over `ComMarketplaceAccount` buffers, fulfillment modes (`FBM`/`FBA`/`MCF`), `ComMarketplaceOffer` prices (above floor), and manual order/tracking re-syncs. | Below-floor or below-MAP price overrides require Merchandising Director approval via Home `WorkItem`; cannot unlock `POSTED` settlements. |
| **Merchandising / Commerce Director** | Approve/reject Home `WorkItem` floor/MAP overrides; connect/disconnect marketplace accounts; configure global commission and margin floor formulas. | Cannot mutate `POSTED` financial settlement lines (`ComSettlementLine`) after accounting sign-off. |
| **Revenue / Marketplace Accountant** | Import/reconcile `ComMarketplaceSettlement` & `ComSettlementLine`, resolve fee variances, export FBA claim packets, and execute `Post to Accounting` (`FinJournalEntry`). | Read-only access to catalog taxonomy mappings and listing copy overrides. |
| **Warehouse / Fulfillment Coordinator** | View `ComMarketplaceOrderSync` SLA deadlines and tracking sync statuses; re-trigger failed tracking pushes. | Read-only on channel pricing, commission rates, and financial settlement payouts. |

---

## 8. Technical APIs, Guarded Commands, Events & `requiredWorkflows`

### 8.1 Guarded Domain Commands
Every state-mutating command requires `idempotencyKey`, `correlationId`, and `expectedVersion`:
- `com.marketplace.publishCatalogFeed` — Validates `ComMarketplaceListing` schema/GTINs and creates `ComFeedSubmission`.
- `com.marketplace.recalculateAndSyncOffers` — Computes buffered ATP and fee-adjusted prices, enforces `channelPrice >= minAllowedPrice`, and queues price/inventory delta feeds.
- `com.marketplace.ingestChannelOrder` — Idempotently upserts `ComMarketplaceOrderSync` on `(marketplaceAccountId, channelOrderId)` and dispatches `OpsCustomerOrder` creation on release.
- `com.marketplace.pushShipmentTracking` — Maps internal carrier/service to marketplace taxonomy and submits fulfillment confirmation prior to `shipByDeadlineAt`.
- `com.marketplace.reconcileAndPostSettlement` — Verifies zero unresolved `Decimal128` balance discrepancy, creates `FinJournalEntry`, and locks `ComMarketplaceSettlement` as `POSTED`.

### 8.2 Domain Events Published & Consumed (Kafka)
- **Published:** `com.marketplace.listing_published`, `com.marketplace.offer_buybox_changed`, `com.marketplace.offer_floor_blocked`, `com.marketplace.order_ingested`, `com.marketplace.sla_at_risk`, `com.marketplace.settlement_posted`.
- **Consumed:** `com.catalog.product_updated` (`productcatalog`), `ops.inventory.position_updated` (`inventory`), `ops.order.status_changed` (`ordermanagement`), `com.shipment.label_purchased` / `com.shipment.dispatched` (`#127`), `com.returns.rma_authorized` (`#130`), `com.pricing.recommendation_ready` (`#131`).

### 8.3 `requiredWorkflows` (Declared in `app.manifest.json`)
1. `wf-marketplace-inventory-delta-sync` — Event-driven workflow triggered by `ops.inventory.position_updated` to batch and push sub-minute channel stock updates with zero-stock auto-pause.
2. `wf-marketplace-order-poller-and-sla-watchdog` — Scheduled + webhook hybrid workflow polling released channel orders and raising Home `WorkItem` escalations 4 hours prior to `shipByDeadlineAt`.
3. `wf-marketplace-floor-override-approval` — Routes `FLOOR_BLOCKED` offer override requests to Home `WorkItem`s and applies signed approvals idempotently.
4. `wf-marketplace-settlement-reconciler` — Parses incoming multi-currency payout files, matches `ComSettlementLine`s against `ComMarketplaceOrderSync`, and posts approved summaries to `acc`.

### 8.4 Grounded Rapider AI Governance
- AI taxonomy mapper and title/bullet generator strictly ground every attribute in canonical `ComProduct`/`ComVariant` fields—never fabricating materials, certifications, or warranty claims.
- AI feed error & settlement copilot operates inside `projectChannelMessage` threads citing clickable `ComFeedSubmission` and `ComSettlementLine` IDs, respects user RBAC, and **never** publishes live channel prices, disconnects accounts, or posts financial journals without explicit human confirmation.

---

## 9. Security, Privacy, Compliance & Non-Functional Requirements

- **Marketplace PII & Data Retention Compliance (Amazon SP-API DPP / GDPR / CCPA):** Buyer shipping PII ingested on `ComMarketplaceOrderSync` is automatically pseudonymized/scrubbed 30 days after delivery confirmation in strict compliance with Amazon SP-API Data Protection Policy and GDPR minimization rules while retaining tax/financial totals for statutory 7-year audit retention.
- **Credential & Secret Hygiene:** Zero marketplace API keys, client secrets, or refresh tokens are stored in `Com*` models or client bundles; all credentials reside in the Rapider encrypted secret vault scoped by workspace.
- **Precision Financial Arithmetic:** Every price, floor, commission, facilitator tax, and payout line uses `Decimal128` (`\$0.00` exact rounding rules per currency)—floating-point math is strictly banned.
- **Accessibility & Responsive UX:** Full WCAG 2.2 AA compliance (keyboard navigation, ARIA labels on icon-only delete buttons, `#ffffff !important` contrast on primary/danger actions) and responsive layouts verified across `390px`, `768px`, and `1440px` viewports.

---

## 10. Deterministic Acceptance Criteria (14 Testable Criteria)

1. **Sidebar Section Threshold:** All 3 visible sidebar sections (`Overview`, `Catalog & Offers`, `Orders & Settlements`) render >= 3 visible items (`3, 3, 3`), while detail pages (`listing-detail`, `order-sync-detail`, `settlement-detail`) set `displayOnMenu: false`.
2. **SWR & Clean Query Compliance:** Every page mount uses `findSWR` / `countSWR` with zero manual `isDeleted` filter clauses in API payloads and defensive `item.isDeleted !== true` client filtering.
3. **Active Filter Tags & Clear All:** Typing a search query or selecting a channel/status filter on `accounts`, `listings`, `offers`, `feed-diagnostics`, `order-sync`, or `settlements` renders `#activeFilterTagsBar` with escaped chips and a working `Clear all` reset.
4. **Table Action & Click-Through Standard:** Zero standalone `View` buttons exist in table `Actions`; clicking SKU/Order/Settlement identifiers navigates cleanly to detail pages and `Back` restores filter state; row actions render icon+text `Edit` and icon-only `Delete`.
5. **Drawer Auto-Close & `finally` Button Reset:** Saving or cancelling any account, category map, listing override, or offer edit drawer closes the container, resets button state inside a `finally` block, invalidates SWR caches, and updates list/kanban views optimistically.
6. **Safety Buffer & Zero-Stock Auto-Pause Math:** Given `rawAtpQty = 3` and `safetyStockBuffer = 3`, `ComMarketplaceOffer` deterministically computes `bufferedListedQty = 0` and transitions `offerState` to `OUT_OF_STOCK_PAUSED`.
7. **Hard Margin-Floor Protection:** Attempting to set or sync `channelPrice` (`\$44.99`) below `minAllowedPrice` (`\$48.50`) without an approved `WorkItem` authorization deterministically blocks feed publication and sets `offerState = FLOOR_BLOCKED`.
8. **Idempotent Order Ingestion:** Replaying the same `(marketplaceAccountId, channelOrderId)` webhook payload twice creates exactly one `ComMarketplaceOrderSync` and one canonical `OpsCustomerOrder`.
9. **Marketplace Facilitator Tax Isolation:** An ingested order with `\$10.64` `marketplaceFacilitatorTaxAmount` passes `\$0.00` seller-payable tax liability to downstream `FinInvoice` accounting while preserving the facilitator tax audit field.
10. **Carrier Code Translation & Tracking Write-Back:** Receiving `com.shipment.label_purchased` maps internal carrier service codes to the channel's required carrier enum and updates `ComMarketplaceOrderSync.syncState` to `SHIPPED_SYNCED`.
11. **Settlement Equation & Immutability:** `ComMarketplaceSettlement` enforces exact `Decimal128` net payout balance across all `ComSettlementLine` categories and rejects any mutation once `reconciliationStatus == POSTED`.
12. **Component Adoption & Dialog Ban:** `<rapider-kanban>` powers the listing lifecycle board, `<rapider-phone-input>` handles seller support phone inputs, primary/danger buttons enforce `#ffffff !important` text, and zero `window.alert`/`confirm`/`prompt` calls exist.
13. **Dark & Light Theme Fidelity:** All 12 pages pass `validate_theme` contrast checks across both dark and light Rapider themes.
14. **6-Pillar E2E Expectations Coverage:** `e2e/expectations.json` deterministically validates clickable actions, `findSWR`/`countSWR` read payloads, click-through routes, theme switching, mutation payloads (`create`/`updateById`/`deleteById`), and zero console/page errors.
