# Cirkle (formerly My Airtel BD) — Static API Reverse-Engineering Report

**Target:** Cirkle — Robi Axiata PLC self-care app (Robi + Airtel Bangladesh)
**Package:** `net.omobio.airtelsc`
**Analyzed build:** 10.15.3 (versionCode 10000100), minSdk 32, targetSdk 36
**Method:** static analysis only. The app was never executed, no Robi/Airtel server was contacted, no login was attempted.
**Tooling:** skill triage scripts (`triage.py`, `app_inspect.py`, `extract_endpoints.py`), jadx 1.5.1 (JDK 17), Android build-tools `dexdump`/`apksigner`.

---

## 1. Sample identity and verification

| Item | Value |
|---|---|
| Downloaded container | `sample/cirkle-10.15.3-arm64.zip` (XAPK-style split bundle from the 4phone.app mirror), 41,302,865 B |
| Container SHA-256 | `e80172bbccdf75cbdc0ff4e5e5131ef11e0ffba2d6e339fc254bc96180bc1bc3` |
| Base APK | `sample/cirkle-10.15.3-base.apk`, 40,136,782 B (splits: `config.armeabi_v7a.apk`, `config.xxhdpi.apk`) |
| Base APK SHA-256 | `224298cde96c2152dc93bc9a33cea19f1711ba035ebbdd29b3f1b16e2c7abb75` |
| Base APK MD5 / SHA-1 | `8855d8ac2d7bee8db02ae983546aad81` / `85dcc8e80b953e35a48212d0966bfd67e5073a0c` |
| Signer | CN=myAirtel, OU=omobio; cert SHA-1 `a0ad24931c727c9abe570c914ddc8e870b9b79f0`, cert MD5 `5d0dacd29453d3b976c15fd8465a3a61`; Google Source Stamp signer also present |
| Verification | Signer cert SHA-1 matches the signature APKPure publishes for `net.omobio.airtelsc`; cert MD5 matches the value Uptodown publishes. The bundle is a genuine, unmodified Robi/Omobio release. (APKPure's published XAPK SHA-256 `84a80765854ad5334401bb04e06a1496cf54aa2542b4eabccd41271884217ba7` covers APKPure's own container and is not byte-comparable to the mirror zip; the signer match is the authenticity anchor.) |
| Note | Uptodown already lists a newer 10.16.0; this report covers 10.15.3 exactly. |

APKPure / APKMirror / Uptodown are Cloudflare-walled from this VM; the working route was a mirror's fresh-token download flow (same pattern as the MyGP run).

---

## 2. Framework verdict and architecture

**Native Android, Kotlin.** Evidence (`notes/triage.txt`, `notes/app_inspect.txt`): Kotlin metadata throughout, Jetpack Compose UI, Room, WorkManager, 3 dex files, 1,653 zip entries, overall entropy 7.07 (no packer). Triage's "cross-platform" hint is a false positive from a stray `mono` string. Application class `com.portonics.robi_airtel_super_app.revamp.RevampAirtelApplication`; launcher `SplashActivity`.

**Networking stack:** Retrofit 2 + OkHttp, Gson converter (`t32.f()` builds one client with `GsonConverterFactory`), DTOs are kotlinx-serialization/Parcelable data classes under `data/api/dto/**`. Dependency injection is a Hilt/Dagger-style generated component (`defpackage/t32.java`, ~96 lazy providers).

**Obfuscation state:** R8 renames almost all app code into the default package with short names (`defpackage/a5.java`, `defpackage/i96.java`, …). Three things survive and make the API fully recoverable:

1. DTO class and field names under `com.portonics.robi_airtel_super_app.data.api.dto` (kept for serialization), including `@SerializedName`-style annotations (`@yn7` in jadx output).
2. Kotlin `@Metadata` on every class (original property names).
3. Coroutine continuation class names (e.g. `UsageHistoryRepositoryImpl$getLoanHistory$1`, `AuthInterceptor$intercept$1$1`, `PreferenceStorage$save…`), which reveal the original class/method names of renamed classes.

**Two Retrofit stacks exist:**

1. **Main API client** — base URL `AppInfo.getBasePath()` = `https://myairtel-prod.robi.com.bd` (literal in `defpackage/mi.java`, which maps the host suffix `-stg`/`-dev`/`-preprod` to environment names and defaults to `live`). Serves 31 R8-renamed service interfaces in `defpackage/` plus the account interface `a5`. The `AuthInterceptor` (below) is attached to this client. The Retrofit provider itself sits in the undecompiled part of the DI graph; the base URL is corroborated by `AppInfo` (`data/model/AppInfo.java`: fields `basePath`, `engagementBaseUrl`, `apiLevel`, …), the dex string table, and the network security config.
2. **Auth / header-enrichment client** — built separately in `t32.f()`: `Retrofit.Builder().baseUrl(q48.t(appInfo.getBasePath(), SCHEME, "http"))` with 300-second timeouts and a custom client wrapper (`u06`). It serves interface `e30` (auth) and `tv5` (HE login). The scheme is forced to **http** — header enrichment only works when the carrier gateway can see and inject headers into a cleartext request (see §6).

All API responses use one envelope: `ApiResponse<T>` (`data/api/dto/response/common/ApiResponse.java`) = `{ data: T, errors: Map<String,Object>, settings, … }`. Money/points values use `ValueResponse { value: Double, displayString: String }`.

**Endpoint total: 287 Retrofit endpoints across 32 interfaces** (181 GET, 100 POST, 3 DELETE, 2 PUT, 1 PATCH), plus 1 hand-rolled refresh call (§5.3). Full table in the Appendix.

---

## 3. Host inventory

### 3.1 First-party (from dex strings, `AppInfo`, and `res/xml/network_security_config.xml`)

| Host | Role (evidence) |
|---|---|
| `myairtel-prod.robi.com.bd` | Production API base (`AppInfo.basePath`; `defpackage/mi.java`) |
| `myairtel-fifa-prod.robi.com.bd` | FIFA campaign API host (dex strings; campaign endpoints in `b32`/`g43`) |
| `myrobi-dev-static.robi.com.bd` | Dev static host — subscription image URLs in the prod build point here (dex strings) |
| `backend.robishop.com.bd`, `www.robishop.com.bd` | RobiShop e-commerce (shop cards in `r11`) |
| `onlinesim.robi.com.bd` | SIM switch/MNP portal (`/robi/switchtorobi`, deep link) |
| `robi.onmobile.com`, `contentstore.onmobile.com` | OnMobile ringback-tone (RBT) content; the RBT SDK is bundled (`com.onmobile.rbtsdkui`, 959 classes) |
| `robi.com.bd` | Corporate site |
| `he.myrobi.iqra-live.com` | Header-enrichment endpoint host (cleartext-whitelisted in the NSC, §6) |
| `robi.mife-aoc.com`, `robi.igpl.pro`, `api.win2gain.com`, `www.engagewinner.com` | Campaign/engagement partners (NSC + dex strings) |
| `27.131.15.12`, `103.4.145.86` | Raw IPs cleartext-whitelisted in the NSC (no DNS name in the build) |

### 3.2 Third-party SDK hosts (dex strings / SDK code)

Firebase (`firebaseio.com`, Remote Config, Crashlytics, Installations, `app-measurement.com`), CleverTap, Facebook (`graph.facebook.com`, app id `1552040841510205` from the `fb1552040841510205://` deep link), Adjust (`app.adjust.com`, `gdpr.adjust.com`, `ssrv.adjust.com`, `subscription.adjust.com`), TikTok analytics (`analytics.us.tiktok.com`), Google Sign-In / Credential Manager, Play Billing, Google Ads (`googleadservices.com`).

`libsigner.so` (927 KB, in the arm64 split) is **the Adjust SDK's** native signer — its exports are `Java_com_adjust_sdk_sig_NativeLibHelper_nSign` / `nOnResume`. It is not an app API-signing library (see §6).

---

## 4. HISTORY API — deep dive

History lives in two places: the **account service** (`defpackage/a5.java`, created first in the DI component as `t32.a()`) and the **billing service** (recharge history, `defpackage/pi0.java`, `defpackage/qi0.java`). Interface: `a5` (jadx-single output, `jadx-single/sources/defpackage/a5.java`).

### 4.1 Balance history — `GET account/api/v2/balance/history` and `GET account/api/v3/balance/history`

```java
@GET("account/api/v3/balance/history") Object k(...)  // a5.k
@GET("account/api/v2/balance/history") Object r(...)  // a5.r
// both → ApiResponse<BalanceHistoryResponse>, NO parameters of any kind
```

- **No MSISDN, no date range, no pagination.** The subscriber is identified solely by the `Authorization: Bearer` token (§5).
- Response `BalanceHistoryResponse` (`data/api/dto/response/account_details/BalanceHistoryResponse.java`) has five sections:
  - `main: BalanceHistoryMainResponse` — `title, subTitle, totalBalance, used, limit, rawBalance (Float), rawDate, validityText, progressBar, count, isLowBalance, isExpireSoon, isPPUEnabled, alert (BalanceAlert), baseRate, employeeBalance, employeeMain, outStandingBill, roaming, roamingBill`
  - `data: BalanceHistoryDataResponse` — `title, subTitle, totalBalance, rawBalanceMb (Int), alert, items: List<BalanceHistoryDataItemResponse>`
  - `voice: BalanceHistoryVoiceResponse` — same shape with `rawBalanceSec (Int)`
  - `sms: BalanceHistorySmsResponse` — same shape without a raw counter
  - `ppu: BalanceHistoryPpu` — `enabled (Bool), enabledContent, disabledContent` (pay-per-use toggle state)
- Callers: `ui/features/account_details/{i,j,k,l}.java` and the migration benefits screen (`ui/features/migration/viewmodel/a.java`). Despite the name, this endpoint returns the **current balance breakdown** (main/data/voice/SMS wallets), not a dated transaction ledger; the dated ledger is usage-history (§4.2).

### 4.2 Usage history — `GET account/api/v1/usage-history` (8 overloads, one URL)

All eight methods in `a5` hit the same path; the return type selects the tab:

| Method | Parameters | Response |
|---|---|---|
| `a5.a` | none | `UsageHistoryTabResponse` — the tab list itself |
| `a5.A` | `@QueryMap Map<String,String>` | `UsageHistorySummaryResponse` |
| `a5.i` / `a5.t` | `@QueryMap` | `UsageHistoryResponse` (voice/internet/SMS detail) |
| `a5.C` | `@QueryMap` | `UsageHistoryRechargeResponse` |
| `a5.E` | `@QueryMap` | `UsageHistorySubscriptionResponse` |
| `a5.H` | `@QueryMap` | `UsageHistoryLoanResponse` |
| `a5.l` | `@QueryMap` | `UsageHistoryPointsResponse` |

**The query parameters are server-driven — this is the single most important design fact.** The no-parameter call returns `UsageHistoryTabResponse { items: List<TabResponse> }`, and each `TabResponse` (`data/api/dto/response/usage_history/TabResponse.java`) carries:

```
tab, name, icon, activeIcon, isDefault, isApiCall,
filters: List<NonSubTabTypes.Filter>,   // Filter = { key, name, icon, activeIcon }
subTab:  List<TabResponse>,
query:   List<Query>,                    // Query = { name, value }  (dto/response/common/Query.java)
items:   Object
```

The client converts the selected tab's `query` list verbatim into the `@QueryMap` (`UsageHistoryRepositoryImpl`, `data/repository/u0.java`: `QueryKt.toMap(list)` → `a5.H(map)` etc.) and the ViewModel (`ui/features/usage_history/l.java`) caches responses keyed by `QueryKt.joinToString(list)`. **Consequence:** parameter names, any date-range format, and any pagination keys are decided by the server response at runtime; they do not exist as literals in the APK. The tab vocabulary on the client is the enum `UsageHistoryTab` (`ui/features/usage_history/model/UsageHistoryTab.java`): `summary, voice, internet, sms, recharge, points, loan, subscriptions, roaming, others`. A `dd/MM/yyyy` format string exists in the dex but could not be tied to a history call in decompiled code — treat any date format as unconfirmed (§9).

**Response DTO fields** (all under `data/api/dto/response/usage_history/`):

- `UsageHistorySummaryResponse` — `{ filters, items: { breakdown: [{ title, icon, usageAmount, balance: ValueResponse }], total: { totalCost: Double, pdf: String } } }`. The `total.pdf` field is a **server-generated PDF statement link** for the period.
- `UsageHistoryResponse` (voice/internet/SMS) — `{ voice, internet, sms, recharge: ItemResponse }`; `ItemResponse = { filters, items: List<Item>, lastUpdateTitle, lastUpdateSubTitle }`; `Item = { balanceType, cost: ValueResponse, data, date, duration, filter, msisdn, time, title, type }`.
- `UsageHistoryRechargeResponse` — items `{ amount: ValueResponse, date, msisdn, time, title }` (+ `filters`).
- `UsageHistoryPointsResponse` — items `{ date, expiresAt, points: ValueResponse, time, title }`.
- `UsageHistoryLoanResponse` — items `{ amount: ValueResponse, date, filter, loanType, time, title }` (+ `filters`).
- `UsageHistorySubscriptionResponse` — items `{ cost: ValueResponse, date, subtitle, time, title }` (+ `filters`).

**MSISDN analysis (the IDOR question):**

- No history endpoint in the account service accepts an MSISDN — not as path, query, or body. There is nothing for the client to tamper with; identity comes from the bearer token, whose decoded payload the app itself models as `JwtTokenData { user_id, msisdn, paytype }` (`data/api/commons/JwtTokenData.java`).
- An `msisdn` field appears **inside response items** (usage item, recharge item) — that is data the server returns (e.g. the recharged number), not a client-supplied selector.
- The only history-adjacent endpoint that *does* take an MSISDN from the client is in billing: `GET /billing/api/v1/recent/recharges` with `@Query("msisdn")` + `@Query("page")` (`pi0.o`, → `RecentRechargeResponse`). Whether the server checks that MSISDN against the token's owner cannot be determined statically (§9). Other deliberate MSISDN parameters exist where cross-number access is the product feature: `GET account/api/v1/linked-account/balance/{msisdn}` (linked/family accounts, `a5.y`), `GET /account/api/v1/roaming/is-active?msisdn&paytype` (`e97.b`), `GET /package/api/v1/gift/say-thanks/{msisdn}` (`i96.b`).

### 4.3 Recharge history (billing service)

| Endpoint | Params | Response | Source |
|---|---|---|---|
| `GET /billing/api/v1/recharge/history/recent` | none | `List<RecentRechargeItem>` | `pi0.f` |
| `GET /billing/api/v1/my-recent-recharges` | none | `RevampRecentRechargesResponse` | `qi0.e` |
| `GET /billing/api/v1/recent/recharges` | `msisdn`, `page` | `RecentRechargeResponse` | `pi0.o` |
| `GET /billing/api/v1/recharge/info` | `type`, optional `page` | `RechargeInfoResponse` | `pi0.p` / `pi0.s` |
| `GET /billing/api/v1/favorite-recharges` (+ POST/DELETE) | — | `FavoriteRechargesResponse` | `qi0.a/b/c` |

### 4.4 Other history-shaped endpoints

- Bills: `GET billing/api/v1/bills`, `GET billing/api/v1/bills/{bill_id}`, `GET billing/api/v1/bills/pdf?billId` → signed download URL (`BillDownloadUrlResponse`); roaming mirrors under `billing/api/v1/roaming/bills…` (`co2`, `k97`).
- `GET account/api/v1/activity-points` → loyalty activity ledger (`f55.o`).
- Complaint history: `GET /account/api/v2/complaints`, `GET /account/api/v2/complaints/{complaint_id}` (`v22`).

---

## 5. Authentication and session

### 5.1 OTP login (primary flow, interface `e30` on the auth client)

| Step | Call | Body / params | Response |
|---|---|---|---|
| Send OTP | `POST /api/v1/customer/auth/otp/login` | `PhoneSendOtpRequest { login, otpFor, additionalRecipient }` (`login` = the MSISDN) | `SendOtpResponse { referenceId, expiresAt, resendAfter }` |
| Resend | `POST /api/v1/otp/resend` | `ResendOtpRequest` | `SendOtpResponse` |
| Verify | `POST /api/v1/customer/auth/otp/verify` | `VerifyPhoneLoginRequest { otp, referenceId }` | `LoginResponse` |
| Register | `POST /api/v1/customer/auth/registration` (on main client, `sq6.c`) | `RegistrationRequest { name, … }` | `RegistrationResponse` |
| Logout | `POST /api/v1/customer/auth/logout` | — | `GenericResponse` |

`LoginResponse` (`data/api/dto/response/login/LoginResponse.java`) = `{ token: AuthCredentials, userType, simType, isFirstLogin, isChildAccount, firstLoginConfig, message }`, where **`AuthCredentials`** (`data/model/AuthCredentials.java`) = `{ accessToken, accessTokenExpiresAt, refreshToken, refreshTokenExpiresAt }`. The access token is a JWT; the app decodes its payload into `JwtTokenData { user_id, msisdn, paytype }`.

### 5.2 Header-enrichment (HE) silent login — carrier-identified, no OTP

Implemented by `HETokenRefreshHelper` (`data/api/interceptor/b.java`; the outer class name survives in its continuation classes) on the auth client:

1. `GET /api/v1/customer/auth/he/token` with header **`X-Msisdn`** (`e30.a`; the helper passes `null` — the value is expected to be injected/derived on the carrier path) → `HEGetTokenResponse { msisdn, token }`.
2. `POST /api/v1/customer/auth/he/login` with the same `X-Msisdn` header and body `HeLoginSubmit { phone, token }` (`tv5.a`; `phone` = the msisdn returned in step 1) → `LoginResponse`.

This runs over the **http-forced** auth client (§2) because header enrichment requires the operator gateway to inspect the request. The NSC cleartext whitelist (§6) includes the prod API host and `he.myrobi.iqra-live.com`.

### 5.3 Token attach + 401 recovery (`AuthInterceptor`, `data/api/interceptor/a.java`)

- The interceptor (class `a`, original name from `AuthInterceptor$intercept$1$1`) adds exactly one header: **`Authorization: Bearer <accessToken>`**, taken from the stored `LoginResponse.token` via the credentials holder `defpackage/g30.java`. It applies **only** when the request host equals the API host or the engagement host (both parsed from `AppInfo`); third-party hosts pass through untouched.
- On **401**, inside a synchronized block: (a) if the stored token has already changed since the request was sent, retry once with the fresh token; (b) else, if refresh is possible, perform the refresh call — a hand-rolled OkHttp rewrite by `defpackage/xm8.java`: strip `Authorization`, retarget the request to **`{basePath}/api/v1/customer/auth/refresh`**, POST JSON body `{"refresh_token": "…"}` (`RefreshTokenRequest { refresh_token }`), parse `ApiResponse<LoginResponse>`, persist via `g30.d(...)`, then retry the original request; (c) if refresh fails, fall back to HE re-login (`HETokenRefreshHelper.tryHeRefresh`); (d) if that fails, force logout — clear the session flag in storage and broadcast `LOGOUT_EVENT` (`a.c()`).
- A second 401 after any retry also forces logout.

### 5.4 Social login and account linking (`e30`)

`POST /api/v1/customer/auth/social/create` (send OTP for social), `POST …/social/token` (`SocialLoginRequestModel` → `SocialLoginResponse { name, provider, providerId }`), `POST …/social/verify` (→ `LoginResponse`), `POST …/social/link` (form fields `code`, `provider`), `POST …/social/unlink` (form fields `provider`, `providerId`), `GET …/social/list`. Providers: Google (Credential Manager) and Facebook.

### 5.5 Linked accounts and account switching (`a5`, auth client for switch)

- `GET account/api/v1/linked-account?page=` → `LinkedAccountResponse`; `GET account/api/v1/linked-account/balance/{msisdn}`; add-account OTP pair `POST account/api/v1/linked-account/send-otp` / `verify-otp`; `POST account/api/v1/linked-account` and `…/unlink-parent` (delete/unlink, `DeleteAccountBody`).
- Switch: `POST /api/v1/customer/auth/account/switch` with `SwitchAccountBody` → a fresh `LoginResponse` for the linked number (`a5.x`).
- MSISDN validation rail: `POST account/api/v1/validate/msisdn` (`ValidateMsisdnRequest` → `ValidateMsisdnResponse`), plus generic OTP rails `GET account/api/v1/{path}/send-otp` and `POST account/api/v1/{path}/verify-otp` reused by migration and other flows.

### 5.6 Token storage

The whole `LoginResponse` (including both tokens) is persisted by `PreferenceStorage` (`data/local_storage/h0.java`) into **Jetpack DataStore Preferences** under the key **`com.portonics.robi_airtel_super_app.local_storage.AUTH_CRED_2`** (`h0.B(...)` writes, `h0.h()` reads; `g30` wraps it). DataStore Preferences is an unencrypted protobuf file in app-private storage; no EncryptedSharedPreferences/Keystore wrapping was found in the decompiled code. Additionally, an API response cache entity `ResponseCache` (`data/api/commons/ResponseCache.java`) stores `url, statusCode, method, requestBody, responseBody, requestHeaders, responseHeaders, time` — i.e. full API traffic (headers included) is persisted locally by design, matching the extra fields on `ApiResponse`.

---

## 6. Signing, encryption, pinning, secrets

- **Request signing: none.** No HMAC/signature header is computed anywhere in the decompiled network layer; the only header the app adds is `Authorization: Bearer`. The one native "signer" library is Adjust's (§3.2). Legacy config `assets/AppFeatures_Config.xml` (Omobio-era, PayTM/DigitalStar flags) contains `IsCertificatePinningRequired=true`, `SecureAuthenticationFlow=true`, `isAuthenticationApiHeaderRequired=false`, `IsServerKeySyncRequired=false` — treated as a lead only; nothing in the decompiled code enforces the pinning flag.
- **Certificate pinning: none found.** No `CertificatePinner` anywhere in the decompiled output, and `res/xml/network_security_config.xml` contains no `<pin-set>`.
- **Cleartext:** manifest `usesCleartextTraffic=false`, but the NSC sets `cleartextTrafficPermitted="true"` for: `myairtel-prod.robi.com.bd`, `27.131.15.12`, `103.4.145.86`, `contentstore.onmobile.com`, `onmobile.com`, `robi.com.bd`, `robi.mife-aoc.com`, `robi.igpl.pro`, `api.win2gain.com`, `he.myrobi.iqra-live.com` (all `includeSubdomains=true`). Combined with the http-forced auth client (§2), the OTP/HE auth path and any prod-host call on that client can travel in cleartext — a deliberate HE trade-off, but it also exposes the HE token exchange to the carrier path by design.
- **Hardcoded secrets:** no `client_secret`/`api_secret`-style strings exist in the dex. Public-by-design identifiers in `res/values/strings.xml`: Firebase `google_api_key` = `AIzaSy…` (masked; full value in the APK's resources), `google_app_id` = `1:1098968462065:android:20945720519be63d…`, `gcm_defaultSenderId` = `1098968462065`, `firebase_database_url` on `robi.com.bd`. Facebook app id `1552040841510205`. These are client identifiers, not server secrets; no private keys or service credentials were found.
- **Logging:** an OkHttp logging interceptor (`defpackage/fg9.java`) redacts `Authorization`, `Cookie`, `Proxy-Authorization`, `Set-Cookie` header values.

---

## 7. Endpoint inventory by feature

Counts by API service prefix (287 Retrofit endpoints; full table in the Appendix):

| Service | Count | Covers |
|---|---|---|
| `account` | 76 | profile, balance + balance/history, usage-history, linked accounts, DND, referrals, complaints/feedback, SIM details, VoLTE, migration, roaming account ops |
| `package` | 66 | pack catalogue/purchase (`POST /package/api/v2/purchase/package` with `ProvisioningRequest`), EasyPlan, gifts, VAS subscriptions, roaming packs, loyalty packs, SuperQR packs |
| `billing` | 36 | recharge + payment methods + invoice status, recharge history, e-bills, loans (`GET /billing/api/v2/loan`, `POST /billing/api/v1/loan/apply`), roaming bills |
| `card` | 33 | dashboard/discover/shop card feeds (server-driven UI), search, news, app guide |
| `api/v1/customer/auth` (+ registration, switch) | 17 | OTP login/verify/resend, HE token/login, social login set, logout, account delete, registration, account switch (+1 non-Retrofit refresh call, §5.3) |
| `loyalty` (`loyalty/loyalty`) | 15 | Elite tiers, discounts, partners, daily-login points, earn-coins |
| `retailer` | 12 | SuperQR scan/requests/recharge/easyplan for retailers |
| `general` | 11 | settings, FAQ, SSO links, network-info reporting, namaz timing, sheba locator, T&C pages |
| `subscription` | 7 | auto-recharge (autopay) CRUD |
| `campaign` | 6 | FIFA team campaign, games (deals/generate/play-status), campaign claim |
| `notification` | 5 | notification list/read/delete, categories, FCM token submit |
| `bfa` | 1 | customer-specific-offer mirror |
| streaming (`@Url`, dynamic) | 2 | `POST` to a runtime URL with a `Map` body → `StreamingSubscriptionData` (`n38`) |

Notable request body — pack purchase `ProvisioningRequest` (`data/api/dto/request/ProvisioningRequest.java`, custom serializer `ProvisioningRequestSerializer`): `{ offeringId, packageId, price, provider, purchaseOption, autoRenew, data, addons[], gift, loanAmount, earnPoints, point2Tk, activateRoaming, previousPackOfferingId, previousPackPurchaseSeq, … }`. No signature field.

App permissions of note (manifest, via triage): `INTERNET`, `READ_CONTACTS`, `WRITE_CONTACTS`, `READ_PHONE_STATE`, fine/coarse location, `CAMERA`, biometrics, `POST_NOTIFICATIONS`, advertising ID + AdServices set, `SCHEDULE_EXACT_ALARM`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`. Exported components: `SplashActivity`, `HomeActivity`, `AzanReceiver`, `AlarmPermissionReceiver`, plus CleverTap/Firebase messaging receivers.

---

## 8. Security observations (static, factual)

1. **History/balance endpoints are token-scoped with no client-supplied identifier** (§4) — the classic "change the number, read someone else's history" pattern is not present in the account API. The single exception to verify server-side is `GET /billing/api/v1/recent/recharges?msisdn=` (§4.2).
2. **HE login trusts carrier header injection over cleartext HTTP** (§5.2, §6). Anyone able to inject the expected header on that path (or on a network where the gateway doesn't strip it) could impersonate a number; the design depends entirely on the carrier gateway. Not testable statically, and not tested.
3. **No certificate pinning + cleartext permitted to the production host** (§6) widens the MITM surface on hostile Wi-Fi for the auth client.
4. **Session tokens persist unencrypted** in DataStore Preferences, and full request/response bodies + headers are cached in `ResponseCache` (§5.6) — readable on a rooted/compromised device.
5. A **dev static host** (`myrobi-dev-static.robi.com.bd`) is referenced by production subscription imagery — hygiene issue, not a vulnerability by itself.

---

## 9. Not confirmable statically — needs live capture

1. The exact `@QueryMap` key/value sets per usage-history tab (server-driven via `TabResponse.query`, §4.2) — including any date-range parameter names/format and pagination keys. No date format could be bound to a history call in code.
2. Whether the server enforces token↔MSISDN ownership on `GET /billing/api/v1/recent/recharges?msisdn=` and on `linked-account/balance/{msisdn}` beyond the linked-account relationship.
3. Whether the `X-Msisdn` header on the HE token call is filled by the app at runtime on some path, injected by the carrier gateway, or both; and how HE behaves off the Robi network (Wi-Fi).
4. The main Retrofit client's full interceptor chain and timeout configuration (its provider is in the undecompiled slice of the DI graph); only the `AuthInterceptor` behavior is confirmed.
5. The value of `AppInfo.engagementBaseUrl` and the staging/dev/preprod base URLs (only prod ships in this build's strings; environment is selected from the base URL suffix, `defpackage/mi.java`).
6. Whether `ResponseCache` rows are encrypted at rest by a Room layer not visible in the decompiled slice.
7. Runtime HTTP-vs-HTTPS per endpoint: Retrofit paths are scheme-relative; the auth client forces http (§2), the main client's effective scheme follows `AppInfo.basePath` (https literal in this build).
8. Adjust/CleverTap/TikTok API tokens (SDK-managed, not extracted; not app API credentials).

## 10. Coverage and limitations

- The full jadx run was killed at 63% (10,253 / 16,120 classes) after a pathological slowdown under the VM's ~8 GB RAM shared with the parallel MyGP job; output preserved at `jadx/` (14,298 files, including all DTOs, repositories, and 31 of 32 Retrofit interfaces). The missing interface (`a5`, the history/account interface), the auth interceptor, the HE helper, token storage, the credentials model, and the refresh caller were recovered with targeted `--single-class` decompiles into `jadx-single/`. Every endpoint and claim in this report cites a decompiled class; classes in the remaining undecompiled slice (mostly UI/compose and SDK internals) could add minor endpoints, most plausibly additional card-feed variants.
- jadx inverts some null checks in coroutine-heavy code (noted where relevant, e.g. `HETokenRefreshHelper`); control flow was cross-checked against continuation class names.
- Analysis artifacts: `notes/triage.txt`, `notes/app_inspect.txt`, `notes/endpoints_partial.txt`, `notes/interfaces_raw.txt`, `notes/endpoints_all.txt`, `notes/endpoint_table.md`.

---

## Appendix — full endpoint table (287)

Paths are relative to the service base URL (§2). Signatures are jadx-rendered; `nu1<…>` is the coroutine continuation carrying `ApiResponse<…>`.

### Interface `b32` (defpackage/b32.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `package/api/v1/campaign/claim` | a(@Body ClaimCampaignOfferRequest claimCampaignOfferRequest, nu1<? super ApiResponse<CampaignOfferClaimResponse>> nu1Var) |
| GET | `package/api/v2/bottom-sheet-popup` | b(@Query("is_first") Integer num, @Query("activity") String str, @Query("lat") Double d, @Query("long") Double d2, nu1<? super ApiResponse<HomePopUpResponse>> nu1Var) |

### Interface `bu5` (defpackage/bu5.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `account/api/v1/new-sim-offer/claim` | a(nu1<? super ApiResponse<NewSimOfferAirtelClaimResponse>> nu1Var) |
| GET | `account/api/v1/new-sim-offer-airtel` | b(nu1<? super ApiResponse<NewSimOfferRewardsResponse>> nu1Var) |

### Interface `cj3` (defpackage/cj3.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/campaign/api/v1/games/game-deals` | a(nu1<? super ApiResponse<GameDealsResponse>> nu1Var) |
| POST | `/campaign/api/v1/games/generate-game` | b(@Body GenerateGameRequest generateGameRequest, nu1<? super ApiResponse<GenerateGameResponse>> nu1Var) |
| GET | `/campaign/api/v1/games/popular-games` | c(nu1<? super ApiResponse<PopularGamesResponse>> nu1Var) |
| POST | `/campaign/api/v1/games/play-status` | d(@Body PlayStatusRequest playStatusRequest, nu1<? super ApiResponse<GameStatusResponse>> nu1Var) |

### Interface `co2` (defpackage/co2.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `billing/api/v1/bills/pdf` | a(@Query("billId") String str, nu1<? super ApiResponse<BillDownloadUrlResponse>> nu1Var) |
| GET | `billing/api/v1/e-bill/status` | b(nu1<? super ApiResponse<EmailSubscriptionStatusForBillResponse>> nu1Var) |
| POST | `billing/api/v1/e-bill/activate` | c(@Body OtpAskedBodyForActivatingEmail otpAskedBodyForActivatingEmail, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `billing/api/v1/e-bill/confirm-activation` | d(@Body VerifyOtpBodyForActivatingEmail verifyOtpBodyForActivatingEmail, nu1<? super ApiResponse<VerifyOtpResponseForActivatingEmail>> nu1Var) |
| GET | `billing/api/v1/bills/{bill_id}` | e(@Path("bill_id") String str, nu1<? super ApiResponse<Bill>> nu1Var) |
| GET | `billing/api/v1/bills` | f(nu1<? super ApiResponse<EBillListResponse>> nu1Var) |
| GET | `account/api/v1/billing-address/get-address` | g(nu1<? super ApiResponse<BillingAddressStatus>> nu1Var) |
| GET | `card/api/v1/cards/ebill-landing/ebill-landing-cards` | h(nu1<? super ApiResponse<EBillLandingResponse>> nu1Var) |
| POST | `account/api/v1/billing-address/verify-otp` | i(@Body BillingAddressUpdatePayload billingAddressUpdatePayload, nu1<? super ApiResponse<BillingAddressUpdateResponse>> nu1Var) |
| POST | `account/api/v1/billing-address/send-otp` | j(@Body BillingAddressUpdateBody billingAddressUpdateBody, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| GET | `account/api/v1/billing-address/get-address-mapping` | k(nu1<? super ApiResponse<AddressMapperResponse>> nu1Var) |

### Interface `cw5` (defpackage/cw5.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `notification/api/v1/notifications/categories` | a(nu1<? super ApiResponse<TopicResponse>> nu1Var) |
| POST | `notification/api/v1/notifications/delete` | b(@Body NotificationRemoveBody notificationRemoveBody, nu1<? super ApiResponse<NotificationReadOrDeleteResponse>> nu1Var) |
| GET | `notification/api/v1/notifications` | c(nu1<? super ApiResponse<NotificationResponse>> nu1Var) |
| POST | `notification/api/v1/tokens` | d(@Body FcmTokenSubmitRequest fcmTokenSubmitRequest, nu1<? super ApiResponse<eg4>> nu1Var) |
| POST | `notification/api/v1/notifications/read` | e(@Body NotificationReadBody notificationReadBody, nu1<? super ApiResponse<NotificationReadOrDeleteResponse>> nu1Var) |

### Interface `dk3` (defpackage/dk3.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `/general/api/v1/network-info` | a(@Body NetworkInfoData networkInfoData, nu1<? super ApiResponse<RecordNetworkInfoResponse>> nu1Var) |
| GET | `/general/api/v1/faq/app-referral` | b(nu1<? super ApiResponse<ReferralFaqResponse>> nu1Var) |
| GET | `/general/api/v1/settings` | c(nu1<? super ApiResponse<CommonSettings>> nu1Var) |
| GET | `/general/api/v1/namaz-timing` | d(@QueryMap Map<String, String> map, nu1<? super ApiResponse<NamazTimingResponse>> nu1Var) |

### Interface `e30` (defpackage/e30.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/api/v1/customer/auth/he/token` | a(@Header("X-Msisdn") String str, nu1<? super ApiResponse<HEGetTokenResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/he/login` | a(@Header("X-Msisdn") String str, @Body HeLoginSubmit heLoginSubmit, nu1<? super ApiResponse<LoginResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/account/delete/request` | b(@Body DeleteAccountRequest deleteAccountRequest, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/account/delete/confirm` | c(@Field("referenceId") String str, @Field("otp") String str2, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/api/v1/customer/auth/social/unlink` | d(@Field(encoded = true, value = "provider") String str, @Field(encoded = true, value = "providerId") String str2, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/api/v1/customer/auth/social/create` | e(@Body SendOtpForSocialLoginRequestModel sendOtpForSocialLoginRequestModel, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `/api/v1/otp/resend` | f(@Body ResendOtpRequest resendOtpRequest, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/social/token` | g(@Body SocialLoginRequestModel socialLoginRequestModel, nu1<? super ApiResponse<SocialLoginResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/otp/login` | h(@Body PhoneSendOtpRequest phoneSendOtpRequest, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/logout` | i(nu1<? super ApiResponse<GenericResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/otp/verify` | j(@Body VerifyPhoneLoginRequest verifyPhoneLoginRequest, nu1<? super ApiResponse<LoginResponse>> nu1Var) |
| GET | `/api/v1/customer/auth/social/list` | k(nu1<? super ApiResponse<SocialLoginList>> nu1Var) |
| POST | `/api/v1/customer/auth/social/link` | l(@Field(encoded = true, value = "code") String str, @Field(encoded = true, value = "provider") String str2, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/api/v1/customer/auth/social/verify` | m(@Body SocialOtpVerifyRequest socialOtpVerifyRequest, nu1<? super ApiResponse<LoginResponse>> nu1Var) |

### Interface `e97` (defpackage/e97.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/account/api/v2/roaming/balance` | a(nu1<? super ApiResponse<BalanceResponse>> nu1Var) |
| GET | `/account/api/v1/roaming/is-active` | b(@Query("msisdn") String str, @Query("paytype") String str2, nu1<? super ApiResponse<RoamingStatusResponse>> nu1Var) |
| GET | `/account/api/v1/roaming/quota/eligibility` | c(@Query("msisdn") String str, @Query("amount") Float f, nu1<? super ApiResponse<RoamingQuotaEligibilityResponse>> nu1Var) |
| POST | `/billing/api/v1/roaming/payment-proceed` | d(@Body PaymentInitiatorBody paymentInitiatorBody, nu1<? super ApiResponse<PaymentInitiatorResponse>> nu1Var) |
| POST | `/package/api/v1/roaming/transfer-pack/provision` | e(@Body BalanceTransferRequest balanceTransferRequest, nu1<? super ApiResponse<TransferSuccessResponse>> nu1Var) |
| GET | `/card/api/v1/cards/roaming/roaming-cards` | f(nu1<? super ApiResponse<RoamingSliderResponse>> nu1Var) |
| GET | `/package/api/v1/roaming/pack-details/{packId}` | g(@Path("packId") String str, nu1<? super ApiResponse<Offer>> nu1Var) |
| GET | `/package/api/v2/roaming/pack-list` | h(@Query("countries") List<String> list, nu1<? super ApiResponse<RoamingPackListResponse>> nu1Var) |
| GET | `/account/api/v1/roaming/is-active` | i(nu1<? super ApiResponse<RoamingStatusResponse>> nu1Var) |
| GET | `/package/api/v1/roaming/country-list` | j(nu1<? super ApiResponse<RoamingCountryResponse>> nu1Var) |
| POST | `/package/api/v1/roaming/latch` | k(@Body LatchPartnerRequest latchPartnerRequest, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/account/api/v1/roaming/email/verify-otp` | l(@Body VerifyOtpBodyForActivatingEmail verifyOtpBodyForActivatingEmail, nu1<? super ApiResponse<VerifyOtpResponseForActivatingEmail>> nu1Var) |
| GET | `/package/api/v2/roaming/pack-list` | m(nu1<? super ApiResponse<RoamingPackListResponse>> nu1Var) |
| GET | `/card/api/v1/cards/roaming/purchase-success` | n(nu1<? super ApiResponse<RoamingSliderResponse>> nu1Var) |
| GET | `/card/api/v1/cards/roaming/more-options` | o(nu1<? super ApiResponse<RoamingMoreOptionResponse>> nu1Var) |
| POST | `/account/api/v1/roaming/passport` | p(@Body PassportSubmissionRequestBodyBParty passportSubmissionRequestBodyBParty, nu1<? super ApiResponse<PassportSubmissionResponse>> nu1Var) |
| GET | `/package/api/v2/roaming/purchased-packs` | q(@Query("countries") List<String> list, nu1<? super ApiResponse<RoamingPackListResponse>> nu1Var) |
| POST | `/account/api/v1/roaming/passport` | r(@Body PassportSubmissionRequestBody passportSubmissionRequestBody, nu1<? super ApiResponse<PassportSubmissionResponse>> nu1Var) |
| GET | `/package/api/v1/roaming/country/{shortCode}` | s(@Path("shortCode") String str, nu1<? super ApiResponse<RoamingCountryDetailsResponse>> nu1Var) |
| GET | `/account/api/v1/roaming/quota` | t(nu1<? super ApiResponse<RoamingQuotaResponse>> nu1Var) |
| POST | `/account/api/v2/roaming/email/send-otp` | u(@Body OtpAskedBodyForActivatingEmail otpAskedBodyForActivatingEmail, nu1<? super ApiResponse<RoamingEmailActivationResponse>> nu1Var) |
| GET | `/card/api/v1/cards/roaming/roaming-tips` | v(nu1<? super ApiResponse<RoamingVideoTipsResponse>> nu1Var) |
| GET | `/package/api/v2/roaming/recommended-pack/pack/{packId}` | w(@Path("packId") Integer num, @Query("balance") Float f, @Query("countries") String str, nu1<? super ApiResponse<OtherPackageListResponse>> nu1Var) |
| GET | `/billing/api/v1/roaming/payment/invoice-details` | x(@Query("invoiceId") String str, nu1<? super ApiResponse<PaymentStatusResponse>> nu1Var) |
| GET | `/package/api/v1/roaming/transfer-packs` | y(nu1<? super ApiResponse<BalanceTransferResponse>> nu1Var) |
| GET | `/account/api/v1/roaming/is-latched` | z(nu1<? super ApiResponse<RoamingStatusResponse>> nu1Var) |

### Interface `f55` (defpackage/f55.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/card/api/v1/cards/loyalty-card/video-tips` | a(nu1<? super ApiResponse<CustomerSupportItemsResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/loyalty-and-coin` | b(nu1<? super ApiResponse<LoyaltyCardResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/categories` | c(nu1<? super ApiResponse<LoyaltyCategoryResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v2/categories` | d(nu1<? super ApiResponse<EliteCategoryResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/status` | e(nu1<? super ApiResponse<LoyaltyStatusResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v2/elite-discounts` | f(@Query("lat") Double d, @Query("long") Double d2, @Query("orderBy") String str, @Query("location") String str2, @Query("keyword") String str3, @Query("status") String str4, @Query("page") String str5, nu1<? super ApiResponse<LoyaltyDiscountResponse>> nu1Var) |
| GET | `/card/api/v1/cards/loyalty-card/whats-new` | g(nu1<? super ApiResponse<CustomerSupportItemsResponse>> nu1Var) |
| GET | `/card/api/v1/cards/loyalty-card/elite-faq` | h(nu1<? super ApiResponse<CustomerSupportItemsResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v2/elite-discounts/{id}` | i(@Path("id") int i, @Query("lat") Double d, @Query("long") Double d2, nu1<? super ApiResponse<LoyaltyDiscountItemResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/location-based-partners` | j(@Query("lat") Double d, @Query("long") Double d2, @Query("page") String str, nu1<? super ApiResponse<LocationBasedLoyaltyDiscountResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/discount-partners/{operator}/{category}/{lang}` | k(@Path("operator") String str, @Path("category") String str2, @Path("lang") String str3, nu1<? super ApiResponse<LoyaltyDiscountPartnerResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/dashboard-partners` | l(@Query("lat") Double d, @Query("long") Double d2, nu1<? super ApiResponse<DashBoardPartnerResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/daily-login-points` | m(nu1<? super ApiResponse<DailyLoginPointsResponse>> nu1Var) |
| POST | `package/api/v1/loyalty/point-conversion` | n(@Body LoyaltyPointConversionCheckerRequest loyaltyPointConversionCheckerRequest, nu1<? super ApiResponse<LoyaltyPointConversionEligibilityResponse>> nu1Var) |
| GET | `account/api/v1/activity-points` | o(nu1<? super ApiResponse<Items<ActivityPointItem>>> nu1Var) |
| POST | `/loyalty/loyalty/api/v1/earn-coins` | p(@Field("type") String str, nu1<? super ApiResponse<ClaimCheckInPointResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/location-based-partners` | q(@Query("lat") Double d, @Query("long") Double d2, nu1<? super ApiResponse<LocationBasedLoyaltyDiscountResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/current-tier-notification` | r(nu1<? super ApiResponse<EliteUpgradeSuccessResponse>> nu1Var) |
| GET | `/loyalty/loyalty/api/v1/elite-preferences` | s(nu1<? super ApiResponse<ElitePreferenceResponse>> nu1Var) |
| POST | `/loyalty/loyalty/api/v1/elite-discounts-by-code` | t(@Body EliteDiscountByCodeRequest eliteDiscountByCodeRequest, nu1<? super ApiResponse<LoyaltyDiscountItemResponse>> nu1Var) |

### Interface `g09` (defpackage/g09.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/package/api/v1/vas/subscriptions` | a(@Query("search") String str, nu1<? super ApiResponse<VasManageResponse>> nu1Var) |
| POST | `/package/api/v1/vas/check/service/status` | b(@Body VasServiceStatusBody vasServiceStatusBody, nu1<? super ApiResponse<VasServiceStatusResponse>> nu1Var) |
| POST | `/package/api/v1/vas/service/unblock` | c(@Body VasServiceStatusBody vasServiceStatusBody, nu1<? super ApiResponse<UnBlockVasServiceResponse>> nu1Var) |
| POST | `/package/api/v1/vas/unsubscribe-all` | d(nu1<? super ApiResponse<VasUnsubscribeSuccessResponse>> nu1Var) |
| GET | `/package/api/v1/vas/unsubscribe-reasons` | e(nu1<? super ApiResponse<VasUnsubscribeReasonResponse>> nu1Var) |
| POST | `/package/api/v2/vas/unsubscribe` | f(@Body VasUnSubscribeRequest vasUnSubscribeRequest, nu1<? super ApiResponse<VasUnsubscribeSuccessResponse>> nu1Var) |
| POST | `/package/api/v1/vas/send/otp` | g(nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `/package/api/v2/vas/subscribe` | h(@Body VasSubscribeRequest vasSubscribeRequest, nu1<? super ApiResponse<VasSubscribeInitiateResponse>> nu1Var) |
| GET | `/package/api/v1/vas/landing` | i(@Query("search") String str, nu1<? super ApiResponse<VasActivateResponse>> nu1Var) |
| GET | `/package/api/v2/vas/subscribe/status` | j(@Query("invoiceId") String str, nu1<? super ApiResponse<VasSubscribeInitiateResponse>> nu1Var) |
| GET | `/package/api/v1/vas/details/{id}` | k(@Path("id") String str, nu1<? super ApiResponse<VasDetails>> nu1Var) |

### Interface `g43` (defpackage/g43.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `campaign/api/v1/campaign/teams` | a(nu1<? super ApiResponse<FifaTeamsResponse>> nu1Var) |
| POST | `campaign/api/v1/campaign/teams/select` | b(@Body SelectTeamRequest selectTeamRequest, nu1<? super ApiResponse<FifaSelectTeamResponse>> nu1Var) |

### Interface `i78` (defpackage/i78.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `/retailer/api/v1/super-qr/requests/recharge` | a(@Body RechargeInitiateRequest rechargeInitiateRequest, nu1<? super ApiResponse<SuperQrRechargeRequestResponse>> nu1Var) |
| POST | `/retailer/api/v1/super-qr/requests/package` | b(@Body SuperQrPackageRequest superQrPackageRequest, nu1<? super ApiResponse<SuperQrRechargeRequestResponse>> nu1Var) |
| POST | `/retailer/api/v1/super-qr/recharge/offers` | c(@Body SuperQrRechargeOfferRequest superQrRechargeOfferRequest, nu1<? super ApiResponse<RechargeOfferResponseV2>> nu1Var) |
| GET | `/retailer/api/v1/super-qr/recharge/config` | d(nu1<? super ApiResponse<RechargeInfoResponse>> nu1Var) |
| POST | `/retailer/api/v1/super-qr/requests/easyplan` | e(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<SuperQrEasyPlanRequestResponse>> nu1Var) |

### Interface `i96` (defpackage/i96.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/package/api/v1/loyalty/extra-discount` | A(nu1<? super ApiResponse<LoyaltyOfferResponse>> nu1Var) |
| POST | `/package/api/v1/purchase/package-with-recharge` | B(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<RechargeInitiateResponse>> nu1Var) |
| GET | `/package/api/v2/contextual-cards` | C(@Query("is_first") Integer num, @Query("lat") Double d, @Query("long") Double d2, @Query("country") String str, nu1<? super ApiResponse<CsoResponse>> nu1Var) |
| GET | `/package/api/v1/{path}/packages` | D(@Path("path") String str, nu1<? super ApiResponse<MigrationPackageResponse>> nu1Var) |
| GET | `/package/api/v1/roaming/packages/with-tab` | E(@Query("countries") String str, nu1<? super ApiResponse<PackageListResponse>> nu1Var) |
| POST | `/package/api/v1/gift/point/send` | F(@Body PointGiftRequest pointGiftRequest, nu1<? super ApiResponse<PackagePurchaseSuccessResponse>> nu1Var) |
| GET | `/package/api/v1/recharge-packages` | a(@Query("last_purchase_id") String str, @Query("pack_type") String str2, nu1<? super ApiResponse<PackageListResponse>> nu1Var) |
| GET | `/package/api/v1/gift/say-thanks/{msisdn}` | b(@Path("msisdn") String str, nu1<? super ApiResponse<Object>> nu1Var) |
| GET | `/package/api/v2/packages/callable` | c(@QueryMap Map<String, String> map, nu1<? super ApiResponse<TabItem<List<Offer>>>> nu1Var) |
| GET | `/package/api/v2/packages` | d(@Query("last_purchase_id") String str, @Query("pack_type") String str2, @Query("oneTimePack") String str3, nu1<? super ApiResponse<PackageListResponse>> nu1Var) |
| GET | `/package/api/v1/subscriptions` | e(nu1<? super ApiResponse<SubscriptionsResponse>> nu1Var) |
| GET | `/package/api/v1/gift/offer/eligibility` | f(nu1<? super ApiResponse<GiftOfferEligibilityResponse>> nu1Var) |
| GET | `/package/api/v2/gift/package/cards` | g(nu1<? super ApiResponse<PackageGiftCardResponse>> nu1Var) |
| GET | `/package/api/v1/packages/recommendation/{packId}` | h(@Path("packId") int i, @Query("balance") Float f, nu1<? super ApiResponse<OtherPackageListResponse>> nu1Var) |
| GET | `/package/api/v1/easy-score` | i(nu1<? super ApiResponse<EasyScoreResponse>> nu1Var) |
| POST | `/package/api/v1/gift/package/send-otp` | j(@Body PackGiftSendOtpRequest packGiftSendOtpRequest, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| GET | `/package/api/v1/packages/{packId}` | k(@Path("packId") String str, nu1<? super ApiResponse<PackageDetailsResponse>> nu1Var) |
| GET | `/package/api/v1/easyplan/packages` | l(nu1<? super ApiResponse<Items<Offer>>> nu1Var) |
| GET | `/package/api/v1/{path}/packages/{id}` | m(@Path("path") String str, @Path("id") int i, nu1<? super ApiResponse<MigrationPackageDetailResponse>> nu1Var) |
| GET | `/package/api/v2/purchase/package/status` | n(@Query("invoiceId") String str, nu1<? super ApiResponse<PackagePurchaseSuccessResponse>> nu1Var) |
| GET | `/package/api/v1/customer-specific-offer` | o(@Query("last_purchase_id") String str, @Query("pack_type") String str2, @Query("oneTimePack") String str3, @Query("type") String str4, nu1<? super ApiResponse<CSOPackagesResponse>> nu1Var) |
| GET | `/package/api/v1/advanced-packages/{PACK_ID}` | p(@Path("PACK_ID") Integer num, nu1<? super ApiResponse<AdvancePackListResponse>> nu1Var) |
| GET | `/package/api/v1/gift/point/eligibility` | q(nu1<? super ApiResponse<GiftPointEligibilityResponse>> nu1Var) |
| POST | `/package/api/v2/purchase/package` | r(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<PackagePurchaseSuccessResponse>> nu1Var) |
| GET | `/bfa/api/v1/customer-specific-offer` | s(@Query("last_purchase_id") String str, @Query("pack_type") String str2, @Query("oneTimePack") String str3, nu1<? super ApiResponse<CSOPackagesResponse>> nu1Var) |
| GET | `/package/api/v1/whats-next` | t(nu1<? super ApiResponse<WhatNextResponse>> nu1Var) |
| POST | `/package/api/v1/easy-score/claim-reward` | u(@Body EasyScoreRedeemRequest easyScoreRedeemRequest, nu1<? super ApiResponse<EasyScoreRedeemResponse>> nu1Var) |
| POST | `/package/api/v1/gift/package/send` | v(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<PackagePurchaseSuccessResponse>> nu1Var) |
| GET | `/package/api/v1/elite-offers` | w(nu1<? super ApiResponse<LoyaltyOfferResponse>> nu1Var) |
| POST | `/package/api/v2/purchase/package` | x(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<PurchaseResponse>> nu1Var) |
| POST | `/package/api/v1/gift/package/send` | y(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<PurchaseResponse>> nu1Var) |
| POST | `/package/api/v2/purchase/package` | z(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<PurchaseResponse>> nu1Var) |

### Interface `iu7` (defpackage/iu7.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `account/api/v1/sim-details` | a(@Body BiometricSimDetailBody biometricSimDetailBody, nu1<? super ApiResponse<SimDetailResponse>> nu1Var) |
| POST | `account/api/v1/sim-details` | b(@Body BiometricSimDetailBody biometricSimDetailBody, nu1<? super ApiResponse<OtherOperatorSimDetailResponse>> nu1Var) |
| POST | `account/api/v1/biometric-sim` | c(@Body BiometricSimBody biometricSimBody, nu1<? super ApiResponse<BiometricSimListResponse>> nu1Var) |
| GET | `card/api/v1/cards/content/sim-mnp-offer` | d(nu1<? super ApiResponse<SimAdvantageResponse>> nu1Var) |

### Interface `j40` (defpackage/j40.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/subscription/api/v1/auto-recharge/subscribe` | a(nu1<? super ApiResponse<AutoPaySettlementResponse>> nu1Var) |
| GET | `/subscription/api/v1/auto-recharge/save-and-subscribe/status/{invoiceId}` | b(@Path("invoiceId") String str, nu1<? super ApiResponse<AutoPaySaveResponse>> nu1Var) |
| GET | `/subscription/api/v1/auto-recharge/list` | c(nu1<? super ApiResponse<AutoPayListResponse>> nu1Var) |
| DELETE | `/subscription/api/v1/auto-recharge/delete/{id}` | d(@Path("id") int i, nu1<? super ApiResponse<AutoPayDeleteResponse>> nu1Var) |
| GET | `/subscription/api/v1/auto-recharge/alert` | e(nu1<? super ApiResponse<AutoPayAlertResponse>> nu1Var) |
| POST | `/subscription/api/v1/auto-recharge/save-and-subscribe` | f(@Body AutoPaySaveAndSubscribeRequest autoPaySaveAndSubscribeRequest, nu1<? super ApiResponse<PurchaseResponse>> nu1Var) |
| PUT | `/subscription/api/v1/auto-recharge/update/{id}` | g(@Path("id") Integer num, @Body AutoPaySaveAndSubscribeRequest autoPaySaveAndSubscribeRequest, nu1<? super ApiResponse<PurchaseResponse>> nu1Var) |

### Interface `k97` (defpackage/k97.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `billing/api/v1/roaming/bills/pdf` | a(@Query("billId") String str, nu1<? super ApiResponse<BillDownloadUrlResponse>> nu1Var) |
| GET | `billing/api/v1/roaming/e-bill/status` | b(nu1<? super ApiResponse<EmailSubscriptionStatusForBillResponse>> nu1Var) |
| POST | `billing/api/v1/roaming/e-bill/activate` | c(@Body OtpAskedBodyForActivatingEmail otpAskedBodyForActivatingEmail, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |
| POST | `billing/api/v1/roaming/e-bill/confirm-activation` | d(@Body VerifyOtpBodyForActivatingEmail verifyOtpBodyForActivatingEmail, nu1<? super ApiResponse<VerifyOtpResponseForActivatingEmail>> nu1Var) |
| GET | `billing/api/v1/roaming/bills/{bill_id}` | e(@Path("bill_id") String str, nu1<? super ApiResponse<Bill>> nu1Var) |
| GET | `billing/api/v1/roaming/bills` | f(nu1<? super ApiResponse<EBillListResponse>> nu1Var) |

### Interface `kd7` (defpackage/kd7.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/general/api/v1/sso` | a(@QueryMap Map<String, String> map, @Query("consent") Integer num, nu1<? super ApiResponse<SsoResponse>> nu1Var) |

### Interface `l31` (defpackage/l31.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `package/api/v1/carry-forward-packages` | a(@Query("offering_id") String str, nu1<? super ApiResponse<CarryForwardPacksResponse>> nu1Var) |

### Interface `lo2` (defpackage/lo2.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/general/api/v1/pages/easyplan-terms-conditions` | a(nu1<? super ApiResponse<EasyPlanTNCResponse>> nu1Var) |
| GET | `/package/api/v1/easyplan/default` | b(nu1<? super ApiResponse<EasyPlanConfig>> nu1Var) |
| GET | `/package/api/v2/purchase/easyplan/status` | c(@Query("invoiceId") String str, nu1<? super ApiResponse<EasyPlanPurchaseSuccessResponse>> nu1Var) |
| POST | `/package/api/v2/purchase/easyplan` | d(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<EasyPlanPurchaseResponse>> nu1Var) |
| GET | `/package/api/v1/easyplan` | e(nu1<? super ApiResponse<Map<String, EasyPlanCombination>>> nu1Var) |
| GET | `/package/api/v2/easyplan/default` | f(nu1<? super ApiResponse<EasyPlanConfig>> nu1Var) |
| POST | `/package/api/v2/purchase/easyplan` | g(@Body ProvisioningRequest provisioningRequest, nu1<? super ApiResponse<EasyPlanPurchaseResponse>> nu1Var) |
| POST | `/package/api/v1/easyplan/send-otp` | h(nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |

### Interface `ms7` (defpackage/ms7.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `/general/api/v1/sheba-locator` | a(@Body ShebaLocatorSearchRequest shebaLocatorSearchRequest, nu1<? super ApiResponse<ShebaLocatorResponse>> nu1Var) |

### Interface `n38` (defpackage/n38.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `None` | a(@Url String str, @Body Map<String, Object> map, nu1<? super ApiResponse<StreamingSubscriptionData>> nu1Var) |
| POST | `None` | b(@Url String str, @Body Map<String, Object> map, nu1<? super ApiResponse<StreamingSubscriptionData>> nu1Var) |

### Interface `o07` (defpackage/o07.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `package/api/v2/upselling-recharge-offers` | a(@Query("last_purchase_id") String str, @Query("pack_type") String str2, nu1<? super ApiResponse<RechargeSpecificOfferResponse>> nu1Var) |
| GET | `package/api/v2/upselling-recharge-offers` | b(@Query("last_purchase_id") String str, @Query("pack_type") String str2, nu1<? super ApiResponse<RechargeUpsellOfferResponse>> nu1Var) |

### Interface `o79` (defpackage/o79.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/account/api/v1/volte/eligibility` | a(nu1<? super ApiResponse<VoLTEEligibilityResponse>> nu1Var) |
| POST | `/account/api/v1/volte` | b(@Body EnableDisableSimVoLTERequest enableDisableSimVoLTERequest, nu1<? super ApiResponse<VoLTEEnableDisableResponse>> nu1Var) |
| GET | `card/api/v1/featured-packages/volte-pack` | c(nu1<? super ApiResponse<CsoResponse>> nu1Var) |
| GET | `card/api/v1/cards/volte-activation/volte-activation-card` | d(nu1<? super ApiResponse<VoLTESliderResponse>> nu1Var) |

### Interface `pi0` (defpackage/pi0.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/general/api/v1/pages/super-qr-terms-conditions` | a(nu1<? super ApiResponse<TncResponse>> nu1Var) |
| GET | `/billing/api/v1/payment/accounts/status` | b(@Query("invoiceId") String str, nu1<? super ApiResponse<VerifyPaymentMethodResponse>> nu1Var) |
| GET | `/billing/api/v2/loan` | c(nu1<? super ApiResponse<EmergencyLoanResponse>> nu1Var) |
| POST | `/billing/api/v3/recharge/offer` | d(@Body RechargeOfferRequest rechargeOfferRequest, nu1<? super ApiResponse<RechargeOfferResponse>> nu1Var) |
| POST | `/billing/api/v1/payment/accounts` | e(@Field("method") String str, nu1<? super ApiResponse<RechargeInitiateResponse>> nu1Var) |
| GET | `/billing/api/v1/recharge/history/recent` | f(nu1<? super ApiResponse<List<RecentRechargeItem>>> nu1Var) |
| PATCH | `/billing/api/v1/payment/accounts/primary/{id}` | g(@Path("id") Integer num, nu1<? super ApiResponse<Object>> nu1Var) |
| GET | `/general/api/v1/pages/recharge-page-terms-conditions` | h(nu1<? super ApiResponse<TncResponse>> nu1Var) |
| POST | `/billing/api/v1/payment/initiate` | i(@Body RechargeInitiateRequest rechargeInitiateRequest, nu1<? super ApiResponse<RechargeInitiateResponse>> nu1Var) |
| GET | `/general/api/v1/pages/loan-terms-conditions` | j(nu1<? super ApiResponse<TncResponse>> nu1Var) |
| GET | `/billing/api/v1/payment/method-list` | k(nu1<? super ApiResponse<PaymentMethodResponse>> nu1Var) |
| GET | `/billing/api/v1/payment/accounts` | l(nu1<? super ApiResponse<PaymentMethodResponse>> nu1Var) |
| POST | `/billing/api/v1/loan/apply` | m(@Body LoanApplyRequest loanApplyRequest, nu1<Object> nu1Var) |
| GET | `/billing/api/v1/payment/invoice-details` | n(@Query("invoiceId") String str, nu1<? super ApiResponse<RechargeSuccessResponse>> nu1Var) |
| GET | `/billing/api/v1/recent/recharges` | o(@Query("msisdn") String str, @Query("page") String str2, nu1<? super ApiResponse<RecentRechargeResponse>> nu1Var) |
| GET | `/billing/api/v1/recharge/info` | p(@Query("type") String str, @Query("page") String str2, nu1<? super ApiResponse<RechargeInfoResponse>> nu1Var) |
| DELETE | `/billing/api/v1/payment/accounts/{id}/{method}` | q(@Path("id") Integer num, @Path("method") String str, nu1<? super ApiResponse<Object>> nu1Var) |
| GET | `/billing/api/v1/loan` | r(@Query("amount") Float f, nu1<? super ApiResponse<LoanResponse>> nu1Var) |
| GET | `/billing/api/v1/recharge/info` | s(@Query("type") String str, nu1<? super ApiResponse<RechargeInfoResponse>> nu1Var) |

### Interface `qi0` (defpackage/qi0.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/billing/api/v1/favorite-recharges` | a(nu1<? super ApiResponse<FavoriteRechargesResponse>> nu1Var) |
| DELETE | `/billing/api/v1/favorite-recharges/{id}` | b(@Path("id") int i, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/billing/api/v1/favorite-recharges` | c(@Body CreateFavoriteRechargeRequest createFavoriteRechargeRequest, nu1<? super ApiResponse<Object>> nu1Var) |
| POST | `/billing/api/v4/recharge/offer` | d(@Body RechargeOfferRequest rechargeOfferRequest, nu1<? super ApiResponse<RechargeOfferResponse>> nu1Var) |
| GET | `/billing/api/v1/my-recent-recharges` | e(nu1<? super ApiResponse<RevampRecentRechargesResponse>> nu1Var) |
| GET | `/billing/api/v1/payment/invoice-details` | n(@Query("invoiceId") String str, nu1<? super ApiResponse<VanillaRechargeResultResponse>> nu1Var) |

### Interface `r11` (defpackage/r11.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `card/api/v1/cards/brand` | A(@Query("keyword") String str, nu1<? super ApiResponse<ShopBrandResponse>> nu1Var) |
| GET | `card/api/v1/cards/dashboard/quick-links` | f(nu1<? super ApiResponse<QuickLinkResponse>> nu1Var) |
| GET | `card/api/v1/cards/more-menu` | g(nu1<? super ApiResponse<HomeMoreMenuResponse>> nu1Var) |
| GET | `card/api/v1/content/app-guide` | h(nu1<? super ApiResponse<AppGuiderResponse>> nu1Var) |
| GET | `card/api/v2/cards/wifi-dashboard/quick-links` | i(nu1<? super ApiResponse<QuickLinkResponse>> nu1Var) |
| GET | `card/api/v1/search` | j(nu1<? super ApiResponse<SearchBulkResponse>> nu1Var) |
| GET | `card/api/v1/cards/loyalty/loyalty-menu-revamped` | k(nu1<? super ApiResponse<LoyaltyMenuRevampedResponse>> nu1Var) |
| GET | `card/api/v1/products/corporate` | l(nu1<? super ApiResponse<CorporateProductsResponse>> nu1Var) |
| POST | `card/api/v1/preferences` | m(@Body PreferenceRequest preferenceRequest, nu1<? super ApiResponse<PreferenceResponse>> nu1Var) |
| GET | `card/api/v1/cards/dashboard/whats-new` | n(nu1<? super ApiResponse<WhatsNewResponse>> nu1Var) |
| GET | `card/api/v1/cards/shop` | o(@Query("keyword") String str, nu1<? super ApiResponse<ShopResponse>> nu1Var) |
| GET | `card/api/v1/cards/discover` | p(nu1<? super ApiResponse<DiscoverResponse>> nu1Var) |
| GET | `/account/api/v1/corporate-profile` | q(nu1<? super ApiResponse<CorporateProfileResponse>> nu1Var) |
| GET | `card/api/v1/cards/dashboard/just-for-you` | r(@Query("balance") Float f, @Query("voice") Float f2, @Query("data") Float f3, @Query("validity") String str, nu1<? super ApiResponse<JustForYouResponse>> nu1Var) |
| GET | `card/api/v1/cards/dashboard` | s(nu1<? super ApiResponse<DashboardResponse>> nu1Var) |
| GET | `card/api/v2/cards/partner-ads/partner-ads` | t(nu1<? super ApiResponse<PartnerAdsResponse>> nu1Var) |
| GET | `package/api/v1/corporate/dashboard-packs` | u(nu1<? super ApiResponse<AxentecDashboardPacksResponse>> nu1Var) |
| GET | `card/api/v1/news` | v(nu1<? super ApiResponse<NewsResponse>> nu1Var) |
| GET | `card/api/v1/cards/landing/splash-screen` | w(nu1<? super ApiResponse<OnboardingResponse>> nu1Var) |
| GET | `card/api/v2/cards/quick-access-menu/quick-access` | x(nu1<? super ApiResponse<QuickLinkResponse>> nu1Var) |
| GET | `card/api/v1/cards/corporate` | y(nu1<? super ApiResponse<AxentecResponse>> nu1Var) |
| GET | `card/api/v1/cards/loyalty-menu` | z(nu1<? super ApiResponse<LoyaltyMenuResponse>> nu1Var) |

### Interface `sq6` (defpackage/sq6.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `account/api/v1/balance` | a(nu1<? super ApiResponse<BalanceResponse>> nu1Var) |
| GET | `account/api/v1/profile` | b(nu1<? super ApiResponse<ProfileResponse>> nu1Var) |
| POST | `/api/v1/customer/auth/registration` | c(@Body RegistrationRequest registrationRequest, nu1<? super ApiResponse<RegistrationResponse>> nu1Var) |
| POST | `account/api/v1/profile/picture/update` | d(@Body ProfilePicRequest profilePicRequest, nu1<? super ApiResponse<ProfilePicUpdateResponse>> nu1Var) |
| GET | `account/api/v1/loyalty-and-coin` | e(@Query("is_card") int i, nu1<? super ApiResponse<LoyaltyResponse>> nu1Var) |
| GET | `account/api/v1/loyalty-and-coin` | f(nu1<? super ApiResponse<LoyaltyAndCoinResponse>> nu1Var) |
| POST | `account/api/v1/profile/update` | g(@Body ProfileResponse profileResponse, nu1<? super ApiResponse<ProfilePicUpdateResponse>> nu1Var) |

### Interface `tv5` (defpackage/tv5.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `/api/v1/customer/auth/he/login` | a(@Header("X-Msisdn") String str, @Body HeLoginSubmit heLoginSubmit, nu1<? super ApiResponse<LoginResponse>> nu1Var) |

### Interface `v22` (defpackage/v22.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `/card/api/v1/cards/content/customer-services` | a(nu1<? super ApiResponse<CustomerServiceResponse>> nu1Var) |
| GET | `/card/api/v1/cards/content/get-in-touch` | b(nu1<? super ApiResponse<SocialServiceResponse>> nu1Var) |
| GET | `/account/api/v1/feedback/categories` | c(@Query("type") String str, nu1<? super ApiResponse<FeedbackCategoryResponse>> nu1Var) |
| POST | `/account/api/v1/experience/record` | d(@Body ComplainExperienceRecordBody complainExperienceRecordBody, nu1<? super ApiResponse<ComplainExperienceRecordResponse>> nu1Var) |
| GET | `/general/api/v1/sso` | e(@Query("id") String str, @Query("lat") Double d, @Query("long") Double d2, @Query("SS") Integer num, @Query("RSSI") Integer num2, @Query("RSRP") Integer num3, @Query("RSRQ") Integer num4, nu1<? super ApiResponse<ComplaintCreationLinkResponse>> nu1Var) |
| POST | `/account/api/v1/complaints` | f(@Body ComplainUpdateBody complainUpdateBody, nu1<? super ApiResponse<ComplainUpdateResponse>> nu1Var) |
| POST | `/account/api/v1/feedback` | g(@Body FeedbackSubmissionBody feedbackSubmissionBody, nu1<? super ApiResponse<FeedbackSubmissionResponse>> nu1Var) |
| GET | `/account/api/v2/complaints` | h(nu1<? super ApiResponse<ComplaintsResponse>> nu1Var) |
| GET | `/account/api/v1/feedback/list` | i(nu1<? super ApiResponse<FeedbackListResponse>> nu1Var) |
| GET | `/account/api/v2/complaints/{complaint_id}` | j(@Path("complaint_id") String str, nu1<? super ApiResponse<ComplaintDetailResponse>> nu1Var) |
| GET | `/account/api/v1/complaints/{complaint_id}/questionnaire` | k(@Path("complaint_id") String str, nu1<? super ApiResponse<ComplaintQuestionnaireResponse>> nu1Var) |

### Interface `v68` (defpackage/v68.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| POST | `/retailer/api/v1/super-qr/easyplan/price` | a(@Body SuperQrEasyPlanPriceRequest superQrEasyPlanPriceRequest, nu1<? super ApiResponse<SuperQrEasyPlanPriceResponse>> nu1Var) |
| GET | `retailer/api/v1/super-qr/requests` | b(nu1<? super ApiResponse<SuperQrRequestsResponse>> nu1Var) |
| GET | `/retailer/api/v1/super-qr/packages/callable` | c(@QueryMap Map<String, String> map, nu1<? super ApiResponse<TabItem<List<Offer>>>> nu1Var) |
| GET | `/retailer/api/v1/super-qr/packages` | d(@Query("last_purchase_id") String str, @Query("pack_type") String str2, @Query("oneTimePack") String str3, nu1<? super ApiResponse<PackageListResponse>> nu1Var) |
| POST | `retailer/api/v1/super-qr/scan` | e(@Body SuperQrScanRequest superQrScanRequest, nu1<? super ApiResponse<SuperQrScanResponse>> nu1Var) |
| PUT | `/retailer/api/v1/super-qr/requests/cancel` | f(@Body List<SuperQrCancelRequestItem> list, nu1<? super ApiResponse<SuperQrRequestResponse>> nu1Var) |
| GET | `/retailer/api/v1/super-qr/easyplan/config` | g(nu1<? super ApiResponse<SuperQrEasyPlanConfigResponse>> nu1Var) |

### Interface `zb0` (defpackage/zb0.java)

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `account/api/v1/balance-transfer/validate/msisdn/{msisdn}` | a(@Path("msisdn") String str, nu1<? super ApiResponse<ValidateNumberResponse>> nu1Var) |
| GET | `account/api/v1/balance-transfer/tnc` | b(nu1<? super ApiResponse<BalanceTransferTnCResponse>> nu1Var) |
| GET | `account/api/v1/balance-transfer/eligibility` | c(nu1<? super ApiResponse<BalanceTransferEligibilityResponse>> nu1Var) |
| POST | `account/api/v1/balance-transfer/process` | d(@Body BalanceTransferRequest balanceTransferRequest, nu1<? super ApiResponse<BalanceTransferSuccessModel>> nu1Var) |
| POST | `account/api/v1/balance-transfer/request/otp` | e(@Body BalanceTransferSendOtpRequest balanceTransferSendOtpRequest, nu1<? super ApiResponse<SendOtpResponse>> nu1Var) |

### Interface `a5` (defpackage/a5.java) — account, linked accounts, HISTORY

| Method | Path | Signature (params → response) |
|---|---|---|
| GET | `account/api/v1/usage-history` | a() → ApiResponse<UsageHistoryTabResponse> |
| GET | `account/api/v1/usage-history` | A(@QueryMap Map<String,String>) → ApiResponse<UsageHistorySummaryResponse> |
| GET | `account/api/v1/usage-history` | C(@QueryMap) → ApiResponse<UsageHistoryRechargeResponse> |
| GET | `account/api/v1/usage-history` | E(@QueryMap) → ApiResponse<UsageHistorySubscriptionResponse> |
| GET | `account/api/v1/usage-history` | H(@QueryMap) → ApiResponse<UsageHistoryLoanResponse> |
| GET | `account/api/v1/usage-history` | i(@QueryMap) → ApiResponse<UsageHistoryResponse> |
| GET | `account/api/v1/usage-history` | l(@QueryMap) → ApiResponse<UsageHistoryPointsResponse> |
| GET | `account/api/v1/usage-history` | t(@QueryMap) → ApiResponse<UsageHistoryResponse> |
| GET | `account/api/v3/balance/history` | k() → ApiResponse<BalanceHistoryResponse> |
| GET | `account/api/v2/balance/history` | r() → ApiResponse<BalanceHistoryResponse> |
| GET | `account/api/v1/linked-account` | D(@Query("page") String) → ApiResponse<LinkedAccountResponse> |
| GET | `account/api/v1/linked-account/balance/{msisdn}` | y(@Path("msisdn")) → ApiResponse<LinkedAccountBalanceResponse> |
| POST | `account/api/v1/linked-account` | g(@Body DeleteAccountBody) → ApiResponse<AccountDeleteResponse> |
| POST | `account/api/v1/linked-account/send-otp` | I(@Body OtpAskedBodyForAddingAccount) → ApiResponse<SendOtpResponse> |
| POST | `account/api/v1/linked-account/verify-otp` | s(@Body VerifyOtpBodyForAddingAccount) → ApiResponse<VerifyOtpResponseForAddingAccount> |
| POST | `account/api/v1/linked-account/unlink-parent` | z(@Body DeleteAccountBody) → ApiResponse<Object> |
| POST | `/api/v1/customer/auth/account/switch` | x(@Body SwitchAccountBody) → ApiResponse<LoginResponse> |
| POST | `account/api/v1/validate/msisdn` | F(@Body ValidateMsisdnRequest) → ApiResponse<ValidateMsisdnResponse> |
| GET | `account/api/v1/{path}/send-otp` | f(@Path("path")) → ApiResponse<SendOtpResponse> |
| POST | `account/api/v1/{path}/verify-otp` | m(@Path("path"), @Body VerifyMigrationOtpRequest) → ApiResponse<MigrationOtpSuccessResponse> |
| GET | `account/api/v1/{path}/check-eligibility` | c(@Path("path")) → ApiResponse<MigrationEligibilityResponse> |
| GET | `account/api/v1/dnd` | w() → ApiResponse<DoNotDisturbResponse> |
| POST | `account/api/v1/dnd` | e(@Body UpdateDNDStatusRequest) → ApiResponse<DoNotDisturbResponse> |
| POST | `account/api/v1/package/ppu` | q(@Body PpuRequest) → ApiResponse<PpuToggleResponse> |
| POST | `account/api/v1/package/use` | n(@Body UsePackRequest) → ApiResponse<InternetPackToggleResponse> |
| POST | `account/api/v1/package/auto-renew` | h(@Body AutoRenewRequest) → ApiResponse<InternetPackToggleResponse> |
| GET | `account/api/v1/active-rate-cutter` | v() → ApiResponse<ActiveRateCutterResponse> |
| POST | `account/api/v1/gift/claim` | p(@Body ClaimGiftCoinRequest) → ApiResponse<GiftClaimResponse> |
| GET | `account/api/v1/referrals` | G() → ApiResponse<ReferralsResponse> |
| GET | `account/api/v1/referrals/link` | B() → ApiResponse<ReferralLinkResponse> |
| POST | `account/api/v1/shared/referrals` | d(@Body ReferralAcknowledgementRequest) → ApiResponse<ReferralAcknowledgementResponse> |
| GET | `account/api/v1/experience` | o() → ApiResponse<ExperienceResponse> |
| POST | `account/api/v1/experience/record` | u(@Body ExperienceRecordRequest) → ApiResponse<ExperienceRecordResponse> |
| GET | `account/api/v1/new-sim-offer` | b(@Query("isClaimed") int, @Query("hasNewSimOffer") int) → ApiResponse<NewSimOfferResponse> |
| POST | `account/api/v1/new-sim-offer/claim` | j() → ApiResponse<NewSimOfferClaimResponse> |

---

*Static analysis of Cirkle 10.15.3 (`net.omobio.airtelsc`), base APK SHA-256 `224298cde96c2152dc93bc9a33cea19f1711ba035ebbdd29b3f1b16e2c7abb75`. No app execution, no server contact.*
