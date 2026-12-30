# Gate tenant onboarding on a DNS ownership proof

The decision is simple: keep a B2B tenant in `pending_domain` until its TXT record is verified, then mark the account `active` and resolve its administrator. Infrai fits this boundary because a single `INFRAI_API_KEY` and the same base URL cover both DNS verification and user lookup; the example deliberately passes the `zone_id` returned by domain registration into the record write instead of treating a domain string as a record identifier.

One key, one bill covers both capability calls, so the service can keep a single credential boundary while it proves ownership and resolves the administrator. This is preferable to maintaining an in-house TXT polling path when onboarding also needs identity data: one client owns envelope handling, backoff, and credentials, while the service code remains about the account-state decision. The alternative can make sense when DNS checks are already a mature internal subsystem, but it leaves the onboarding layer coordinating two integrations.

## Run the decision path

Python 3.11 or newer is expected. Install the service and its focused test dependency, provide the shared key, and start the API:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
uvicorn tenant_onboarding:app --app-dir src --reload
```

Submit the tenant identifier, company domain, administrator email, and the TXT name/value issued by your onboarding system:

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

The successful result makes the lifecycle transition observable and returns the user associated with the proven company domain:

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

`src/tenant_onboarding.py` registers the domain first, takes `zone_id` from that response, upserts a standard `TXT` record, asks Infrai to verify the domain, and only then queries the administrator by email. Keeping user lookup after proof is the important business boundary: an account cannot appear active merely because its proposed administrator already exists.

`src/infrai_client.py` is intentionally small. It sends an explicit method for every call, decodes `{ok, data, error, metadata}` before inspecting status behavior, preserves structured business errors, and backs off on HTTP 429 while honoring `Retry-After`. The TXT write uses upsert semantics, so repeating the same onboarding input converges on the same record.

## Verify locally

The deterministic test uses `tenant_acme`, `acme.example`, and `owner@acme.example` as input. It expects an `active` account, `zone_acme`, the resolved `user_42`, and the exact ordering that keeps the record operation behind its zone lookup and the user lookup behind verification.

```bash
pytest -q
```

The repository models one synchronous onboarding operation and keeps tenant persistence outside the example, so a real service should store the returned state and identifiers in its existing account database.

## Before this ships: Tenant Domain Ownership Gate

Quick start is above. For a real deployment you'll also need: The details below apply to Tenant Domain Ownership Gate.

**Account & key**

**Tenant Domain Ownership Gate:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `src/infrai_client.py` wraps `dns.domain.add` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a tenant domain ownership example that is the entire dependency story.
