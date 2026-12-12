# PR #anuj — Backend Core Sutra Implementation (`@anuj-devspace`)

**Owned Scope:** `backend/db/`, `backend/data/`, `backend/core/`, `backend/routers/`, `backend/main.py`
**Contract:** `docs/API_CONTRACT.md` (Section 6) & `backend/schemas/sutra.py`

## Checklist
- [ ] **Role Lenses (`projectPassport(shipment, role)`):** `GET /api/shipments/{shipment_id}/lens/{role}` — strictly omit commercial invoice pricing/unit prices for `transporter`, `warehouse`, and `buyer_guest`.
- [ ] **Minted Price-Free Transport Extract:** `GET /api/shipments/{shipment_id}/transport-extract` returning `TransportExtract`.
- [ ] **Reverse Cut-Off Clock:** `GET /api/shipments/{shipment_id}/clock` returning `List[ReverseClockStep]` in IST with Indian holiday/CFS buffers.
- [ ] **Quantity Conflict Radar:** `GET /api/shipments/{shipment_id}/conflicts` & `POST /api/conflicts/{conflict_id}/resolve` (seed `SHP-1001` conflict: driver tally 20 cartons vs warehouse inward 18).
- [ ] **Quote Lock & Rate-Drift Alarm:** `POST /api/quotes/{quote_id}/lock` returning `QuoteLockRecord`; subsequent price modification returns `409` with `QuoteDriftAlert`.
- [ ] **Sight Receipts:** `POST /api/documents/{doc_id}/sight` returning `DocumentSightReceipt`.
- [ ] **Magic-Link Guest Seats & Immediate Revoke:** `POST /api/guest-tokens`, `DELETE /api/guest-tokens/{token}`, `GET /api/guest/{token}`, `POST /api/guest/{token}/tally` (with `client_seq_id` idempotency).
