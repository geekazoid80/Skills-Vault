# Cloudflare DNS backup and export

A read-only backup of every zone is cheap, and a lapsed registration or a deleted zone is not recoverable from Cloudflare. Verified against a real account (December 2026).

## What to read (GET only)

| Item | Endpoint | Pitfall that misleads |
|---|---|---|
| Records | `GET /zones/{id}/dns_records` (paged) | Page through all results; the first page is not the zone. |
| BIND export | `GET /zones/{id}/dns_records/export` | Two lines change on every export (see below). |
| DNSSEC | `GET /zones/{id}/dnssec` | None. |
| Settings | `GET /zones/{id}/settings/{name}` | Read one by one. |
| Redirect rules | `GET /zones/{id}/rulesets/phases/http_request_dynamic_redirect/entrypoint` | HTTP 404 "could not find entrypoint ruleset" means the zone has no redirect rules. Record "none", not an error. |
| Page rules | `GET /zones/{id}/pagerules` | An account-owned token gets HTTP 400 "Page Rules endpoint does not support account owned tokens". Record "not readable", never zero. Granting Page Rules Read does not help. |
| Registrar list | `GET /accounts/{account_id}/registrar/domains` | Permission "Registrar Domains Read". Fields seen: `name`, `expires_at`, `auto_renew`, `locked`, `current_registrar`. |

Registrar notes. Cloudflare's API reference lists a `supported_tld` field on each item, and Cloudflare is the registrar only for TLDs it carries. A zone can therefore sit in the account while the registration is at another registrar, so the registrar list is not a list of your zones. Check those domains by public RDAP (some TLDs have none, so say "check by hand", not "failed"). The API reference marks this list endpoint deprecated, with end of life on 2026-09-27, and it still answered in December 2026; keep a fallback to the newer registrations endpoint. Source: Cloudflare API reference, Registrar, Domains, List (developers.cloudflare.com/api/resources/registrar/subresources/domains/methods/list/). I found no official page listing the supported TLDs, so read the TLD question from the API rather than assume it.

## The BIND export is never byte-stable

Cloudflare changes two lines on every export: the SOA serial and the `;; Exported:` time. A change-only store that saves the raw export writes a new copy every run. Normalise both (keep the line, replace the value with a fixed placeholder) and say so in the file. Prove it: run the export twice against the live account and diff. The second run must show no new copies. A diff of one run against a stored file proves nothing.

A restored file then carries a placeholder serial. That is fine for a Cloudflare import (Cloudflare assigns its own), but set a real serial before loading it into another DNS server.

## Pattern for a read-only DNS backup

1. Deterministic content files: sort records by type, name, content; keep no timestamps inside content files. Put the run time only in a manifest.
2. Store a dated copy only when a file's content hash changes.
3. Refuse to run when the store directory is missing. Never create it silently on a wrong mount.
4. Report a vanished zone (in the last run, not in this one) rather than dropping it.
5. A per-zone failure must not abort the other zones, and must make the run non-clean (non-zero exit).
6. Use a read-only token. A backup job that can write is a deletion risk.

## Red flags

- A page-rules count of zero from an account-owned token. It is an unread value.
- A backup that has only ever run once. Run it twice and diff.
- A store directory the job creates for itself.
- Treating the registrar list as the zone list.
