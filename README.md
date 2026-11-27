# WH-001 · Customer Loyalty & Rewards Mobile Ecosystem

**Live Interactive Reference Architecture by AIHUBZ L.L.C (Dubai, UAE)**

- **Live Demo:** https://wenizmohamed.github.io/wh001-loyalty-ecosystem/
- **Tender Reference:** Wise Hustlers `WH-001` (Customer Loyalty & Rewards Mobile Ecosystem)

## Architectural Highlights

1. **Surface 1 - Consumer Mobile App (iOS 18 Pro & Android 15 Interactive Simulator)**
   - **Biometric Enclave + `+971` UAE Mobile OTP Quick-Auth:** Zero-friction onboarding and hardware-backed seed binding.
   - **Offline Airplane-Mode Resilience:** Flip the device into `OFFLINE (Airplane Mode)` to mint valid cryptographic `HMAC-SHA256` nonce-signed QR and Code-128 SVG Barcode passes directly from the local Secure Enclave / StrongBox seed with zero network connectivity.
   - **Real-Time Tier & Points Wallet:** Live Silver / Gold / Platinum progression gauge, instant ACID reward redemptions into signed coupons, Rich Push Notification beacon simulator, and interactive Dubai / Abu Dhabi store locator map (*Dubai Mall Flagship*, *DIFC Gate Village*, *Mall of the Emirates*, *Yas Mall Abu Dhabi*).

2. **Surface 2 - Merchant / Branch Counter POS Web Portal (`< 100ms` SLA)**
   - **RBAC Role Switcher:** Switch live between `Cashier`, `Branch Supervisor`, and `Store Manager` to test role-gated `Void Reversal` and `Goodwill Points Adjustment` controls.
   - **Sub-5ms WebCrypto HMAC Scanner & Anti-Double-Spend Lock:** Single-click scan verifies the consumer's `HMAC-SHA256` signature in `< 5 ms`, calculates compounded tier + campaign points, syncs with the Shift Reconciliation Log, and rejects duplicate replay scans with `HTTP 409 CONFLICT`.
   - **1,000+ Scans/Sec In-Browser Benchmark:** Executes 1,000 live cryptographic HMAC verifications and reports real `p50 / p95 / p99` latency (`<< 100ms` SLA).

3. **Surface 3 - Super Admin & ACID Double-Entry Points Engine**
   - **Zero-Drift ACID Double-Entry Journal:** Every `EARN`, `BURN`, `EXPIRY`, and `ADJUST` event writes balanced `DEBIT` and `CREDIT` rows across `Liability_Reserve_Pool`, `Member_Wallet_#8841`, `Voucher_Escrow_Pool`, `Merchant_Settlement`, and `Expired_Breakage_Revenue` (`SUM(Debits) == SUM(Credits)`).
   - **Dynamic Campaign Builder, Fraud Velocity Detector & API Specs:** Live sliders and toggles for base earn ratios, Birthday `2x` Boost, Off-Peak Happy Hour, and Geo-Fenced Dubai Mall Drops, paired with real-time velocity/replay anomaly alerts and OpenAPI 3.1 / GraphQL / JWT specifications.
