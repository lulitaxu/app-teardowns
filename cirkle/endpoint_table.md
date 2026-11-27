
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
