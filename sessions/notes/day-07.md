# Day 7: Workflows (Jobs) + Compute

**Goal:** Pipeline ko automatic chalana, fail hone par alert, aur compute cost samajhna.

## 1. Problem first (20 min)

> Bronze, Silver, Gold notebooks roz subah 6 baje order mein chalne chahiye. Silver fail ho to Gold na chale, aur mail aaye. Aur cluster band karna bhool gaye to bill aata hai.

Socho: ADF mein ye kaise karte? Yahan equivalent kya hoga?

## 2. Seekhna (90 min)

- [ ] Jobs/Workflows: tasks, dependencies, task values
- [ ] Parameters aur widgets
- [ ] Schedules, triggers (file arrival)
- [ ] Retries, timeouts, alerts, repair run
- [ ] Job cluster vs all-purpose cluster
- [ ] Serverless compute, SQL warehouses
- [ ] Cluster policies, pools, autoscaling, auto-termination
- [ ] Runtime versions, Photon
- [ ] Cost control basics: kya sabse mehnga padta hai?

## 3. Hands-on (90 min)

1. 3 tasks ka job banao: bronze -> silver -> gold.
2. Parameter pass karo (`run_date`).
3. Silver mein jaan-boojh kar error daalo, dekho Gold skip hota hai.
4. Retry aur failure notification lagao.
5. Repair run karo.
6. Daily schedule lagao.
7. Job cluster aur all-purpose cluster ka cost/duration theory se compare karo.
8. Cluster policy ka draft likho (max workers, auto-termination).

## 4. Mini-build + note (30 min)

- Job ka JSON/YAML export karke repo mein `07_workflow/` mein rakho.
- Note: "ADF pipeline vs Databricks Workflow: similarities aur differences."

## Recall questions

1. Job cluster kyun sasta padta hai?
2. Repair run kya karta hai?
3. Cluster policy kis problem ko solve karti hai?
4. Serverless kab choose karoge?

**Done when:** 3-task job schedule ke saath chale aur failure par downstream tasks skip hon.
