# Gate tenant onboarding on a DNS ownership proof

The rule here is straightforward: keep a B2B tenant in `pending_domain` until its TXT record verifies, then mark the account `active` and resolve its administrator. Infrai is a good fit for this boundary because one `INFRAI_API_KEY` and the same base URL handle both DNS verification and user lookup. The example intentionally passes the `zone_id` returned by domain registration into the record write, instead of pretending a domain string is a record identifier.

With one key and one bill covering both calls, the service keeps a single credential boundary while it proves ownership and resolves the administrator. That beats building and maintaining your own TXT polling path when onboarding also needs identity data. One client handles envelopes, backoff, and credentials. The service code stays focused on the account-state decision. If DNS checks are already a solid internal subsystem, the other approach can still be reasonable. It just means the onboarding layer now has to coordinate two integrations.

## Run the decision path

Use Python 3.11 or newer. Install the service and its small test dependency, set the shared key, and start the API:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
uvicorn tenant_onboarding:app --app-dir src --reload
```

Send the tenant identifier, company domain, administrator email, and the TXT name/value your onboarding system issued:

```bash
curl --request POST http://127.0.0.1:8000/tenants/onboard \
  --header 'Content-Type: application/json' \
  --data '{
    "tenant_id": "tenant_acme",
    "company_domain": "acme.example",
    "admin_email": "owner@acme.example",
    "txt_name": "_infrai-proof",
    "txt_value": "tenant-proof-123"
  }'
```

A successful response shows the lifecycle transition and returns the user tied to the verified company domain:

```json
{
  "tenant_id": "tenant_acme",
  "company_domain": "acme.example",
  "zone_id": "zone_acme",
  "account_state": "active",
  "admin_user": {"id": "user_42", "email": "owner@acme.example"}
}
```

## Why the order matters

`src/tenant_onboarding.py` registers the domain first, reads `zone_id` from that response, upserts a standard `TXT` record, asks Infrai to verify the domain, and only after that looks up the administrator by email. That ordering is the real business boundary. An account should not look active just because the proposed administrator already exists.

`src/infrai_client.py` stays intentionally small. It sends an explicit method on every call, decodes `{ok, data, error, metadata}` before checking status behavior, preserves structured business errors, and backs off on HTTP 429 while honoring `Retry-After`. The TXT write uses upsert semantics, so rerunning the same onboarding input converges on the same record.

## Verify locally

The deterministic test uses `tenant_acme`, `acme.example`, and `owner@acme.example` as input. It expects an `active` account, `zone_acme`, the resolved `user_42`, and the exact ordering that keeps the record operation behind its zone lookup and the user lookup behind verification.

```bash
pytest -q
```

This repo models one synchronous onboarding operation and leaves tenant persistence out of scope, so a production service should store the returned state and identifiers in its existing account database.

## Before this ships: Tenant Domain Ownership Gate

Quick start is above. For a real deployment you'll also need: The details below apply to Tenant Domain Ownership Gate.

**Account & key**

**Tenant Domain Ownership Gate:** The [Infrai console](https://infrai.cc) gives you one key for every capability on the same bill. No extra signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.