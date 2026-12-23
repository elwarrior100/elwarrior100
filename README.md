# Hi, I'm Stéphane Monteiro 👋

I build **end-to-end industrial data platforms** — from the Modbus sensor to the
management KPI — running at **zero cost** and delivered by **GitOps**.

- 🔧 **Industrial data end-to-end** — a simulated factory (pump, motor, chiller) speaks
  Modbus RTU over RS-232 → OPC UA → versioned data lake (lakeFS) with bronze/silver/gold
  layers, quality gates enforced by lakeFS hooks, business KPIs and ML models that predict
  failures hours ahead. Write-Audit-Publish: nothing reaches gold without a gate, and every
  release ships with a tag + manifest and sub-second rollback.
- 🚀 **GitOps for real** — Argo CD delivers everything to two k3s clusters: local (a Mac) and
  production (an Oracle Cloud Always Free VM). Promotion local → production is a fast-forward
  of protected branches, gated on green CI.
- 💸 **Zero cost** — everything fits in the Always Free tier (2 OCPU / 12 GB); a cost guard
  stops the VM at €1/month. Nightly backups to Object Storage and a from-scratch rebuild
  drilled in 1 h 37 min.

## Flagships

- [modbus_data_plataform](https://github.com/elwarrior100/modbus_data_plataform) — the industrial pipeline and the ML
- [platform](https://github.com/elwarrior100/platform) — the zero-cost GitOps platform
- [industrial-ui](https://github.com/elwarrior100/industrial-ui) — the platform's own UI (FastAPI + React)

## Stack

Modbus · OPC UA · Python · Airflow · lakeFS · SeaweedFS · Kubernetes (k3s) · Argo CD · Terraform · PostgreSQL/TimescaleDB · Grafana · FastAPI · React · time-series ML
