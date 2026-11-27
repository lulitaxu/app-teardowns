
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