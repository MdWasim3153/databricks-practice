# Day 6: Medallion Architecture + Declarative Pipelines

**Goal:** Raw data se Bronze, Silver, Gold layers banana aur data quality rules lagana.

## 1. Problem first (20 min)

> Raw JSON mein bad rows hain (null order_id, negative qty). Reporting team ko clean table chahiye, aur bad rows alag se review ke liye chahiye. Source mein changes (updates/deletes) bhi aate hain.

## 2. Seekhna (90 min)

- [ ] Medallion: Bronze (raw), Silver (clean), Gold (business)
- [ ] Kaunsi transformation kis layer mein
- [ ] Lakeflow Declarative Pipelines (pehle DLT): streaming tables, materialized views
- [ ] Expectations: `expect`, `expect or drop`, `expect or fail`
- [ ] `APPLY CHANGES INTO` (CDC), SCD Type 1 aur Type 2
- [ ] Declarative vs manual notebooks: tradeoff
- [ ] Pipeline run modes: triggered vs continuous

## 3. Hands-on (90 min)

1. Bronze: raw data as-is (Day 5 ka output).
2. Silver: dedupe, type cast, bad rows filter, quarantine table banao.
3. Gold: monthly revenue per product, top customers.
4. Same flow ko Declarative Pipeline mein likho (agar Free Edition mein available na ho to docs padho aur code likho, notebooks se logic chalao).
5. Expectations lagao: `order_id IS NOT NULL`, `qty > 0`.
6. SCD2 example: customer address change hone par history rakho.
7. Gold table par ek SQL query/dashboard banao.

## 4. Mini-build + note (30 min)

- Repo mein `06_medallion/` folder banao (bronze, silver, gold notebooks).
- Note: "SCD1 vs SCD2: kab kaun?"

## Recall questions

1. Bronze mein transformation kyun nahi karte?
2. Expectations ke 3 levels kaun se hain?
3. SCD2 mein kaunse extra columns chahiye?
4. Streaming table aur materialized view mein fark?

**Done when:** raw se gold tak ek chain chale aur bad rows alag table mein dikhein.
