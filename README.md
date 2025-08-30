# g-oss-edr-siem — Wazuh (EDR/SIEM)

**What:** Self-hosted Wazuh manager + indexer + dashboard for endpoint telemetry, alerts, and basic SIEM.

**Why:** Replace/offset commercial SIEM/EDR costs for Tier‑1/2 workflows; centralize agent telemetry.

**Includes**
- `wazuh.manager`, `wazuh.indexer` (OpenSearch), `wazuh.dashboard`

**Quick start**
```bash
cp .env.example .env
docker compose up -d
# Dashboard: http://localhost:5601  (default creds in Wazuh docs; change immediately)
```

**Notes**
- Size indexer for ingest volume; enforce retention ILM.
- Pair with FleetDM/osquery for deep inventory.
