# Day 8: Unity Catalog + Admin Basics

**Goal:** Data governance: kaun kya dekh sakta hai, aur platform ke admin concepts.

## 1. Problem first (20 min)

> Gold table sirf finance team dekhe. Customers table mein email column masked ho. Aur bata sako ki ye gold table kis source se bani.

## 2. Seekhna (90 min)

- [ ] Metastore, catalog, schema, table, volume: 3-level namespace
- [ ] Users, groups, service principals
- [ ] `GRANT` / `REVOKE`, ownership, inheritance
- [ ] Storage credentials aur external locations
- [ ] Row filters aur column masks
- [ ] Lineage, system tables, audit
- [ ] Delta Sharing (overview)
- [ ] Admin: SCIM, personal access tokens, IP access lists, VNet injection (overview)
- [ ] Terraform provider for Databricks (overview, ek chhota example padho)

## 3. Hands-on (90 min)

1. Catalog `dev` aur schema `sales` banao, tables wahan rakho.
2. Ek group banao (Free Edition mein limited ho to docs ka example likho), `GRANT SELECT` do.
3. Column mask function likho (email ka sirf domain dikhe).
4. Row filter likho (user ke region ka data hi dikhe).
5. Lineage tab mein gold table ka source dekho.
6. `system.access` ya audit tables explore karo (jo available ho).
7. Ek Terraform file likho: catalog + schema + grant (apply nahi bhi karo to chalega).

## 4. Mini-build + note (30 min)

- Repo mein `08_uc_permissions.sql` aur `terraform/` folder commit karo.
- Note: "Hive metastore vs Unity Catalog."

## Recall questions

1. Unity Catalog ka 3-level namespace kya hai?
2. External location aur storage credential mein kya fark?
3. Column mask aur row filter kab use karte hain?
4. Service principal kyun use karte hain jobs ke liye?

**Done when:** bina dekhe `GRANT` statements likh paye aur lineage dikha paye.
