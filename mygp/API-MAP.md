# MyGP 5.18.0 — API Reverse Engineering Map

**Artifact:** `sample/mygp-5.18.0.apk` — MyGP (Grameenphone), package `com.portonics.mygp`, version **5.18.0 (versionCode 456)**, 30,933,630 bytes
**SHA-256:** `5c6ea5b7390b30467fce6aa7f74ead325ebe273b647bbc2d6c964d6210ce1efc` (re-verified before analysis; MD5 `bbe4f14c3ec1814e1139016b5e7d6a85`, SHA-1 `cff6ffec79329f8d82d20d23ccbbd66b2fd034b2` match published values)
**Method:** static analysis only (triage + jadx decompile + dex disassembly). The app was never executed and no request was ever sent to Grameenphone servers. Every claim below cites a class or file in `jadx/sources/` (or the dex disassembly where jadx had not reached a class).
**Decompile coverage:** jadx 1.5.1 (JDK 17, `-j 2`, heap capped for this VM) processed 14,872 of 22,101 classes (~67%) and wrote 17,754 `.java` files before stalling indefinitely on a pathological class; it was stopped. All `com.portonics` API-layer packages (interfaces, DTOs, repositories, the `usagehistory` feature module) **were** decompiled — 1,625 files under `com/portonics` + `com/mygp`. Where a class was not yet decompiled (the `U8/*` interceptors, the `Auth` DTO, the repository impl), findings come from `dexdump` disassembly of `classes4.dex` and are marked *(dex)*. Raw extraction artifacts: `endpoints_raw.txt` / `endpoints_raw.json` (167 literal-path endpoints), `endpoints_url.txt` (35 `@Url` dynamic endpoints), `extract_endpoints_out.txt` (skill script run: 149 distinct endpoints inside `com/portonics` alone), `triage.txt`, `app_inspect.txt`.

---

## 1. App facts and framework verdict

- **Framework: native Android, Kotlin.** Evidence: Kotlin metadata throughout, activities under `com.portonics.mygp.ui.*`, Jetpack Compose UI (`MainUsageHistoryScreenKt` etc.), 6 DEX files, native libs for 4 ABIs (arm64-v8a, armeabi-v7a, x86, x86_64). No Flutter/RN/Unity engine markers (the `mono` string in triage is a false positive from library strings).
- minSdk 21, targetSdk 34, `allowBackup=false`, `usesCleartextTraffic=true` (`AndroidManifest.xml`, `res/xml/network_security_config.xml`).
- Permissions include `READ_PHONE_STATE`, `READ_CONTACTS`, `CAMERA`, fine/coarse location, `AD_ID` (advertising ID), SMS receive (OTP auto-read via exported `SmsBroadcastReceiver`).
- Exported components include the launcher `SplashActivity`, `LoginActivity`, `MainActivity`, `BkashSignUpLandingActivity`, and **`com.portonics.features.usagehistory.view.UsageHistoryActivity` (exported)**.
- Deep links: `mygp://`, `https://mygp.grameenphone.com`, `https://www.grameenphone.com`, `mygp-netcore://` (Netcore/Smartech).
- DI is mixed: **Koin** for the network module (`T8/a.java`, classes4.dex) and **Hilt** inside the usage-history feature (`Hilt_UsageHistoryActivity`).
- Networking: Retrofit + Gson + RxJava2 + OkHttp (timeouts 5s connect / 10s write / 20s read), Chucker traffic inspector compiled in (interceptor present; logging level NONE in the build, see §5).

---

## 2. HISTORY API — DEEP DIVE (priority section)

The History feature lives in its own module: **`com.portonics.features.usagehistory`** (406 classes in classes4.dex). Entry point: exported activity `com.portonics.features.usagehistory.view.UsageHistoryActivity` (Hilt + Jetpack Compose). Screens: `MainUsageHistoryScreenKt`, `UsageHistoryDetailScreenKt`, `RoamingMainUsageHistoryScreen`, `RoamingDetailUsageHistoryScreen`, `PrepaidItemizedBillPrepareScreenKt`; navigation destinations `UsageHistoryScreen.Detail / RoamingMain / RoamingDetail` (3 nav arguments each). ViewModel source files named in Kotlin metadata: `RoamingMainUsageHistoryViewModel.kt`, `RoamingDetailUsageHistoryViewModel.kt` (main/detail ViewModels follow the same pattern; their decompiled classes are R8-renamed under `view/main/`, `view/detail/`, `view/roaming/*`).

### 2.1 History endpoints

| # | Method & full URL | Retrofit declaration | Response model | Parameters |
|---|---|---|---|---|
| H1 | `GET https://mygp.grameenphone.com/mygpapi/v2/usage_history` | `com.portonics.features.usagehistory.domain.api.UsageHistoryApiService.fetchUsageHistory()` | `UsageHistoryResponse` | **None declared.** No query, no body. MSISDN and token travel in headers (see §5). |
| H2 | `GET https://mygp.grameenphone.com/mygpapi/services/v1/vas/get-subscription-details` | `UsageHistoryApiService.getSubscribedVasServices()` (also declared in `com.portonics.mygp.api.VasServiceInterface`) | `VasServicesResponse` | None declared. |
| H3 | `GET https://mygp.grameenphone.com/mygpapi/services/v1/vas/get-history` | `com.portonics.mygp.api.VasServiceInterface` | `VasHistoryResponse` (module copy in `features.usagehistory.domain.model`) | None declared. |
| H4 | `GET https://mygp.grameenphone.com/mygpapi/orders/v1/bill-payments` | `com.portonics.mygp.api.PaymentHistoryInterface` → repo `com.portonics.mygp.data.payment_history.PaymentHistoryRepository` | `PaymentHistory` / module copy `BillPaymentHistoryResponse` | None declared. |
| H5 | `GET https://mygp.grameenphone.com/mygpapi/rne/v2/get-history?page=&limit=` | `com.portonics.mygp.api.ReferEarnInterface` | (refer-and-earn history) | `@Query("page")`, `@Query("limit")` — the only paginated history endpoint found. |
| H6 | `GET https://mygp.grameenphone.com/mygpapi/itemized-bill` | hardcoded URL string in dex (classes4.dex strings); no Retrofit declaration; calling class not identified in decompiled output | — | Itemized-bill UI exists in-module (`view/itemized_bill/`, `PrepaidItemizedBillPrepareScreenKt`, postpaid models in `com.portonics.mygp.ui.postpaid_itemized_bill`). |
| H7 | `https://mygp.grameenphone.com/mygpapi/x/call_history/auth` | hardcoded URL string in dex; no Retrofit declaration found | — | Appears to be an auth-gated call-history web/API route; caller not identified statically. |
| H8 | `https://mygp.grameenphone.com/mygp/recharge-history` | web page URL in dex strings (opened in WebView, `com.portonics.mygp.util.WebViewHelper` pattern) | — | Legacy recharge-history web view. |

### 2.2 How H1 actually works (read from code)

- **One-shot bundle, client-side everything.** `UsageHistoryRepositoryImpl` (dex: `com.portonics.features.usagehistory.domain.repository.UsageHistoryRepositoryImpl`) exposes `getUsageHistoryMainUiModel`, `getUsageHistoryDetailUiModel`, `getUsageHistoryRoamingMainUiModel`, `getRoamingUsageHistoryDetailUiModel`, `getFilteredItems`, `getRoamingFilteredItems`, `getActiveSubscriptions`, `createPdf`. Its `callAPIs` launches **two parallel deferred calls**: the usage-history fetch (H1) and an FNF list fetch (`fnfDeferred` + `usageHistoryDeferred` inner classes).
- **No server-side filtering or pagination.** Date range and category filtering happen on-device: `FilterItemUiModel` carries `from: Long` and `to: Long` (epoch), a `Slug`, `calenderMaxDaysAllowed: Int`, `source`, `isSelected`. UI strings confirm the model: *"Showing usages from last 30 days"*, *"Showing Usage from Dec 10 - Dec 17"*.
- **The window is server-configured.** `UsageHistoryResponse.settings.common_properties.max_allowed_days` (Integer, **default 30** in the DTO) caps how far back history goes. Per-menu overrides exist: each `UsageHistoryMenu` also has its own `max_allowed_days`.
- **Categories are server-driven.** The response's `menu` map and each item's `slug` decide what shows. Client-side category enum `UsageHistoryType` (slug values): `divider`, `voice-history`, `internet-history`, `sms-history`, `subscriptions`, `recharge`, `pack-history`, `call-drop-and-refund-history`, `balance-transfer-history`, `roaming-history`. Roaming mirror enum `RoamingUsageHistoryType`: `roaming-divider`, `roaming-voice-history`, `roaming-internet-history`, `roaming-sms-history`, `roaming-subscriptions`, `roaming-recharge`, `roaming-pack-history`.
- **Menus can point at their own endpoints.** `UsageHistoryMenu.endpoint` is a server-supplied URL string per menu entry — the client is built to follow server-configured endpoints (consumed via the `@Url` services in §7.2). *(Which concrete values the server sends today is not confirmable statically — see §10.)*
- **PDF export is on-device.** `PdfFieldHelper` + `GeneratePdfUseCaseImpl` + `UsageHistoryRepositoryImpl.createPdf` generate an itemized-bill PDF locally from the fetched data; no upload endpoint is involved.
- Use-case layer (dex class names; jadx files are R8-renamed `domain/use_case/a.java`–`j.java`): `GetUsageHistoryMainUiModelUseCaseImpl`, `GetUsageHistoryDetailUiModelUseCaseImpl`, `GetFilteredItemsUseCaseImpl`, `UsageHistoryRoamingMainUiModelUseCaseImpl`, `RoamingDetailUsageHistoryUiModelUseCaseImpl`, `RoamingFilteredItemsUseCaseImpl`, `GeneratePdfUseCaseImpl`. Repository interface: `com.portonics.features.usagehistory.domain.repository.a` (methods a–h over `FilterItemUiModel` + `UsageHistoryType`).

### 2.3 DTO field lists (verbatim JSON names)

**`UsageHistoryResponse`** (`features.usagehistory.domain.model`, extends `com.mygp.common.model.ModelV2`, whose only field is `error`):
- `cdr`: List\<UsageHistoryCategory\>
- `menu`: Map\<String, UsageHistoryMenu\>
- `sub_menu`: UsageHistorySubMenu { `roaming`: Map\<String, UsageHistoryMenu\> }
- `settings`: Settings { `assets`: Map\<String,String\>, `themes`: Map\<String, Theme {`bg_color`, `text_color`}\>, `common_properties`: CommonProperties { `max_allowed_days`: Integer = 30 } }

**`UsageHistoryCategory`**: `title`, `type`, `slug`, `data`: List\<UsageHistoryItem\> — all String except `data`.

**`UsageHistoryItem`** (the CDR record — 17 fields, all String except `timestamp: long`):
`auto_renewal_flag`, `b_party`, `cdr_type`, `channel_source`, `consumed_usage`, `msisdn`, `offer_validity`, `source`, `timestamp`, `usage_charge`, `usage_date`, `usage_flag`, `usage_flag_type`, `usage_time`, `usage_type`, `offer_name`, `fnf_flag`.

**`UsageHistoryMenu`**: `visible` (int), `endpoint` (String), `title`, `icon`, `section` (int), `max_allowed_days`, `front_end_show_logic` (`com.mygp.common.model.FrontEndShowHideLogic`).

**`VasHistoryResponse`** (H3): `data`: List\<History { `date_time`, `service_id`, `service_name`, `transaction_type` }\>, `start_date`, `end_date`.

**`PaymentHistory` / `BillPaymentHistoryResponse`** (H4): `result`: List\<Item\>, `settings`: { `duration`: { `unit`, `value` } }. Item fields: `id`, `action`, `amount`, `date`, `time`, `type`, `unit` (in `com.portonics.mygp.model.paymentHistory.PaymentHistoryItem`, `id` is Integer and `amount` is Double; in the usagehistory-module copy `BillPaymentHistoryResponse.BillPaymentHistoryItem` both are String). The `settings.duration` tells the client which period the returned payments cover; the request itself declares no parameters.

**`RechargeHistoryResponse`** (module DTO, extends ModelV2; its calling endpoint was not identified in decompiled code — see §10): `result`: List\<Recharge { `amount`, `date`, `time`, `eb`: EmergencyBalance { `eb_adjusted_amount`, `transaction_amount` } }\>, `text`.

### 2.4 History call chain (summary)

`UsageHistoryActivity` (exported, Hilt) → Compose screens (`MainUsageHistoryScreenKt` / detail / roaming) → ViewModels → use cases (`GetUsageHistoryMainUiModelUseCaseImpl` etc.) → `UsageHistoryRepositoryImpl` → `UsageHistoryApiService` (H1 + H2) on the main Retrofit instance (base `https://mygp.grameenphone.com/mygpapi/`), with FNF fetched in parallel; bill payments via `PaymentHistoryRepository` → `PaymentHistoryInterface` (H4); VAS history via `VasServiceInterface` (H3). All requests pass the interceptor chain in §5, so every History call carries `Authorization: Bearer`, `APP-MSISDN`, `APP-MSISDN-OLD`, `User-Agent`, `Accept-Language`, `X-REFERENCE-ID`.

---

## 3. Hosts, base URLs, environments

**Primary API base:** `https://mygp.grameenphone.com/mygpapi/` — hardcoded in the Koin network module `T8/a.java` (dex), used by two identical Retrofit instances (Gson + RxJava2). A third Retrofit builder with **no base URL** serves dynamic/`@Url` hosts, and a third OkHttpClient serves third-party calls.

| Host | Role | Evidence |
|---|---|---|
| `mygp.grameenphone.com` | Main API (`/mygpapi/…`), web pages (`/mygp/recharge-history`), deep links | `T8/a.java`; dex strings |
| `apigw.grameenphone.com` | API gateway: `https://apigw.grameenphone.com/mygp/` (cards, score, weather, news, banners, districts, vouchers, referral, prayers) and `https://apigw.grameenphone.com/oauth/v2/token` | `com.portonics.mygp.api.l.java` (URL constants class) |
| `mygptest.grameenphone.com` / `mygptest2.grameenphone.com` | Test environment — present in `assetlinks.json` and the network-security domain-config (cleartext allowed for `mygptest`); **no code path selecting it was found** in the release build | assets; `res/xml/network_security_config.xml` |
| `connect.telenordigital.com` | Telenor Connect ID (OAuth login) | dex strings; `AuthInterface` ConnectID methods |
| `api.ims.bka.sh` | bKash IMS API, base `https://api.ims.bka.sh/v1.0.0/` | `BkashSignupDynamicModuleActivity` |
| `gpad.tech` (`as.` / `dgs.` / `ups.` subdomains) | Grameenphone ad/tracking services | dex strings |
| `net-exp.grameenphone.com` | `POST /v1/diagnostics/messages` network-experience diagnostics | dex strings |
| `payment.islamicservice.net`, `islamic-content.sgp1.digitaloceanspaces.com` | Deen/Islamic module payments + content CDN | dex strings |
| `static.revechat.com` | REVE Chat support widget | `SupportFragment` |
| `mygp.li` | GP short-link domain (WebView helper) | `WebViewHelper` |
| `mygp-home.deenislamic.com` | Deen Islamic home content | dex strings |

**Environment selection:** none found for the main API — the production base URL is a compile-time constant in `T8/a.java`; there is no build-type or remote-config switch in the decompiled network module. Several endpoints also exist as **hardcoded absolute URLs** in dex strings under `https://mygp.grameenphone.com/mygpapi/` (e.g. `auth/send-otp`, `otp`, `guest-login`, `me?hash=`, `settings?hash=`, `profile`, `current-usage`, `itemized-bill`, `x/call_history/auth`, `emergency-balance`, `fnf-add` / `fnf-delete` / `fnf-list/`, `loyalty/*`, `migrate`, `promocodes/*`, `recharge/offer`, `vas`, `vas/stop-all`, `notification`, `widget`, `v1/customers/status`, `v2/refresh-token-all/android`, `v2/oauth/connectid/refresh-token/android`, `oauth/connectid/do-login/android/456/wifi`, `uploads/sports/`) — these are called by the legacy god-class `com.portonics.mygp.api.Api` (~80 R8-renamed methods, classes4.dex) alongside the Retrofit interfaces.

The recurring **`?hash=` / `@Query("hash")`** parameter (on `me`, `settings`, `profile`, flexiplan, catalogs, Zee5, foreign balance) is a server-issued settings hash: code reads it as `Application.settings.hash` (`MeApiRepository`), i.e. a value handed to the client by the settings endpoint, not a locally computed credential. A plain MD5 hex helper exists in `com.portonics.mygp.util.v0.R0(String)` but was not tied to this parameter in decompiled code.

---

## 4. Auth model (end to end)

**Token type:** OAuth2 Bearer. `Authorization: Bearer <access_token>` is added by the auth interceptor (below). Token DTO **`com.portonics.mygp.model.auth.Auth`** (dex): `access_token` (String), `refresh_token` (String), `id` (Long), `msisdn` (String), `is_primary` (Integer), `ng` (Integer), `created_at` (Long), `expire_at` (Long); manual `fromJson` / `toJson` / `listFromJson` (hand-rolled JSON, not a Gson data class). The live token is held in statics/globals: `Api.f49235c` (static Auth in `com.portonics.mygp.api.Api`) and `Application.subscriber.auth` (used by `MeApiRepository`). Persistence backing for these globals (which SharedPreferences/DataStore file) was **not** traced to a named store in decompiled code — see §10. A Room database table `userpref` with plaintext `token` and `refresh_token` columns also exists in dex strings, but its schema (tasbeeh columns) ties it to the embedded Deen/Islamic module, not the main GP session.

**Login flows** (`com.portonics.mygp.api.AuthInterface`, all on the main base URL unless noted):
1. **OTP login (primary):** `GET v2/otp-login?msisdn=<number>` → `OtpResponse { result: String }` (sends the OTP; SMS auto-read by the exported `SmsBroadcastReceiver`) → `POST v2/otp-login` with `@Body Map<String,String>` → `Auth`. Related: `POST v2/code` (`@Body Map<String,String>` → `Auth`), `GET @Url …` `getCode()` → `CodeResponse { code }` and `getMsisdn()` → `MsisdnResponse { msisdn }` — these hit the gateway-style URLs the refresh logic also references (`/mygpapi/code?`, `/mygpapi/v2/code?`, `/mygpapi/msisdn?`).
2. **Telenor Connect ID:** `POST v2/oauth/connectid/get-token/android` (`@Body` Gson JsonObject → `Auth`, sync + async variants); OAuth client id in resources: `connect_client_id` = `gp-mygpselfc…` (masked). Hardcoded companions: `v2/oauth/connectid/refresh-token/android`, `oauth/connectid/do-login/android/456/wifi` (456 = this versionCode).
3. **Gateway OAuth:** `POST https://apigw.grameenphone.com/oauth/v2/token` (constant in `api/l.java`).
4. **Account linking:** `POST auth/link/token` (`@Tag` + `@Body` JsonObject → `Auth`); multi-number management via `MultiLoginInterface` (`v2/account-links` CRUD, §7).
5. **Guest mode:** hardcoded `…/mygpapi/guest-login`; guest variants of banners/flexiplan/promotions/cards exist as `@Url` services (§7.2); `GuestModeAttributes` participates in the auth interceptor.
6. **Logout:** `GET logout` and `GET logout-from-all-device`, both taking an explicit `@Header("Authorization")`.

**Refresh:** interceptor `U8/b` (dex) watches for expiry signals (`"RefreshToken Expire or Invalid"`, `"expired or expiring"`), refreshes under a static `LOCK` (single-flight) and retries the original request; refresh paths referenced: relative `refresh-token`, `v2/otp-login`, plus the code/msisdn URLs above, against both `mygp.grameenphone.com/mygpapi` and `apigw.grameenphone.com`. On refresh failure it forces logout (`"auto_logout_executed"`, posting `id` / `userId` / `reason` as JSON). A bulk variant `v2/refresh-token-all/android` exists as a hardcoded URL (multi-account refresh).

---

## 5. HTTP stack and interceptors

Koin module `T8/a.java` (dex) builds two OkHttpClients (the second adds `retryOnConnectionFailure`) and this interceptor chain, in order:

| Order | Interceptor | Class | Behavior |
|---|---|---|---|
| 1 | Maintenance interceptor | `T8.h` ("mmInterceptor") | Maintenance-mode gate (name from Koin qualifier). |
| 2 | User-Agent / identity | `U8.e` (dex; takes `Context`) | Sets **`User-Agent`** (built from `MULTIVARIANT/<ver>`, `OL/<ver>`, advertising ID via `userAgentWithADID`, device id), **`APP-MSISDN`** (`getCurrentMsisdn`), **`APP-MSISDN-OLD`** (`getLastMsisdn`), **`Accept-Language`**, **`X-REFERENCE-ID`**, `Vary`. Knows non-GP user status. |
| 3 | Logging | `T8.g` | OkHttp `HttpLoggingInterceptor` at **Level.NONE** in this build (no body logging). |
| 4 | Auth | `U8.b` (dex) | Adds `Authorization: Bearer …`; refresh-and-retry on expiry (§4). |
| 5 | API/cache | `U8.a` (dex) | Response cache handling: sets `Cache-Control: public, max-stale=…`, strips `Pragma`; analytics keys `response_code_…`; debug tags `APIDebug:` / `IOExceptionDebug`; `SILENT` mode support. Adds no request headers. |
| 6 | Chucker | `T8.f` | ChuckerInterceptor (traffic inspector library) compiled into the release build. |

Plus, on specific clients: `U8.c` (dex) — a **response** interceptor reading the **`Custom-Hash` response header** into `InstantCardRefreshManager` (a content-version hash that triggers home-card refresh — **not** request signing); `U8.d` — rewrites `+` → `%2b` in request URLs. HTTP cache is enabled on the clients. Some calls add per-endpoint headers instead: `X-Analytics-ID` (recharge calls), `Cache-Control` (catalog), `deviceFingerprint` (bKash OTP), explicit `Authorization` (logout, guest flexiplan/promotions).

---

## 6. Signing, encryption, pinning, secrets — verdicts

- **Request signing: NONE found.** No HMAC/signature header is computed for API calls anywhere in the app packages. The only hash-like mechanisms are (a) the server-issued `settings.hash` query value (§3) and (b) the `Custom-Hash` **response** header used for card-content versioning (`U8.c`). Auth rests entirely on the Bearer token + `APP-MSISDN` headers over HTTPS.
- **Payload encryption: none for the main API.** The one crypto helper in app code, `com.portonics.mygp.util.C3575m` (**AES/CTR/NoPadding**, key + IV passed in by the caller), is used only by the live-score feature (`com.portonics.mygp.ui.live_score.view.core.e`) to decrypt the encrypted sports feed (cf. bundled `assets/all_live_encrypted_data.json`). DRM tokens for Bioscope/Zee5-style content come from `services/v1/drm/{partner}/get-token` (`DrmTokenApiService`, Widevine).
- **Certificate pinning: NONE.** No `CertificatePinner` usage in app packages (the class exists only as library code), no `sha256/` pin strings in any DEX, and `res/xml/network_security_config.xml` sets `cleartextTrafficPermitted=true` with system anchors only and **no `<pin-set>`**; debug-overrides trust user-installed certs, and cleartext is explicitly allowed for the test domain. Consequence: the app accepts any CA-issued cert for its API hosts (and, in debug builds, user CAs).
- **Hardcoded secrets:** no `client_secret`, private key, or API secret for Grameenphone's own API was found in app sources or dex strings. Present and standard-for-mobile: Firebase `google_api_key` = `AIzaSyBVAMqh…` (masked), `google_app_id` `1:4048174205…`, sender `40481742059`; Google web client id `40481742059-…` (masked); Telenor Connect client id `gp-mygpselfc…` (masked). `assets/bid-log-key-public.key` is a PEM **public** key (SHA-256 `c89b32e1756fece7b9e8f7bbba57f7856bf1063770593681cef1e092017cfe33`) belonging to the biometric (Zoloz) logging SDK. The `X-Goog-Api-Key`, `X-Hansel`, `X-CRASHLYTICS-*` header names in strings belong to Firebase/Hansel/Crashlytics SDKs.

---

## 7. Endpoint inventory

**Totals:** 167 endpoints with literal paths across 66 Retrofit interface files (Appendix A), plus 35 endpoints declared with bare annotations + `@Url` dynamic URLs (§7.2), plus the hardcoded absolute URLs in §3. The skill's `extract_endpoints.py` independently found 149 distinct endpoints within `com/portonics` alone.

### 7.1 Counts by feature (literal-path interfaces)

| Feature area | Interfaces | Endpoints |
|---|---|---|
| Auth / account / multi-login / devices | AuthInterface (8+2 @Url), MultiLoginInterface (6), AccountApiService (4), LoggedInDevicesApiService (2), MySimsApiService + BiometricService (recycled-sim/biometric) | ~24 |
| Balance / usage summary | BalanceInterface (7), ForeignApiService (2) | 9 |
| **History** | UsageHistoryApiService (2), PaymentHistoryInterface (1), VasServiceInterface get-history (1), ReferEarnInterface (1) | **5 (+2 hardcoded, §2)** |
| VAS / subscriptions / DRM | VasServiceInterface (11), DrmTokenApiService | ~12 |
| Recharge / payment / AutoPay / bKash | RechargeApiInterface (3), AutoPayApiInterface (6), BkashApiService (4, bKash host) | 13 |
| Flexiplan / catalog / offers | FlexiplanInterface, CatalogApiInterface, PlanInterface, OfferInterface, PromotionInterface | ~15 |
| Cards / home / dynamic pages | CardsInterface (via @Url), InfiniteCardsInterface, DynamicPageInterface, DynamicPageV2Api, GenericSBApiService, BannerInterface, DialogApiService | ~15 |
| E-Bill | EBillInterface (8) | 8 |
| Content: news / sports / weather / islamiyat | NewsInterface, CricketInterface, ScoreInterface, LiveScoreApiService, WeatherInterface, BplInterface, IslamiyatInterface, SettingsGetApiService | ~15 |
| Partner / prime / referral / misc | PartnerInterface, PrimeApiService, ReferEarnInterface, PreToPostInterface, MeApiRepository-driven AccountInterface | ~12 |
| Remaining interfaces (settings, notifications, support, games, etc.) | see Appendix A | rest |

Full per-interface tables are in **Appendix A**; dynamic-URL services in **§7.2**.

### 7.2 Dynamic-URL (`@Url`) endpoints — 35

These take a full URL at runtime (server-configured hosts/paths, e.g. card feeds and `UsageHistoryMenu.endpoint` values), from `endpoints_url.txt`:

- **Cards:** `CardsInterface` — `getHomeCards`, `getInfiniteCards`, `getExploreCards`, `getCardsById`, `fetchChildCardsByParentId` (all GET with `@Query offset/limit/categories` + `@HeaderMap`), `updateSocialCount`, `updateNewsSocialCount` (PATCH); `InfiniteCardsInterface` (2 GET).
- **Content:** `CricketInterface`, `ScoreInterface`, `WeatherInterface`, `BplInterface` (`getData` GET / `sendData` POST `@Body`), `IslamiyatInterface`, `LiveScoreApiService` (3), `NewsInterface.getNews`.
- **Auth:** `AuthInterface.getCode`, `AuthInterface.getMsisdn` (§4).
- **Guest/public:** `BannerInterface.getGuestBanners`, `FlexiplanInterface.getGuestFlexiplan`, `PromotionInterface.getPromotionsForGuest`, `GenericSBApiService.getGenericSBContent`, `DialogApiService.fetchTncContent`, `DynamicPageV2Api.getData`.
- **Partner/pre-post:** `PartnerInterface` (3 token POSTs), `PreToPostInterface` (4).

---

## 8. Third-party SDKs and their hosts

Firebase (FCM, Analytics, Crashlytics, Remote Config — project `40481742059`), Google Tag Manager (container `GTM-P4Q3WFM`, `assets/GTM-P4Q3WFM.json`), Adjust (referrer receiver exported), Netcore/Smartech (`mygp-netcore://` scheme), REVE Chat (`static.revechat.com`), Hansel, Chucker, **Zoloz / Alipay+ biometrics** (`channel.config`: `channel_id=alipay_plus`; `hummer_service.json` → `com.zoloz.builder.service.WebServiceProxy`; Toyger face liveness, `libtoyger.so`, `assets/toyger.face.dat`), Deen Islamic SDK (own content/payment hosts, §3), bKash IMS (`api.ims.bka.sh`), OnMobile RBT SDK, Facebook SDK strings, Widevine DRM. Feature flags in `assets/AppFeatures_Config.xml` include `SecureAuthenticationFlow=true` and `isDummyPurchaseEnabled=true`; `assets/purchase_history.json` is 2016 dummy sample data, not real API output.

## 9. Obfuscation state

Mixed R8: **the API layer is essentially unobfuscated** — Retrofit interfaces, DTOs, repositories and feature packages keep clean names (`com.portonics.mygp.api.*`, `com.portonics.features.usagehistory.domain.*`), and Kotlin metadata restores most remaining names. R8-renamed: DI modules and interceptors (packages `T8`, `U8`), the legacy `Api` god-class (single-letter methods), use-case/viewmodel *file* names in the history module (real names recoverable from dex descriptors, as done in §2), and assorted UI classes (`C4795R` etc.).

## 10. Not confirmable statically — needs live capture

1. Exact JSON bodies of the `@Body Map<String,String>` / JsonObject calls (OTP verify `POST v2/otp-login`, `POST v2/code`, ConnectID `get-token`, `auth/link/token`) — key names are built at runtime.
2. The concrete values the server returns for `UsageHistoryMenu.endpoint` and whether history sub-screens actually fetch them via the `@Url` services.
3. Whether `GET v2/usage_history` is ever called with runtime-added query parameters (interceptors don't add any; the Retrofit declaration has none — a capture would settle it definitively).
4. The caller and parameters of the hardcoded `itemized-bill` and `x/call_history/auth` URLs, and which endpoint feeds `RechargeHistoryResponse`.
5. The on-disk persistence backing `Api.f49235c` / `Application.subscriber.auth` (SharedPreferences vs DataStore file name and whether tokens are encrypted at rest — no EncryptedSharedPreferences usage was found in decompiled app code).
6. Live values of the identity headers (`User-Agent` composition, `X-REFERENCE-ID` generation) and whether the gateway (`apigw`) token endpoint is used at runtime vs. the legacy `refresh-token` path.
7. Anything behind the ~33% of classes jadx did not reach (mostly obfuscated UI/library classes; the API-layer packages were fully covered, and dex string/descriptor analysis was used to cross-check for missed endpoints — the hardcoded-URL list in §3 comes from that sweep).

---

## Appendix A — all literal-path Retrofit endpoints (167, by interface)


#### CashbackApiInterface.java — com/mygp/data/cashback/remote/CashbackApiInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `catalog-revamp/api/v1/personalized-cashback/{msisdn}` |  |

#### CatalogApiInterface.java — com/mygp/data/catalog/remote/CatalogApiInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v3/catalogs` | @Header(Cache-Control)<br>@Query(bs_user)<br>@Query(service_class)<br>@Query(exclude_attributes)<br>@Query(hash)<br>@Query(offer_id)<br>@Query(with_personalized_bonus) |
| GET | `{baseUrl}/mygp/v3/catalogs` |  |

#### CmpOffersApiInterface.java — com/mygp/data/cmp/remote/CmpOffersApiInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v2/cmp-offers` | @Header(Cache-Control)<br>→ CmpOffersResponse> |

#### FnfApiInterface.java — com/mygp/data/fnf/remote/FnfApiInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `/mygpapi/fnf-list` | → GetFnfListResponse> |

#### ForeignApiService.java — com/mygp/foreignflag/data/ForeignApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `/mygpapi/balance` | @Query(hash)<br>→ BalanceDto> |
| GET | `/mygpapi/v1/customers/status` | @Query(hash)<br>@Query(foreign_flag_enabled)<br>→ CustomerStatusDto> |

#### ForeignPostApiService.java — com/mygp/foreignflag/data/ForeignPostApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| POST | `/mygpapi/v1/customers/sim-validity/documents` | @Part(document_type)<br>@Part(valid_till) |

#### LanguageManagerApiService.java — com/mygp/languagemanager/core/network/LanguageManagerApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/lang` | @Query(feature)<br>→ ResponseBody> |

#### UsageHistoryApiService.java — com/portonics/features/usagehistory/domain/api/UsageHistoryApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v2/usage_history` | → UsageHistoryResponse> |
| GET | `services/v1/vas/get-subscription-details` | → VasServicesResponse> |

#### AuthInterface.java — com/portonics/mygp/api/AuthInterface.java (8)

| Method | Path | Params / notes |
|---|---|---|
| POST | `auth/link/token` | @Body<br>→ Auth> |
| GET | `v2/otp-login` | @Query(msisdn)<br>→ OtpResponse> |
| POST | `v2/oauth/connectid/get-token/android` | @Body<br>→ Auth> |
| POST | `v2/oauth/connectid/get-token/android` | @Body |
| GET | `logout` | @Header(Authorization) |
| GET | `logout-from-all-device` | @Header(Authorization) |
| POST | `v2/code` | @Body<br>→ Auth> |
| POST | `v2/otp-login` | @Body<br>→ Auth> |

#### BalanceInterface.java — com/portonics/mygp/api/BalanceInterface.java (7)

| Method | Path | Params / notes |
|---|---|---|
| GET | `balance` | → Balance> |
| GET | `balance-status` | @Query(is_bs)<br>→ BalanceStatusResponse> |
| GET | `current-usage` | → Usage> |
| GET | `emergency-balance` | → EmergencyBalance> |
| POST | `internet-renew` | @Body<br>→ PackRenewResponse> |
| POST | `emergency-balance` | @Body |
| POST | `v1/retailer-commission` | @Body<br>→ SubmitRetailerCodeResponse> |

#### BannerInterface.java — com/portonics/mygp/api/BannerInterface.java (4)

| Method | Path | Params / notes |
|---|---|---|
| PATCH | `delete-account-attribute` | @Body<br>→ DeleteBannerResponse> |
| GET | `banners-by-keyword/{keyword}` |  |
| GET | `other-operator/banners-by-keyword/{keyword}` |  |
| PATCH | `update-account-attribute` | @Body<br>→ UpdateBannerResponse> |

#### BiometricService.java — com/portonics/mygp/api/BiometricService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/customers/get-id-document` | → BiometricDocType> |
| POST | `v1/customers/biometric-msisdn` | @Field(msisdn)<br>@Field(lastFourDigitId)<br>→ SimList> |

#### BioscopeInterface.java — com/portonics/mygp/api/BioscopeInterface.java (3)

| Method | Path | Params / notes |
|---|---|---|
| GET | `bioscope/category/{category}` |  |
| GET | `bioscope/content/{bongo_id}/{type}/{slug}` |  |
| PUT | `bioscope/notify` | @Header(Content-Type)<br>@Header(Token)<br>@Header(UUID)<br>@Body |

#### DeviceCampaignInterface.java — com/portonics/mygp/api/DeviceCampaignInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `catalogs/v1/cmp/get-device-offers` | → DeviceCampaignPackItem> |

#### DrmTokenApiService.java — com/portonics/mygp/api/DrmTokenApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| POST | `services/v1/drm/{partner}/get-token` |  |

#### DynamicPageInterface.java — com/portonics/mygp/api/DynamicPageInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `pages/{slug}` |  |
| GET | `other-operator/pages/{slug}` |  |

#### EBillInterface.java — com/portonics/mygp/api/EBillInterface.java (8)

| Method | Path | Params / notes |
|---|---|---|
| DELETE | `customers/deactivate-ebill` | → EBillStatus> |
| GET | `customers/get-ebill-info` | → EBillStatus> |
| GET | `tps/v2/location` | → EBillLocation> |
| GET | `customer/ebill-address` | → EBillAddressStatus> |
| GET | `v1/customers/{msisdn}/query-customer-type` |  |
| POST | `customers/generate-ebill-otp` | @Body<br>→ EBillStatus> |
| POST | `customer/ebill-address` | @Body<br>→ EBillAddressSubmit> |
| PUT | `customers/activate-ebill` | @Body<br>→ EBillStatus> |

#### FlexiplanInterface.java — com/portonics/mygp/api/FlexiplanInterface.java (3)

| Method | Path | Params / notes |
|---|---|---|
| GET | `catalogs/v2/flexiplans` | @Query(hash)<br>@Query(offer_id)<br>→ FlexiPlan> |
| GET | `flexiplan/api/v2/get_plan_list/chunk` | @Query(voice)<br>@Query(data)<br>@Query(4g)<br>@Query(bioscope)<br>@Query(sms)<br>@Query(validity)<br>@Query(offer_id) |
| POST | `v2/flexiplan/purchase` | @Body<br>→ ApiResult> |

#### GamificationInterface.java — com/portonics/mygp/api/GamificationInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/gamification/challenges` | → GamificationResponse> |

#### GenericSBApiService.java — com/portonics/mygp/api/GenericSBApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/sbcontents/get-content-by-id` | @Query(partner)<br>@Query(category)<br>@Query(content_id)<br>→ SpecificSbContentResponse> |
| GET | `v1/sbcontents/get-content-by-id` | @Query(partner)<br>@Query(streaming_url)<br>→ SpecificSbContentResponse> |

#### GiftPackInterface.java — com/portonics/mygp/api/GiftPackInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/customers/gifts` | → ReceiverGiftsResponse> |
| GET | `gift-cards` | @Query(offset)<br>@Query(limit)<br>→ PackGiftingCardResponse> |

#### LiveScoreApiService.java — com/portonics/mygp/api/LiveScoreApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `sports/v2/{sportsType}/fixtures` |  |

#### LoginGamificationInterface.java — com/portonics/mygp/api/LoginGamificationInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v2/gamification/daily-login/claim` | @Body<br>→ PostResult> |
| GET | `v2/gamification/daily-login` | → DailyLoginStreakInfo> |

#### MultiLoginInterface.java — com/portonics/mygp/api/MultiLoginInterface.java (6)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v2/account-links/{request_id}` |  |
| GET | `v2/account-links/{request_id}` |  |
| PATCH | `v2/account-links/{request_id}` |  |
| DELETE | `v2/account-links/remove-child/{child_msisdn}` |  |
| DELETE | `v2/account-links/remove-parent/{parent_msisdn}` |  |
| POST | `v2/account-links` | @Body<br>→ MultiLoginResponse> |

#### MyPlanAutoRenewalInterface.java — com/portonics/mygp/api/MyPlanAutoRenewalInterface.java (3)

| Method | Path | Params / notes |
|---|---|---|
| GET | `get-myplan-info` |  |
| POST | `v1/services/customers/{msisdn}/myPlanOptOut` |  |
| POST | `v1/services/customers/{msisdn}/setMyPlanAutoRenewStatus` |  |

#### NetworkComplainInterface.java — com/portonics/mygp/api/NetworkComplainInterface.java (4)

| Method | Path | Params / notes |
|---|---|---|
| GET | `common/v1/network-complain-feedbacks/{id}` |  |
| GET | `common/v1/network-complain-feedbacks` | → NetworkFeedbacks> |
| GET | `common/v1/network-complain-questionnaires` | → NetworkQuestionnaire> |
| POST | `common/v1/network-complain-feedbacks` | @Body<br>→ PostResult> |

#### NewsInterface.java — com/portonics/mygp/api/NewsInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `tps/v3/news` | @Query(topic)<br>@Query(source)<br>@Query(offset)<br>@Query(limit)<br>→ UniversalNews> |
| GET | `tps/v3/news/discover` | → UniversalNews> |

#### PartnerInterface.java — com/portonics/mygp/api/PartnerInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `tps/shemaroome/contents` | → PartnerServiceContentData> |

#### PaymentHistoryInterface.java — com/portonics/mygp/api/PaymentHistoryInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `orders/v1/bill-payments` | → PaymentHistory> |

#### PaymentMethodBindingApiInterface.java — com/portonics/mygp/api/PaymentMethodBindingApiInterface.java (3)

| Method | Path | Params / notes |
|---|---|---|
| POST | `payment-gateway/bind/{paymentMethodId}` |  |
| GET | `v2/payment-methods` | → PaymentMethodsResponse> |
| POST | `payment-gateway/unbind/{paymentMethodId}` |  |

#### PromotionInterface.java — com/portonics/mygp/api/PromotionInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v2/vouchers` | → PromotionOffer> |
| POST | `v2/voucher` | @Body<br>→ PromotionRedeem> |

#### ReferEarnInterface.java — com/portonics/mygp/api/ReferEarnInterface.java (4)

| Method | Path | Params / notes |
|---|---|---|
| PUT | `rne/v2/accept` | @Body<br>→ ReferralAccept> |
| GET | `rne/v2/get-history` | @Query(page)<br>@Query(limit)<br>→ ReferralModelBase> |
| POST | `rne/v2/invite` | @Body<br>→ ReferralInviteResponse> |
| GET | `rne/v2/profile` | → ReferralModelBase> |

#### ReferralInterface.java — com/portonics/mygp/api/ReferralInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `referral-service` |  |

#### ResetPinPostApiService.java — com/portonics/mygp/api/ResetPinPostApiService.java (3)

| Method | Path | Params / notes |
|---|---|---|
| POST | `/mygpapi/balance-transfer/reset-pin/initiate` | → PinResetInitiateResponse> |
| POST | `/mygpapi/balance-transfer/reset-pin/otp-verify` | @Body<br>→ PinResetOtpVerificationResponse> |
| POST | `/mygpapi/balance-transfer/reset-pin` | @Body<br>→ PinResetResponse> |

#### SettingsGetApiService.java — com/portonics/mygp/api/SettingsGetApiService.java (3)

| Method | Path | Params / notes |
|---|---|---|
| POST | `/mygpapi/tps/v1/news/breaking-news-topic` | @Body<br>→ NewsTopicSubscribeResponse> |
| GET | `/mygpapi/tps/v1/news/breaking-news-topic` | → BreakingNewsTopicsResponse> |
| GET | `/mygpapi/v1/customer/personalized/app-settings` | → AppSettingsResponse> |

#### SettingsPostApiService.java — com/portonics/mygp/api/SettingsPostApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| POST | `/mygpapi/v1/customer/personalized/app-settings/dnd` | @Body<br>→ DNDStatusResponse> |

#### SmsPreferenceInterface.java — com/portonics/mygp/api/SmsPreferenceInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `customers/v1/sms-preference/current` | → SmsReference> |
| POST | `services/v1/sms-preference/set` | @Body<br>→ PostResult> |

#### UniversalInterface.java — com/portonics/mygp/api/UniversalInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `tps/v2/news` | → UniversalNews> |

#### VasServiceInterface.java — com/portonics/mygp/api/VasServiceInterface.java (11)

| Method | Path | Params / notes |
|---|---|---|
| GET | `services/v1/vas/categories/appcity` | → VasCategoryResponse> |
| GET | `services/v1/vas/services/appcity` | @Query(categoryId)<br>→ VasServicesResponse> |
| GET | `mca` |  |
| GET | `services/v1/vas/get-subscription-details` | → VasServicesResponse> |
| GET | `catalogs/services/v1/vas/get-categories` | → VasCategoryResponse> |
| GET | `services/v1/vas/get-history` | → VasHistoryResponse> |
| GET | `catalogs/services/v1/vas/get-services` | @Query(category_id)<br>→ VasServicesResponse> |
| GET | `wt/status` |  |
| POST | `mca` | @Body |
| POST | `services/v1/vas/set-status` | @Body<br>→ VasSetStatusResponse> |
| POST | `services/v1/vas/set-status` | @Body<br>→ VasSetStatusResponse> |

#### WhatsNewApi.java — com/portonics/mygp/api/WhatsNewApi.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/whats_new/{version}` |  |

#### Zee5Interface.java — com/portonics/mygp/api/Zee5Interface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v2/zee5/tokens` | @Body<br>→ Zee5Token> |
| GET | `v2/zee5/contents` | @Query(hash)<br>→ Zee5Catalog> |

#### AccountInterface.java — com/portonics/mygp/api/apicallermodule/AccountInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `me` | @Query(hash)<br>@HeaderMap<br>→ Me> |

#### GrossOfferInterface.java — com/portonics/mygp/api/apicallermodule/GrossOfferInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `ga-offer-details` | → GAOffersDetail> |

#### Covid19Api.java — com/portonics/mygp/covid19/Covid19Api.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `corona/is-eligible` | → j> |
| POST | `corona/track-location` | @Body<br>→ ApiResult> |

#### BlockSimInterface.java — com/portonics/mygp/data/BlockSimInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v1/lostsim/post-document` | @Body<br>→ BlockSimResponse> |
| GET | `v1/lostsim/get-document` | @Query(bPartyMsisdn)<br>→ DocType> |

#### GpStarApi.java — com/portonics/mygp/data/GpStarApi.java (5)

| Method | Path | Params / notes |
|---|---|---|
| GET | `loyalty/balance` | @Header(Cache-Control)<br>→ GpStarLoyaltyStatus> |
| GET | `v2/star/offers/{starId}` |  |
| GET | `v3/star/offers/{starId}` |  |
| GET | `star/target-query/{starId}` |  |
| POST | `star/offer` | @Body<br>→ ApiResult> |

#### QrPackInterface.java — com/portonics/mygp/data/QrPackInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| POST | `internet-activate/_qr` | @Body |

#### EkycService.java — com/portonics/mygp/feature/bkashsignup/bkashsdk/api/EkycService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| POST | `api/partner/GP_CUSTOMER/initialize` | @Body<br>→ EkycInitResponse> |

#### DynamicPageInterface.java — com/portonics/mygp/feature/dynamicpage/api/DynamicPageInterface.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `pages/{slug}` |  |
| GET | `other-operator/pages/{slug}` |  |

#### PrimeApiService.java — com/portonics/mygp/feature/prime/data/PrimeApiService.java (3)

| Method | Path | Params / notes |
|---|---|---|
| GET | `tps/location/districts` | → District> |
| GET | `v2/migration/eligible/pre2post` | → MigrationEligibilityResponse> |
| GET | `/mygpapi/v1/prime/{category}` |  |

#### PrimePostApiService.java — com/portonics/mygp/feature/prime/data/PrimePostApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| POST | `migrations/{serviceClass}` |  |
| POST | `migration/pre2post` | @Body<br>→ CommonStatus> |

#### ComplainApiService.java — com/portonics/mygp/feature/stscomplain/domain/api/ComplainApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/sts-complain` | → ComplainResponse> |

#### NotificationApiService.java — com/portonics/mygp/ui/NotificationApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `/notifications` | → NotificationResult> |

#### AccountApiService.java — com/portonics/mygp/ui/account/AccountApiService.java (5)

| Method | Path | Params / notes |
|---|---|---|
| GET | `/mygpapi/v1/my-accounts` | → AccountResponse> |
| GET | `/mygpapi/v1/my-accounts` | → AccountResponse> |
| GET | `/mygpapi/v1/my-accounts` | @Query(page)<br>→ AccountResponse> |
| GET | `/mygpapi/v1/my-accounts` | @Query(page)<br>→ AccountResponse> |
| GET | `/mygpapi/sim-status` | → SimStatusResponse> |

#### AutoPayApiInterface.java — com/portonics/mygp/ui/auto_pay/api/AutoPayApiInterface.java (6)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v1/auto-payment/pay` | @Body<br>→ BaseResponse<AutoPayResponse>> |
| DELETE | `v1/auto-payment/{id}/cancel` |  |
| GET | `v1/auto-payment/subscription-list` | → BaseResponse<AutoPaySubscriptionListResponse>> |
| PUT | `v1/auto-payment/{id}/update` |  |
| GET | `v1/auto-payment/recent-recharge-numbers-list` | → BaseResponse<List<String>>> |
| POST | `v1/msisdn-validator/validate` | @Body<br>→ BaseResponse<MsisdnStatus>> |

#### BkashApiService.java — com/portonics/mygp/ui/bkash_sign_up/data/api/BkashApiService.java (4)

| Method | Path | Params / notes |
|---|---|---|
| GET | `api/auth/appStatus` | → StatusResponse> |
| POST | `api/partner/GP_CUSTOMER/otp/send` | @Header(deviceFingerprint)<br>@Body<br>→ Void> |
| POST | `api/partner/GP_CUSTOMER/otp/sendUnsigned` | @Header(deviceFingerprint)<br>@Body<br>→ Void> |
| POST | `api/partner/GP_CUSTOMER/otp/verify` | @Header(deviceFingerprint)<br>@Body<br>→ VerifyOtpResponse> |

#### ChurnBackOfferApiService.java — com/portonics/mygp/ui/churnBackOffers/domain/ChurnBackOfferApiService.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v2/cmp-offers?churn_user_offers=1` | @Query(filter_msisdn)<br>→ ChurnBackOffer> |

#### DynamicPageV2Api.java — com/portonics/mygp/ui/dynamicPageV2/data/DynamicPageV2Api.java (1)

| Method | Path | Params / notes |
|---|---|---|
| GET | `feature-pages/{featureName}` |  |

#### LoggedInDevicesApiService.java — com/portonics/mygp/ui/logged_in_devices/domain/api/LoggedInDevicesApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `/mygpapi/v2/get-logged-in-devices` | → DeviceListResponse> |
| POST | `/mygpapi/v2/logout-from-other-device` | @Body<br>→ LogoutApiResponse> |

#### MySimsApiService.java — com/portonics/mygp/ui/my_sims/data/remote/MySimsApiService.java (3)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v2/customers/recycled-sim-status` | @Field(biometric_msisdn)<br>→ SimRecyleStatusResponse> |
| POST | `v2/customers/biometric-msisdn` | @Field(last_four_digit_id)<br>→ SimListByBiometricResponse> |
| POST | `v2/customers/recycled-sim-reconnection-order` | @Field(biometric_msisdn)<br>@Field(id_type)<br>@Field(id_number)<br>@Field(nid_dob) |

#### ProfileApiService.java — com/portonics/mygp/ui/profile/data/network/ProfileApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `profile` | @Query(bs_user)<br>@Query(service_class)<br>→ Profile> |
| POST | `profile` | @Body<br>→ Profile> |

#### RechargeApiInterface.java — com/portonics/mygp/ui/recharge/data/remote/RechargeApiInterface.java (3)

| Method | Path | Params / notes |
|---|---|---|
| POST | `recharge` | @Header(X-Analytics-ID)<br>@Body<br>@QueryMap<br>→ RechargeResult> |
| POST | `recharge-and-activate` | @Header(X-Analytics-ID)<br>@Body<br>@QueryMap<br>→ RechargeAndActivateResponse> |
| POST | `payment-gateway/payment` | @Header(X-Analytics-ID)<br>@Body<br>→ MakePaymentResponse> |

#### SearchApiService.java — com/portonics/mygp/ui/search/domain/api/SearchApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| GET | `{baseUrl}v1/search` |  |
| GET | `{baseUrl}v1/search/suggestion` |  |

#### QuickShortcutInterface.java — com/portonics/mygp/ui/services/quick_shortcut/domain/api/QuickShortcutInterface.java (1)

| Method | Path | Params / notes |
|---|---|---|
| PATCH | `v1/account-attribute` | @Body<br>→ AccountAttributeResponse> |

#### SubscriptionApiService.java — com/portonics/mygp/ui/subscription_manager/data/remote/SubscriptionApiService.java (4)

| Method | Path | Params / notes |
|---|---|---|
| GET | `v1/partners/non-gp/subscription-list` | → SubscriptionListResponse> |
| GET | `v1/partners/subscription/addon-list` | @Query(segmentCode)<br>→ SubscriptionAddonListResponse> |
| GET | `v1/partners/subscription-list` | @Query(segmentCode)<br>→ SubscriptionListResponse> |
| GET | `v1/partners/subscription/status` | → SubscriptionStatusResponse> |

#### SubscriptionPostApiService.java — com/portonics/mygp/ui/subscription_manager/data/remote/SubscriptionPostApiService.java (2)

| Method | Path | Params / notes |
|---|---|---|
| POST | `v1/partners/non-gp/subscription-purchase` | @Body<br>→ SubscriptionPurchaseResponse> |
| POST | `v1/partners/subscription-purchase` | @Body<br>→ SubscriptionPurchaseResponse> |
