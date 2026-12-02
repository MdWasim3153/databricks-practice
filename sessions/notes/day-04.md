# Day 4: Delta Lake

**Goal:** Delta tables ke saath reliable updates, history aur rollback karna. Ye sabse important din hai.

## 1. Problem first (20 min)

> Roz naya data aata hai, kuch rows purani hain jo update hui hain. Plain Parquet mein append karoge to duplicates aayenge. Aur galti se ek UPDATE poori table par chal gayi, wapas kaise laoge?

Tumhara ADF incremental sync wala experience yahan kaam aayega. Socho: wahi cheez yahan kaise hogi?

## 2. Seekhna (90 min)

- [ ] Delta transaction log (`_delta_log`), ACID
- [ ] Managed vs external tables
- [ ] `INSERT`, `UPDATE`, `DELETE`, `MERGE INTO` (matched / not matched / not matched by source)
- [ ] Time travel: `VERSION AS OF`, `TIMESTAMP AS OF`, `DESCRIBE HISTORY`
- [ ] `RESTORE TABLE`
- [ ] Schema enforcement vs schema evolution (`mergeSchema`)
- [ ] Constraints (`NOT NULL`, `CHECK`)
- [ ] `OPTIMIZE`, Z-order, liquid clustering, small files problem
- [ ] `VACUUM` aur retention
- [ ] Change Data Feed (CDF), deletion vectors (overview)

## 3. Hands-on (90 min)

1. Sales data se Delta table banao.
2. 1000 rows update karne wala batch banao, `MERGE` se upsert karo.
3. `DESCRIBE HISTORY` dekho, ek purani version query karo.
4. Galti se `DELETE` chalao, `RESTORE` se wapas lao.
5. Naya column wala batch daalo: pehle fail dekho, phir `mergeSchema` se fix karo.
6. Ek `CHECK` constraint lagao, violating row daalke error dekho.
7. 100 chhote appends karo, `OPTIMIZE` se files count compare karo.
8. CDF on karo, changes padho.

## 4. Mini-build + note (30 min)

- Repo mein `04_delta_merge.py` commit karo: reusable `upsert()` function likho.
- Note: "MERGE vs overwrite vs append kab?"

## Recall questions

1. Delta Parquet se kaise alag hai?
2. `MERGE` ke 3 clauses kaun se hain?
3. `VACUUM` ke baad time travel kyun fail ho sakta hai?
4. `OPTIMIZE` kis problem ko solve karta hai?

**Done when:** bina dekhe ek `MERGE INTO` statement likh paye.
