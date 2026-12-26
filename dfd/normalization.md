# Normalization (UNF, 1NF, 2NF, 3NF, BCNF) - GI-Craft-Tracing

## UNF - Unnormalized Form

**BATCH_RECORD**

| Batch_ID | Coop_ID | Coop_Name | Jurisdiction | GI_Registry_Code | Artisan_ID | Artisan_Name | Joined_On | Product | HS_Code | Weight_Kg | Created_On | Materials | Order_ID | Buyer | Dest_Jurisdiction | Quantity | Unit_Price | Currency | Rate_Pct | Max_THC_Pct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HEMP-NP-0001 | COOP-NP-HEMP | Karnali Hemp Weavers | NP | NP-GI-HEMP | ART-NP-001 | Sample Artisan A | 2024-03-01 | Hemp yarn | 5308.20 | 12.0 | 2026-10-02 | hemp | ORD-0001, ORD-0002 | Buyer A, Buyer B | IN, PK | 40, 20 | 6.5, 6.5 | USD | 0.0, 5.0 | 0.3 |

**Problems:** repeating groups (Materials, Orders), non-atomic values, redundant cooperative/artisan/rule data.

---

## 1NF - First Normal Form

Remove repeating groups and make values atomic.

**COOPERATIVES**

| Coop_ID | Name | Jurisdiction | GI_Registry_Code |
|---|---|---|---|

**ARTISANS**

| Artisan_ID | Name | Coop_ID | Joined_On |
|---|---|---|---|

**BATCHES**

| Batch_ID | Coop_ID | Artisan_ID | Product | HS_Code | Weight_Kg | Created_On |
|---|---|---|---|---|---|---|

**BATCH_MATERIALS**

| Batch_ID | Material |
|---|---|

**ORDERS**

| Order_ID | Batch_ID | Buyer | Dest_Jurisdiction | Quantity | Unit_Price | Currency |
|---|---|---|---|---|---|---|

**TARIFF_SCHEDULE**

| HS_Code | Origin | Dest | Rate_Pct |
|---|---|---|---|

**JURISDICTION_RULES**

| Jurisdiction | Max_THC_Pct |
|---|---|

---

## 2NF - Second Normal Form

All non-key attributes depend on the whole primary key.

- `BATCH_MATERIALS(Batch_ID, Material)` - composite key, no partial dependency. OK.
- `TARIFF_SCHEDULE(HS_Code, Origin, Dest, Rate_Pct)` - `Rate_Pct` depends on full key. OK.
- Other tables have single-column primary keys. OK.

No 2NF changes needed.

---

## 3NF - Third Normal Form

Remove transitive dependencies.

- `BATCHES`: `Batch_ID -> Coop_ID, Artisan_ID, ...` and artisan belongs to coop. The project enforces `FOREIGN KEY (Artisan_ID, Coop_ID) REFERENCES Artisans(Artisan_ID, Coop_ID)` to prevent invalid artisan-coop pairs. `Coop_ID` is kept for integrity/rule; artisan details remain in `ARTISANS`.
- `ARTISANS`: `Artisan_ID -> Coop_ID -> Coop details` is handled by separate `COOPERATIVES` table.
- `ORDERS`: order details depend on `Order_ID`; batch/tariff/jurisdiction details are in their own tables.

Tables after 3NF:

**COOPERATIVES**(`Coop_ID`, Name, Jurisdiction, GI_Registry_Code)  
FD: `Coop_ID -> Name, Jurisdiction, GI_Registry_Code`

**ARTISANS**(`Artisan_ID`, Name, Coop_ID, Joined_On)  
FD: `Artisan_ID -> Name, Coop_ID, Joined_On`

**BATCHES**(`Batch_ID`, Coop_ID, Artisan_ID, Product, HS_Code, Weight_Kg, Created_On)  
FD: `Batch_ID -> Coop_ID, Artisan_ID, Product, HS_Code, Weight_Kg, Created_On`

**BATCH_MATERIALS**(`Batch_ID`, `Material`)  
FD: full key identifies material record.

**ORDERS**(`Order_ID`, Batch_ID, Buyer, Dest_Jurisdiction, Quantity, Unit_Price, Currency)  
FD: `Order_ID -> Batch_ID, Buyer, Dest_Jurisdiction, Quantity, Unit_Price, Currency`

**TARIFF_SCHEDULE**(`HS_Code`, `Origin`, `Dest`, Rate_Pct)  
FD: `HS_Code, Origin, Dest -> Rate_Pct`

**JURISDICTION_RULES**(`Jurisdiction`, Max_THC_Pct)  
FD: `Jurisdiction -> Max_THC_Pct`

---

## BCNF - Boyce-Codd Normal Form

For every functional dependency `X -> Y`, `X` should be a super key.

| Table | FD | BCNF Check |
|---|---|---|
| Cooperatives | Coop_ID -> Name, Jurisdiction, GI_Registry_Code | Coop_ID is key. OK |
| Artisans | Artisan_ID -> Name, Coop_ID, Joined_On | Artisan_ID is key. OK |
| Batches | Batch_ID -> Coop_ID, Artisan_ID, Product, HS_Code, Weight_Kg, Created_On | Batch_ID is key. OK |
| Batch_Materials | (Batch_ID, Material) is key | Composite key. OK |
| Orders | Order_ID -> Batch_ID, Buyer, Dest_Jurisdiction, Quantity, Unit_Price, Currency | Order_ID is key. OK |
| Tariff_Schedule | HS_Code, Origin, Dest -> Rate_Pct | Composite key. OK |
| Jurisdiction_Rules | Jurisdiction -> Max_THC_Pct | Jurisdiction is key. OK |

**Result:** The final design is in BCNF (for the modeled project tables).