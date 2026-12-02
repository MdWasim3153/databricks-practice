# Day 10: Capstone + Mock Test

**Goal:** Sab kuch jod ke ek end-to-end pipeline banana. Shaam ko test se gap pehchanna.

## Capstone: Incremental Sales Pipeline

Tumhare HEARS-to-MOSAIC jaisa hi: source se incremental data, bina duplicate, monitored.

### Requirements

1. **Source:** Landing folder (ya Oracle/JDBC) se roz nayi files.
2. **Bronze:** Auto Loader se raw data, schema evolution on.
3. **Silver:** Dedupe, type cast, bad rows quarantine table mein, `MERGE` se upsert.
4. **Gold:** Monthly revenue per product, top 3 per month (window function).
5. **Quality:** Expectations/checks (not null, qty > 0).
6. **Orchestration:** Workflow, 3+ tasks, retries, failure alert, daily schedule.
7. **Governance:** Unity Catalog mein `dev` catalog, Gold par finance group ko `SELECT`, email column mask.
8. **Deploy:** Asset Bundle, dev aur prod targets, GitHub par code.
9. **Docs:** README mein architecture diagram (boxes + arrows) aur 5 line ka explain.

### Time split (3 hrs build)

| Time | Kaam |
|---|---|
| 0:00-0:20 | Design: layers aur tables ka naam likho |
| 0:20-1:30 | Bronze + Silver + Gold |
| 1:30-2:15 | Workflow + UC permissions |
| 2:15-3:00 | Bundle + README + test run |

## Mock test (1 hr, shaam ko)

Databricks Data Engineer Associate style questions. Official practice material ya sample questions use karo. Timer lagao, notes mat dekho.

Result ko `progress-tracker.md` ke Mistakes Log mein likho, topic-wise.

## Next 7 din

- Mock test ke weak topics dobara (Day files wapas kholo).
- 2-3 aur mock tests.
- Phir Associate certification ka plan. Exam ka latest outline official Databricks site par check karo.

## Recall questions

1. Poora pipeline 2 minute mein bolke samjhao (jaise interview mein).
2. Agar source mein schema badal jaye to kahan kya tootega?
3. Pipeline fail ho to kaise debug karoge?
4. Cost kam karne ke 3 tareeke?

**Done when:** pipeline schedule par chale, GitHub par code ho, aur tum use bina dekhe explain kar sako.
