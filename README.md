# Case Study Submission – Product & Inventory Management

# Overview
This repository contains solutions to a three‑part case study:
1. **Code Review & Debugging** – Fixing issues in a product creation API.
2. **Database Design** – Designing a schema for companies, warehouses, products, suppliers, and inventory.
3. **API Implementation** – Building a low‑stock alert endpoint with business rules applied.

The goal was to ensure technical correctness, scalability, and alignment with business requirements.

---

## Part 1: Code Review & Debugging
# Issues Found
- Missing SKU uniqueness check → duplicate SKUs possible.
- Multiple commits → risk of partial saves.
- No error handling → inconsistent data on failure.
- Price not validated as decimal → financial errors.
- Product tied to a single warehouse → scalability issue.

# Fixes Applied
- Enforced SKU uniqueness.
- Single transaction commit for atomicity.
- Error handling with rollback.
- Decimal price validation.
- Support for multiple warehouses.
- Safe handling of optional fields.

# Benefits
- Stronger **data integrity**.
- **Scalable** product‑warehouse relationship.
- **Accurate** financial data.
- **Robust** error handling.

---

## Part 2: Database Design
# Schema Highlights
- **Companies** → own multiple warehouses.
- **Warehouses** → linked to companies.
- **Products** → unique SKUs, optional bundle flag.
- **Inventory** → many‑to‑many between products and warehouses.
- **InventoryHistory** → tracks stock changes.
- **Suppliers** → linked to products.
- **ProductBundles** → self‑referencing for bundle definitions.

# Gaps Identified
- Bundle pricing rules (independent vs calculated).
- Definition of “recent sales activity.”
- Multiple suppliers per product?
- Warehouse capacity limits?
- SKU scope (global vs company‑specific).
- Need for soft deletes or compliance rules.

# Design Decisions
- Normalized schema for scalability.
- Decimal price for accuracy.
- Unique SKU constraint for integrity.
- InventoryHistory for auditability.
- Self‑referencing bundles for flexibility.

---

## Part 3: API Implementation
# Endpoint
`GET /api/companies/{company_id}/alerts/low-stock`

# Logic
1. Get warehouses for the company.
2. Check inventory levels per product.
3. Filter products with recent sales (last 30 days).
4. Compare against product‑specific thresholds.
5. Estimate days until stockout using average daily sales.
6. Attach supplier info for reordering.

# Edge Cases
- No warehouses → empty list.
- No recent sales → skip product.
- No supplier → supplier field null.
- Zero daily sales → stockout days null.
- Invalid company → 404 error.

# Benefits
- Provides **actionable alerts** for low stock.
- Helps businesses **plan reorders** with supplier info.
- Supports **multiple warehouses and suppliers**.
- Handles **edge cases gracefully**.

---

## Final Notes
This project demonstrates:
- **Technical skills** → clean code, robust schema, scalable API.
- **Business understanding** → alignment with rules like SKU uniqueness, supplier relationships, and stock thresholds.
- **Communication** → clear documentation of assumptions, gaps, and decisions.

---

##  Structure
- `part1_code_review/` → Debugged product creation API.
- `part2_database_design/` → SQL schema and ERD.
- `part3_api_implementation/` → Low‑stock alert API.

---

##  Technologies Used
- Python (Flask)
- SQLAlchemy ORM
- PostgreSQL (assumed for schema design)

---

##  Author
**Sakshi Bawaskar**  
Shegaon, Maharashtra, India
