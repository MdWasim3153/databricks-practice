# Day 9: Engineering Practices + Azure Integration

**Goal:** Code ko Git/CI-CD se dev se prod bhejna, aur Azure services ke saath jodna. Tumhara DevOps background yahan kaam aayega, to thoda time bachega: bachaya hua time Day 4-6 ke weak topics ko do.

## 1. Problem first (20 min)

> Notebook ka code dev workspace mein hai. Prod mein manually copy-paste kiye bina kaise bhejoge? Password code mein nahi hona chahiye. Aur Oracle se data kaise laoge?

## 2. Seekhna (90 min)

- [ ] Git folders (Repos), branching flow
- [ ] Databricks Asset Bundles: `databricks.yml`, targets (dev/prod), deploy/run
- [ ] CI/CD: GitHub Actions ya Azure DevOps pipeline se bundle deploy
- [ ] Databricks CLI, REST API, Python SDK (overview)
- [ ] Testing: `pytest` se transformation functions test karna
- [ ] Secrets: secret scopes, Azure Key Vault backed scope
- [ ] ADLS Gen2 access (external location / mount nahi, UC way)
- [ ] ADF se Databricks notebook/job chalana
- [ ] JDBC se Oracle/SQL Server read-write
- [ ] Event Hubs/Kafka (overview), Lakehouse Federation (overview)

## 3. Hands-on (90 min)

1. Repo ko Databricks Git folder se jodo, branch banao, commit/push karo.
2. `databricks.yml` likho: ek job, do targets (dev, prod).
3. CLI install karo, `databricks bundle validate` aur `deploy` chalao.
4. Ek transformation function ka `pytest` test likho.
5. Secret scope banao (Free Edition mein limited ho to command likh ke rakho).
6. JDBC se Oracle ya kisi bhi database se ek table read karne ka code likho.
7. Ek GitHub Actions workflow file likho jo push par bundle deploy kare.
8. ADF pipeline mein Databricks activity ka flow diagram/note banao.

## 4. Mini-build + note (30 min)

- Repo mein `databricks.yml`, `.github/workflows/deploy.yml`, `tests/` commit karo.
- Note: "Secret code mein kyun nahi?"

## Recall questions

1. Asset Bundle ka fayda kya hai manual deploy se?
2. Dev aur prod targets alag kyun?
3. Secret scope kaise kaam karta hai?
4. ADF kab use karoge, Databricks Workflow kab?

**Done when:** ek command se code dev par deploy ho jaye, aur ek CI file likhi ho.
