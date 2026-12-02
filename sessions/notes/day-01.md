# Day 1: Foundation + Spark Basics

**Goal:** Databricks ka workspace chalana aur Spark DataFrame se basic analysis karna.

## 0. Sample data banao (setup, 15 min)

Notebook mein ye chalao (Python), 1 million rows ka sales data banega:

```python
import pandas as pd, numpy as np
n = 1_000_000
rng = np.random.default_rng(42)
df = pd.DataFrame({
    "order_id": np.arange(n),
    "product": rng.choice([f"P{i:03d}" for i in range(200)], n),
    "qty": rng.integers(1, 10, n),
    "price": rng.integers(50, 5000, n),
    "order_date": pd.to_datetime("2025-01-01") + pd.to_timedelta(rng.integers(0, 365, n), unit="D"),
})
df.to_csv("/tmp/sales.csv", index=False)
```
Phir file ko Volume mein copy karo (Catalog Explorer se Volume banao, `dbutils.fs.cp` use karo).

## 1. Problem first (20 min)

> Har month ke top 3 products (total revenue = qty x price) nikalo. Pehle Pandas se karo.

Note karo: kahan atke? Kya 20 GB file hoti to kya hota?

## 2. Seekhna (90 min)

- [ ] Data lake vs warehouse vs lakehouse
- [ ] Architecture: control plane vs data plane
- [ ] Workspace, notebooks, magic commands (`%sql`, `%python`, `%md`)
- [ ] `dbutils.fs`, `dbutils.widgets`, Volumes
- [ ] Spark DataFrame: `read`, `select`, `filter`, `withColumn`, `groupBy`, `agg`, `orderBy`
- [ ] Transformation vs Action
- [ ] Lazy evaluation: kyun `filter` turant nahi chalta?

## 3. Hands-on (90 min)

1. CSV ko Spark se read karo (header + inferSchema, phir explicit schema).
2. Total revenue per product nikalo.
3. Month column banao (`month(order_date)`).
4. Monthly revenue per product, sorted.
5. Same data SQL (`createOrReplaceTempView`) se nikalo.
6. Result ko Parquet mein save karo.
7. `df.count()` aur `df.filter(...)` mein action/transformation ka fark print karke dekho.
8. Ek widget banao jisse month choose ho.

## 4. Mini-build + note (30 min)

- Repo mein `01_explore_sales.py/ipynb` commit karo.
- Note likho: "Pandas vs Spark kab kaun?"

## Recall questions (kal subah)

1. Lakehouse warehouse se kaise alag hai?
2. Control plane aur data plane mein kya rehta hai?
3. Transformation aur action mein kya fark hai? 2 examples do.
4. Lazy evaluation ka fayda kya hai?

**Done when:** monthly top-3 products Spark se bina Pandas ke nikal paye (window function Day 3 mein aayega, abhi groupBy + sort se jugaad chalega).
