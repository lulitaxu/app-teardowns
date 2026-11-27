# App Teardowns

Static reverse-engineering reports on Android apps: API surface mapping, authentication flow analysis, and client-side security findings. All analysis is static (decompilation and string/endpoint extraction). No live traffic was intercepted and no production systems were tested.

## Reports

### MyGP (Grameenphone) — `mygp/`
MyGP 5.18.0 (version code 456), `com.portonics.mygp`.
Sample SHA-256: `5c6ea5b7390b30467fce6aa7f74ead325ebe273b647bbc2d6c964d6210ce1efc`

- `API-MAP.md` — full report: 167 literal-path Retrofit endpoints plus dynamic and hardcoded calls, auth/OTP flow, interceptor chain, and a deep dive on the History feature (`GET /mygpapi/v2/usage_history`, zero client parameters, identity bound to the Bearer token).
- `endpoints_raw.json` / `endpoints_url.txt` / `endpoints_appendix.md` — extracted endpoint data.
- `triage.txt` / `app_inspect.txt` — APK triage notes.

Headline findings: no certificate pinning, no request signing, `usesCleartextTraffic=true`, history data is server-side CDRs keyed by the authenticated session, never by a client-supplied number.

### Cirkle (Robi Axiata, formerly My Airtel BD) — `cirkle/`
Cirkle 10.15.3 (version code 10000100), `net.omobio.airtelsc`.
Base APK SHA-256: `224298cde96c2152dc93bc9a33cea19f1711ba035ebbdd29b3f1b16e2c7abb75`

- `API-MAP.md` — full report: 287 Retrofit endpoints across 32 interfaces, OTP and header-enrichment silent login flows, token storage analysis, and the History endpoints (zero-parameter, identity from the Bearer JWT).
- `endpoint_table.md` / `endpoints_partial.txt` / `interfaces_raw.txt` — extracted endpoint data.
- `triage.txt` / `app_inspect.txt` — APK triage notes.

Headline findings: auth tokens stored unencrypted in DataStore Preferences, cleartext traffic permitted to the production host and nine other domains/IPs, no certificate pinning, no request signing. One endpoint (`GET /billing/api/v1/recent/recharges?msisdn=`) accepts a client-supplied number; whether the server verifies ownership is not determinable statically and is flagged in the report as a question for the operator, not a tested claim.

## Not included

The APK binaries and decompiled source trees are not in this repo. They are the vendors' proprietary code; the sample hashes above let anyone verify they are analysing the same builds. Only the analysis written from them is published here.

## Method

jadx decompilation (partial, cross-checked with dexdump where jadx stalled), plus scripted triage and endpoint extraction. Limitations are noted inside each report.
