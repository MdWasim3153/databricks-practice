# Day 2: Spark Depth (Joins, Nested Data, SQL, Formats)

**Goal:** Real-world messy data (joins, nested JSON, multiple formats) Spark mein handle karna.

## 1. Problem first (20 min)

> `orders` (Day 1 data) ko `customers` table se join karo (khud 10k customers ka chhota CSV banao). Ek JSON file banao jisme order ke andar `items` ka array ho. Use flat table banao.

Note karo: join kaunsa laga? Nested array kaise todoge?

## 2. Seekhna (90 min)

- [ ] Join types: inner, left, right, full, semi, anti
- [ ] Aggregations: `count`, `sum`, `avg`, `countDistinct`, `collect_list`
- [ ] Built-in functions: string, date, null handling (`coalesce`, `when/otherwise`)
- [ ] UDF vs built-in function (UDF slow kyun hota hai?)
- [ ] Spark SQL, temp view vs global temp view
- [ ] Nested data: struct, array, map, `explode`, `from_json`
- [ ] File formats: CSV vs JSON vs Parquet (columnar kya hai?)
- [ ] `dropDuplicates`, `distinct`, `union`, `unionByName`

## 3. Hands-on (90 min)

1. Inner join aur left join ka row count compare karo.
2. Anti join se woh customers nikalo jinhone kabhi order nahi kiya.
3. Nested JSON read karo, `explode` se flat karo.
4. Ek Python UDF likho, phir wahi built-in function se karo. Time compare karo.
5. Null handling: 5% data mein nulls daalo, `coalesce` se fix karo.
6. Same data CSV, JSON, Parquet mein save karo. Size aur read time compare karo.
7. Ek complex query SQL mein likho (join + group by + having).

## 4. Mini-build + note (30 min)

- Repo mein `02_joins_nested.py` commit karo.
- Note: "Parquet kyun best hai analytics ke liye?"

## Recall questions

1. Semi join aur anti join kab use karoge?
2. UDF built-in se slow kyun hota hai?
3. `explode` ka kaam kya hai?
4. Columnar format se query kaise tez hoti hai?

**Done when:** nested JSON ko bina Google kiye flatten kar paye.
