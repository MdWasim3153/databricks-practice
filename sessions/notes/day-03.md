# Day 3: Window Functions + Performance

**Goal:** Top-N problems window functions se karna aur slow query ko debug karna.

## 1. Problem first (20 min)

> Day 1 ka "monthly top 3 products" ab sahi tarah se nikalo: har month mein sirf top 3, ties handle karke. Phir ek join query chalao jo slow hai, Spark UI mein dekho kyun.

## 2. Seekhna (90 min)

- [ ] Window: `partitionBy`, `orderBy`, frame (`rowsBetween`)
- [ ] `row_number`, `rank`, `dense_rank` ka fark
- [ ] `lag`, `lead`, running total, moving average
- [ ] Partitions: `repartition` vs `coalesce`
- [ ] Shuffle kya hai aur kab mehnga hota hai
- [ ] Broadcast join, `broadcast()` hint
- [ ] Data skew, AQE (Adaptive Query Execution)
- [ ] `cache` / `persist`, kab nahi karna
- [ ] `explain()` padhna: physical plan
- [ ] Spark UI: Jobs, Stages, Tasks, Shuffle read/write

## 3. Hands-on (90 min)

1. `row_number` se monthly top 3 (SQL aur DataFrame dono).
2. `rank` vs `dense_rank` ka output compare karo (ties daalo).
3. Running total per product.
4. Customer ke pichle order se gap (days) `lag` se.
5. Big table + small table join, pehle normal, phir `broadcast()`. `explain()` compare karo.
6. Ek product ko jaan-boojh kar skewed banao (50% rows), Spark UI mein tasks ka time dekho.
7. `repartition(8)` vs `coalesce(2)` ke baad partition count print karo.

## 4. Mini-build + note (30 min)

- Repo mein `03_window_perf.py` commit karo.
- Note: "Shuffle se bachne ke 3 tareeke."

## Recall questions

1. `rank` aur `dense_rank` mein kya fark?
2. Broadcast join kab achha hai, kab nahi?
3. Skew kaise pehchanoge Spark UI mein?
4. `repartition` aur `coalesce` mein kya fark?

**Done when:** Spark UI mein ek slow stage pehchan ke bata paye ki wahan kyun slow hai.
