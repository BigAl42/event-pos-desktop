---
name: auditing-security
description: >-
  Systematisches Security-Audit für Credit-Tracker (OWASP, Secrets, Auth/ACL,
  Injection, Abhängigkeiten). Nutzen bei „Security prüfen“, „Audit“,
  „Vulnerabilities“, „härten“, „Secrets checken“, oder vor Release/Deploy.
---

# Security Audit (Credit-Tracker)

Code-Review-Audit (kein Penetrationstest). Quelle angepasst von
[awesome-cursor-skills / auditing-security](https://github.com/spencerpauly/awesome-cursor-skills/blob/main/resources/auditing-security/SKILL.md).

Stack-Kontext: Next.js App Router, better-auth, Drizzle/Postgres, Haushalt-ACL,
finanzielle PII (Kredite, Vorsorge).

## Wann

- User fragt nach Security-Audit, Vulnerabilities, Härten
- Vor Merge auf `main` / Production-Deploy bei Auth-, ACL- oder Daten-Änderungen
- Verdacht auf Leak (Secrets, Stack-Traces, fremde Haushaltsdaten)

## Ablauf

### 1. Hardcoded Secrets & Env

Suchen in Source (nicht nur `.env`):

- Muster: `password=`, `secret=`, `token=`, `api_key=`, `BETTER_AUTH_SECRET`, `DATABASE_URL`
- AWS (`AKIA…`), Stripe (`sk_live_…`), GitHub (`ghp_…`), Base64-Credentials
- Committed: `.env`, `config.json` mit Credentials, `*.pem`

Prüfen:

```bash
git ls-files | rg -i '\.env$|\.pem$|credentials|secret'
rg -n -i 'password\s*=|secret\s*=|api[_-]?key|sk_live_|ghp_|AKIA' --glob '!**/*.md' src scripts docker
```

`.gitignore` muss `.env`, `.env.*` (außer `.env.example`), `*.pem`, `/data`, `/backups` ausschließen.

### 2. Authentication & Authorization

**Auth (better-auth)** — `src/lib/auth.ts`, `src/lib/session.ts`, `src/middleware.ts`:

- Alle geschützten Routes/Server Actions nutzen `requireSession()` / Session-Check **serverseitig**
- Passwort-Policy: min. Länge (aktuell 10); kein MD5/SHA1-Hashing selbst bauen
- Session: HTTP-only Cookies, sinnvolle `expiresIn` / `updateAge`
- `trustedOrigins` / `BETTER_AUTH_URL` / `NEXT_PUBLIC_APP_URL` nicht wildcard in Prod
- Signup-Gate: `registration.ts` / Invite-Bypass nicht umgehbar ohne Secret

**Access-Gate** — `src/lib/access-gate.ts`, Middleware:

- Entry-Token nicht in Client-Bundles hardcoden; Vergleich timing-sicher wo möglich
- `/api/traefik-auth` und Static-Assets korrekt ausgenommen (kein versehentliches Open-Relay)
- Gate-Cookie-Optionen: Secure/HttpOnly/SameSite in Prod prüfen

**Haushalt-ACL** (Teilen-Grenze = Haushalt, kein globales User-Verzeichnis):

- Projekte, Kredite, Vorsorge nur über `household-access` / `vorsorge-access`
- Server Actions prüfen `canManageHousehold` / Membership **vor** Mutationen
- Einladungen **nur per E-Mail** — keine Endpoint-Liste aller User
- IDOR: UUID in FormData/Params darf keinen Zugriff auf fremde `householdId` / Profile erlauben

### 3. Injection & unsichere Patterns

- **SQL**: Drizzle-Query-Builder / parametrisierte Queries; keine String-Konkatenation in Roh-SQL
- **XSS**: `dangerouslySetInnerHTML`, unescaped User-Input in Templates
- **Command injection**: `exec` / `eval` / `child_process` mit User-Input (Scripts/handbook)
- **Path traversal**: Dateipfade aus Request/Form ohne Normalisierung/Allowlist

```bash
rg -n 'dangerouslySetInnerHTML|innerHTML|\.exec\(|eval\(|child_process' src scripts
rg -n 'sql`|execute\(|\.query\(' src
```

### 4. Dependency-Security

```bash
npm audit --omit=dev
```

- Bekannte CVEs und veraltete kritische Packages flaggen
- Zu weite Ranges (`*`, sehr loose `^`) bei security-sensitiven Deps notieren

### 5. CORS, Headers, Transport

- Kein `Access-Control-Allow-Origin: *` in Production
- Security-Headers prüfen (`next.config.ts`, Middleware, Reverse-Proxy): CSP, `X-Frame-Options`, `X-Content-Type-Options`, HSTS
- Cookies: Secure + HttpOnly in Prod hinter HTTPS

### 6. Data Exposure (Finanz-/Haushaltsdaten)

- API-/Action-Responses: keine Password-Hashes, keine internen Secrets, minimale PII
- Fehler: keine Stack-Traces / SQL-Details an Clients in Production
- Logs: keine Klartext-Passwörter, Session-Tokens, vollständige Kontoverbindungen
- Vorsorge/Kredite: Partner sieht nur gemeinsame Haushaltsdaten — keine Cross-Household-Leaks
- Modulgrenze: keine Vorsorge-Logik in Loan-Math und umgekehrt (kein „Instrument“-Leak über falsche Joins)

### 7. Report

Zusammenfassung mit Severity pro Finding:

| Severity | Wann |
|---|---|
| Critical | Secrets in Git, Auth-Bypass, Cross-Household-Zugriff |
| High | SQLi/XSS/Command-Injection, fehlende Server-ACL |
| Medium | fehlende Headers, zu lange Sessions, verbose Errors |
| Low | Dependency-Noise, Defense-in-Depth |

Pro Finding: **Datei:Zeile**, Kurzbeschreibung, empfohlener Fix. Keine echten Secrets im Report wiederholen (nur Typ + Ort).

## Harte Regeln (Projekt)

- Teilen-Grenze = **Haushalt**; niemals alle Accounts listen
- Einladungen nur per E-Mail
- Kredite (`annuity`/loans) und Vorsorge getrennt halten
- Audit = Code-Review; für Automaten zusätzlich `npm audit`, optional Trivy/Snyk empfehlen
- OWASP Testing Guide / OWASP Top 10 als Referenz, nicht als Checkbox-Theater

## Schnell-Checkliste

1. Secrets / `.env` nicht committed
2. Jede Mutation: Session + Household-Membership
3. Keine User-Picker über alle Accounts
4. `npm audit` gelaufen
5. Report mit Severity + Fix-Hinweisen

## Post-quantum readiness (all repos)

Playbook: [Post-quantum readiness](/okf/guides/post-quantum-readiness.md). Consumer file: `okf/security/crypto-inventory.md`.

| Check | Pass criteria |
|-------|----------------|
| Inventory exists | `okf/security/crypto-inventory.md` lists TLS termination, secrets paths, rotation owner |
| Public TLS | TLS 1.2+ documented; HSTS on user-facing HTTPS where applicable |
| Secrets in git | `git ls-files` has no live `.env`, VAPID private keys, PEM private keys |
| At-rest backups | GCS/upload path documents CMEK or client-side encryption intent |
| Long-lived asymmetric | RSA/EC certs and VAPID have rotation date; kassensystem-style P2P pins documented |
| Custom crypto | No hand-rolled KEM/signatures in app source |
| PQC pilot | Infra doc notes Traefik/Tailscale re-check date for hybrid TLS |
