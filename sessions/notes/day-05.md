# Day 5: Auto Loader + Structured Streaming

**Goal:** Folder mein aane wali nayi files ko automatically ingest karna.

## 1. Problem first (20 min)

> Ek folder mein roz nayi CSV/JSON files aati hain. Har baar poora folder dobara padhna slow hai. Sirf nayi files process karni hain, aur agar job beech mein fail ho to wahin se wapas chale.

## 2. Seekhna (90 min)

- [ ] Batch vs streaming, micro-batch ka concept
- [ ] Auto Loader (`cloudFiles` format), directory listing vs file notification
- [ ] Schema inference, `schemaLocation`, schema evolution modes
- [ ] Rescued data column
- [ ] `COPY INTO` vs Auto Loader: kab kaun
- [ ] Checkpoints: kya store hota hai?
- [ ] Triggers: `availableNow`, `processingTime`
- [ ] Output modes: append, update, complete
- [ ] Watermark aur late data (overview)
- [ ] `foreachBatch` se `MERGE` karna

## 3. Hands-on (90 min)

1. Landing folder banao, 3 CSV files daalo.
2. Auto Loader se Delta (bronze) table mein load karo, `availableNow` trigger ke saath.
3. 2 nayi files daalo, dobara chalao: sirf nayi process hui? Verify karo.
4. Ek file mein extra column daalo, schema evolution dekho.
5. Ek galat format wali row daalo, rescued data column dekho.
6. `foreachBatch` mein `MERGE` lagao (Day 4 ka `upsert()` reuse karo).
7. Checkpoint folder delete karke dekho kya hota hai (sirf practice mein!).
8. Same kaam `COPY INTO` se karo, compare karo.

## 4. Mini-build + note (30 min)

- Repo mein `05_autoloader_bronze.py` commit karo.
- Note: "Checkpoint kyun zaroori hai?"

## Recall questions

1. Auto Loader normal `spark.read` se kaise behtar hai?
2. Checkpoint mein kya save hota hai?
3. `availableNow` trigger kab use karte hain?
4. `COPY INTO` aur Auto Loader mein kaunsa kab?

**Done when:** nayi file daalte hi sirf wahi process ho, aur restart par duplicate na bane.
