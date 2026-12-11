---
name: hetzner-dns
description: Create, inspect, change or delete DNS records in the GhentCDH zones on Hetzner DNS (Hetzner project 13029860): ghentcdh.be, gemapt.be, gentgemapt.be, gentverrijkt.be, scheldegemapt.be, diplomata-belgica.be, narrative-sources.be, transpacificworlds.eu, and any other zone the project's API token can see. Any name within those zones is allowed. Creating a missing record is automatic; changing or deleting needs confirmation. Use when a new service needs a name in one of these domains (e.g. qas.<app>.ghentcdh.be), when such a name must be repointed or removed, or together with caddy-config-skill to publish a new service.
---

# GhentCDH DNS on Hetzner

The GhentCDH zones are hosted on Hetzner DNS (NS hydrogen/oxygen/helium) in Hetzner Cloud project **13029860** (console: https://console.hetzner.com/projects/13029860/dashboard) and managed through the **Hetzner Cloud API** (`https://api.hetzner.cloud/v1`). The legacy `dns.hetzner.com` API is not used. API reference: https://docs.hetzner.cloud/reference/cloud (OpenAPI: https://docs.hetzner.cloud/cloud.spec.json, see "Zone RRSets").

## Rules

- **Create** a record that does not exist: do it automatically, without asking.
- **Change** (other value, type or TTL) or **delete** an existing record: show the current record and the intended change, then ask for explicit confirmation (AskUserQuestion) first. No confirmation, no call.
- Never touch `@`, `NS`, `SOA` or `www` unless the user explicitly names them, and then still confirm.
- Never print the token. Only use it inside the `Authorization` header.
- Any zone the API token can access is allowed, and any name within it (any subdomain at any depth, for any environment: prd, qas, dev or none). The list is not fixed: check it with `GET /zones` (section 1). Refuse names in zones the token cannot see (UGent domains such as `*.ugent.be` are not managed here).

## 1. Setup

```bash
: "${HETZNER_DOMAIN_GHENTCDH_API_TOKEN:?HETZNER_DOMAIN_GHENTCDH_API_TOKEN is not set}"
API=https://api.hetzner.cloud/v1
ZONE=ghentcdh.be   # or whichever accessible zone the name belongs to
hz() { curl -sS -H "Authorization: Bearer $HETZNER_DOMAIN_GHENTCDH_API_TOKEN" -H 'Content-Type: application/json' "$@"; }
```

The token is a Hetzner Cloud API token of project 13029860. If `HETZNER_DOMAIN_GHENTCDH_API_TOKEN` is not set, tell the user the value is stored in Vault at https://vault.ghentcdh.ugent.be and ask them to export it (never ask them to paste it into the chat).

Zones the token can access (as of 2026-12-11): `ghentcdh.be`, `gemapt.be`, `gentgemapt.be`, `gentverrijkt.be`, `scheldegemapt.be`, `diplomata-belgica.be`, `narrative-sources.be`, `transpacificworlds.eu`. List them live:

```bash
hz "$API/zones?per_page=50" | python3 -c 'import json,sys; [print(z["name"], z["ttl"]) for z in json.load(sys.stdin)["zones"]]'
```

Pick `ZONE` as the longest accessible zone that the requested FQDN ends with; `NAME` is the FQDN minus `.$ZONE`.

Shell state does not persist between Bash calls: repeat this setup at the top of every command block.

## 2. Inputs

- **Name.** Any name in an accessible zone is allowed. Conventions for new GhentCDH services: `qas.<app>.ghentcdh.be` for qas, `dev.<app>.ghentcdh.be` for dev, `<app>.ghentcdh.be` for production; project domains (e.g. `gentgemapt.be`) use their own names. If the user gives an explicit FQDN, use it as is; otherwise ask for the app and env.
  The API uses the name relative to the zone, lowercase, without trailing dot: `NAME=qas.<app>` (apex is `@`). Labels: `[a-z0-9-]`, not starting or ending with `-`.
- **Target.** A **CNAME** to the ugent.be name of the Caddy host serving the site, with a trailing dot. Resolve it from the caddy-config host name:

  ```bash
  ssh -G <host> | awk '/^hostname /{print $2}'
  ```

  | caddy-config host | CNAME target |
  |---|---|
  | dockqas1 | `gcdhdockqas1.ugent.be.` |
  | lbqas | `gcdhlbqas.ugent.be.` |
  | dockprd1 | `gcdhdockprd1.ugent.be.` |
  | lbprd | `gcdhlbprd.ugent.be.` |
  | dash | `gcdhdash.ugent.be.` |

  A CNAME is not allowed at a zone apex (`@`, e.g. `gentgemapt.be` itself): there use A/AAAA records with the host's IPs (`dig +short <target> A` / `AAAA`), and confirm since `@` is protected (see Rules).

  If the user doesn't say which host: qas/dev services usually live on `dockqas1` (or behind `lbqas`). Ask if unclear.
- **TTL.** Default: the zone's default TTL (3600 for ghentcdh.be, 7200 for the others; see the zone list). Use 300 if the user expects to repoint it soon.

## 3. Look up first (always)

```bash
NAME=qas.myapp
hz "$API/zones/$ZONE/rrsets?name=$NAME" | python3 -c 'import json,sys; d=json.load(sys.stdin); [print(r["name"], r["type"], r.get("ttl"), [x["value"] for x in r["records"]], r.get("protection")) for r in d.get("rrsets", [])] or print("absent")'
dig +short "$NAME.$ZONE"
```

A CNAME cannot coexist with any other record at the same name, so check all types, not only CNAME.

## 4. Create (automatic, when the name is absent)

```bash
hz -X POST "$API/zones/$ZONE/rrsets" -d '{
  "name": "qas.myapp",
  "type": "CNAME",
  "ttl": 3600,
  "records": [{"value": "gcdhdockqas1.ugent.be.", "comment": "myapp qas"}]
}'
```

Response 201: `{"rrset": {...}, "action": {"id": ..., "status": "running"}}`. On 4xx/5xx the body is `{"error": {"code", "message", "details"}}`: report code and message and stop. Then wait for the action (section 7).

## 5. Name already exists

- Same type and value: report "already correct", nothing to do.
- Different value, same type: show current vs desired, **ask for confirmation**, then:

  ```bash
  hz -X POST "$API/zones/$ZONE/rrsets/$NAME/CNAME/actions/set_records" \
    -d '{"records": [{"value": "gcdhlbqas.ugent.be.", "comment": "myapp qas"}]}'
  ```

- Different type (for example an A record where a CNAME is wanted): show it, **ask for confirmation**, then delete the old RRSet (section 6) and create the new one (section 4).
- If `protection.change` is `true`, the API refuses changes. Tell the user; do not lift protection without explicit confirmation (`.../actions/change_protection` with `{"change": false}`).

## 6. Change TTL or delete (always confirm first)

Show the current RRSet (section 3) and ask for confirmation. Then:

```bash
# TTL
hz -X POST "$API/zones/$ZONE/rrsets/$NAME/CNAME/actions/change_ttl" -d '{"ttl": 300}'
# delete
hz -X DELETE "$API/zones/$ZONE/rrsets/$NAME/CNAME"
```

Both return `{"action": {...}}`.

Other actions on `.../rrsets/{name}/{type}/actions/`: `add_records`, `remove_records`, `update_records` (for multi-value RRSets such as TXT/A). These are changes too, so confirm first.

## 7. Wait and verify

```bash
ACTION_ID=123
for i in $(seq 1 20); do
  s=$(hz "$API/zones/actions/$ACTION_ID" | python3 -c 'import json,sys; a=json.load(sys.stdin)["action"]; print(a["status"], a.get("error") or "")')
  echo "$s"; case "$s" in success*|error*) break;; esac; sleep 1
done
dig +short "$NAME.$ZONE" @hydrogen.ns.hetzner.com   # authoritative, should match right away
dig +short "$NAME.$ZONE"                             # recursive, may lag (negative caching)
```

Action status is `running`, `success` or `error`.

## 8. With caddy-config-skill (new service)

Order: DNS record (this skill) → site config, commit, PR → sync, validate, reload → verify with curl → merge. DNS first, so that Caddy can obtain the Let's Encrypt certificate when it reloads. If the authoritative `dig` already returns the target but recursive resolvers lag, a first certificate attempt may fail; Caddy retries on its own.

## Afterwards

Report the FQDN, record type, target and TTL. Mention that auto (the IT inventory) should record the new domain and offer the `auto:audit` or `auto:auto` skill. Do not write to auto without confirmation.
