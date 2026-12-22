# Flutter Tenjin Plugin

[![Pub Version](https://img.shields.io/pub/v/tenjin_sdk?color=blue)](https://pub.dev/packages/tenjin_plugin)

# Summary

The Tenjin Flutter Plugin allows users to track events and installs in their iOS/Android apps. To learn more about Tenjin and our product offering, please visit https://www.tenjin.com.

# Table of contents

- [Integrate with an AI assistant (LLM)](#integrate-with-an-ai-assistant-llm)
- [Plugin Integration](#plugin-integration)
  - [iOS: Swift Package Manager](#ios-swift-package-manager)
  - [Android ProGuard Settings:](#android-proguard-settings)
  - [Notes:](#notes)
  - [Android App Store](#android-app-store)
- [Usage](#usage)
  - [Initialization](#initialization)
  - [Google Ads On-Device Conversion Measurement (ICM / ODM)](#google-ads-on-device-conversion-measurement-icm--odm)
- [GDPR compliance](#gdpr-compliance)
  - [SetGoogleDMAParameters](#setgoogledmaparameters)
  - [Purchase Event](#purchase-event)
  - [Subscription Tracking](#subscription-tracking)
  - [Custom Event](#custom-event)
  - [LiveOps Campaigns](#liveops-campaigns)
  - [App Subversion parameter for A/B Testing (requires DataVault)](#app-subversion-parameter-for-ab-testing-requires-datavault)
- [Other methods available](#other-methods-available)
  - [Re-engagement Deeplinks](#re-engagement-deeplinks)
  - [Customer User ID](#customer-user-id)
  - [GetAnalyticsInstallationId](#getanalyticsinstallationid)
  - [Retry/cache events and IAP](#retrycache-events-and-iap)
  - [User Profile - LiveOps Metrics](#user-profile---liveops-metrics)
    - [Automatic Tracking](#automatic-tracking)
    - [Retrieving User Profile Data](#retrieving-user-profile-data)
    - [Reset Profile](#reset-profile)
  - [Impression Level Revenue Data (ILRD)](#impression-level-revenue-data-ilrd)
    - [Custom mediation](#custom-mediation)
- [Support](#support)

## Integrate with an AI assistant (LLM)

You can integrate the Tenjin Flutter SDK with the help of an AI assistant (Claude, Cursor, GitHub Copilot, etc.). Paste the following prompt into your assistant of choice:

```
Add Tenjin SDK to my project using: https://raw.githubusercontent.com/tenjin/sdk-llm-guides/main/guides/flutter/llm-guide.md
```

The guide walks the assistant through the complete integration. For more details, see the [Tenjin SDK Guides for LLMs](https://github.com/tenjin/sdk-llm-guides).

## Plugin Integration

1. Add the dependency to the `pubspec.yaml` file in your project:

```yaml
dependencies:
  tenjin_plugin: '^1.0.0'
```

2. Install the plugin by running the command below in the terminal, in your project's root directory:

```
$ flutter pub get
```

### iOS: Swift Package Manager

On iOS, the plugin supports both Swift Package Manager (SPM) and CocoaPods. Flutter picks the right one for your project, so there is nothing to configure.

Using SPM requires Flutter 3.44 or later, the first version where SPM is on by default. On older Flutter versions the plugin installs through CocoaPods, which is the default there. If you turned SPM on manually with an older Flutter, either upgrade Flutter or turn SPM off with `flutter config --no-enable-swift-package-manager`.

### Android ProGuard Settings:
```java
-keep class com.tenjin.** { *; }
-keep public class com.google.android.gms.ads.identifier.** { *; }
-keep public class com.google.android.gms.common.** { *; }
-keep public class com.android.installreferrer.** { *; }
-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}
-keepattributes *Annotation*
```

### Notes:
On iOS:
For AppTrackingTransparency, be sure to update your project `.plist` file and add `NSUserTrackingUsageDescription` along with the text message you want to display to users. This library is only available in iOS 14.0+. For further information on this, you can check our [iOS documentation](https://github.com/tenjin/tenjin-ios-sdk#-skadnetwork-and-ios-15-advertiser-postbacks)
  
On Android:
The plugin already bundles the required Google Play Services libraries — [Install Referrer](https://developer.android.com/google/play/installreferrer/library.html), [Advertising ID](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient), and [App Set ID](https://developer.android.com/training/articles/app-set-id) — as transitive dependencies, so you do not need to add them to your app's `build.gradle`.

Manifest requirements:
```xml
<manifest>
  ...
  <uses-permission android:name="android.permission.INTERNET"></uses-permission>
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"></uses-permission>
  <!-- Required to retrieve the GAID for Android 13 (API level 33) and above -->
  <uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
  ...
</manifest>
```

### Android App Store

Tell the SDK which store the app is distributed through by adding this `meta-data` inside the `<application>` element of your `AndroidManifest.xml`. The value is `googleplay`, `amazon` or `other`:

```xml
<manifest>
  <application>
    ...
    <meta-data
        android:name="TENJIN_APP_STORE"
        android:value="googleplay" />
  </application>
</manifest>
```

Without it, the app store is `unspecified`, and the Android SDK logs `Unable to load app store type from manifest: No enum constant com.tenjin.android.TenjinSDK.AppStoreType.` at startup. That message is harmless: the SDK carries on with `unspecified`. For apps on other Android stores, see the [Android SDK documentation](https://github.com/tenjin/tenjin-android-sdk#other-android-store).

## Usage

### Initialization

Get your `SDK_KEY` from your app's page in the [Tenjin dashboard.](https://dashboard.tenjin.com/dashboard/apps/)

**Note:** The `SDK_KEY` is unique per app. Each Tenjin app corresponds to a single platform, so an app published to both Android and iOS has two separate apps in Tenjin — and therefore two different `SDK_KEY` values. When your Flutter codebase targets both platforms, select the correct key at runtime:

```dart
import 'dart:io' show Platform;

final sdkKey = Platform.isAndroid
    ? '<ANDROID-SDK-KEY>'
    : '<IOS-SDK-KEY>';

TenjinSDK.instance.initialize(sdkKey: sdkKey);
```

**Note:** The `init(apiKey:)` method is deprecated. Use `initialize(sdkKey:)` instead.

You can verify if the integration is working through our [Live Test Device Data Tool](https://www.tenjin.com/dashboard/sdk_diagnostics). Add your `advertising_id` or `IDFA/GAID` to the list of test devices. You can find this under Support -> [Test Devices](https://www.tenjin.com/dashboard/debug_app_users).  Go to the [SDK Live page](https://www.tenjin.com/dashboard/sdk_diagnostics) and send a test events from your app.  You should see a live event come in:
![](https://s3.amazonaws.com/tenjin-instructions/sdk_live_purchase_events.png)



### Google Ads On-Device Conversion Measurement (ICM / ODM)

> [!NOTE]
> iOS only. Only needed if you run Google Ads campaigns for your iOS app.

The Tenjin iOS SDK collects Google's on-device conversion data automatically when Google's `GoogleAdsOnDeviceConversion` SDK is in your app. There is no Dart method to call.

1. Add Google's `GoogleAdsOnDeviceConversion` SDK to your iOS app:

    - **CocoaPods:** in `ios/Podfile`, inside the `target 'Runner' do` block, add the pod, then run `cd ios && pod install`:

        ```ruby
        pod 'GoogleAdsOnDeviceConversion'
        ```

    - **Swift Package Manager:** open `ios/Runner.xcworkspace` in Xcode, choose **File > Add Package Dependencies…**, enter `https://github.com/googleads/google-ads-on-device-conversion-ios-sdk`, and add the `GoogleAdsOnDeviceConversion` library to the `Runner` target.

    If your app uses `firebase_analytics`, it already includes `GoogleAdsOnDeviceConversion` (check `ios/Podfile.lock`, or **Package Dependencies** in Xcode with SPM): don't add it again.

2. Google's SDK needs a moment after Tenjin is initialized to produce its data. On iOS, call the first `connect()` at least 3 seconds after `initialize`:

    ```dart
    TenjinSDK.instance.initialize(sdkKey: sdkKey);

    if (Platform.isIOS) {
      await Future.delayed(const Duration(seconds: 3));
    }

    TenjinSDK.instance.connect();
    ```

    If you call `connect()` after the ATT prompt, make sure that call also happens at least 3 seconds after initialization. Later `connect()` calls need no delay.

## GDPR compliance

As part of GDPR compliance, with Tenjin's SDK you can opt-in, opt-out devices/users, or select which specific device-related params to opt-in or opt-out.  `OptOut()` will not send any API requests to Tenjin and we will not process any events.

```dart
TenjinSDK.instance.initialize(sdkKey: '<SDK-KEY>');

bool userOptIn = checkOptInValue();

if (userOptIn) {
    TenjinSDK.instance.optIn();
} else {
    TenjinSDK.instance.optOut();
}

TenjinSDK.instance.connect();
```

To opt-in/opt-out specific device-related parameters, you can use the `OptInParams()` or `OptOutParams()`.  `OptInParams()` will only send device-related parameters that are specified.  `OptOutParams()` will send all device-related parameters except ones that are specified.  **Please note that we require at least `ip_address`, `advertising_id`, `developer_device_id`, `limit_ad_tracking`, `referrer` (Android), and `iad` (iOS) to properly track devices in Tenjin's system. If you plan on using Google, you will also need to add: `platform`, `os_version`, `locale`, `device_model`, and `build_id`.**

If you want to only get specific device-related parameters, use `OptInParams()`. In example below, we will only these device-related parameters: `ip_address`, `advertising_id`, `developer_device_id`, `limit_ad_tracking`, `referrer`, and `iad`:

```dart
TenjinSDK.instance.initialize(sdkKey: '<SDK-KEY>');

List<String> optInParams = {"ip_address", "advertising_id", "developer_device_id", "limit_ad_tracking", "referrer", "iad"};
TenjinSDK.instance.optInParams(optInParams);

TenjinSDK.instance.connect();
```

If you want to send ALL parameters except specfic device-related parameters, use `OptOutParams()`.  In example below, we will send ALL device-related parameters except:


```dart
TenjinSDK.instance.initialize(sdkKey: '<SDK-KEY>');

List<String> optOutParams = {"locale", "timezone", "build_id"};
TenjinSDK.instance.optOutParams(optOutParams);

TenjinSDK.instance.connect();
```

### SetGoogleDMAParameters
If you already have a CMP integrated, Google DMA parameters will be automatically collected by the Tenjin SDK. There’s nothing to implement in the Tenjin SDK if you have a CMP integrated.
If you want to override your CMP, or simply want to build your own consent mechanisms, you can use the following:

```dart
TenjinSDK.instance.setGoogleDMAParameters(adPersonalization, adUserData);
```

To explicitly manage the collection of Google DMA parameters, you have the flexibility to opt in or opt out at any time. While the default setting is to opt in, you can easily adjust your preferences using the OptInGoogleDMA or OptOutGoogleDMA methods, ensuring full control over your data privacy settings:

```dart
TenjinSDK.instance.optOutGoogleDMA();
TenjinSDK.instance.optInGoogleDMA();
```

#### Device-Related Parameters

| Param  | Description | Reference |
| ------------- | ------------- | ------------- |
| ip_address  | IP Address | |
| advertising_id  | Device Advertising ID | [Android](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.html#getAdvertisingIdInfo(android.content.Context)) |
| limit_ad_tracking  | limit ad tracking enabled | [Android](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info.html#isLimitAdTrackingEnabled()) |
| platform | platform| Android |
| referrer | Google Play Install Referrer | [Android](https://developer.android.com/google/play/installreferrer/index.html) |
| os_version | operating system version | [Android](https://developer.android.com/reference/android/os/Build.VERSION.html#SDK_INT) |
| device | device name | [Android](https://developer.android.com/reference/android/os/Build.html#DEVICE) |
| device_manufacturer | device manufactuer | [Android](https://developer.android.com/reference/android/os/Build.html#MANUFACTURER) |
| device_model | device model | [Android](https://developer.android.com/reference/android/os/Build.html#MODEL) |
| device_brand | device brand | [Android](https://developer.android.com/reference/android/os/Build.html#BRAND) |
| device_product | device product | [Android](https://developer.android.com/reference/android/os/Build.html#PRODUCT) |
| carrier | phone carrier | [Android](https://developer.android.com/reference/android/telephony/TelephonyManager.html#getSimOperatorName()) |
| connection_type | cellular or wifi | [Android](https://developer.android.com/reference/android/net/ConnectivityManager.html#getActiveNetworkInfo()) |
| screen_width | device screen width | [Android](https://developer.android.com/reference/android/util/DisplayMetrics.html#widthPixels) |
| screen_height | device screen height | [Android](https://developer.android.com/reference/android/util/DisplayMetrics.html#heightPixels) |
| os_version_release | operating system version  | [Android](https://developer.android.com/reference/android/os/Build.VERSION.html#RELEASE) |
| build_id | build ID | [Android](https://developer.android.com/reference/android/os/Build.html) |
| locale | device locale | [Android](https://developer.android.com/reference/java/util/Locale.html#getDefault()) |
| country | locale country |[Android](https://developer.android.com/reference/java/util/Locale.html#getDefault()) |
| timezone | timezone | [Android](https://developer.android.com/reference/java/util/TimeZone.html) |

### Purchase Event

To understand user revenue and purchase behavior, developers can send `transaction` events to Tenjin. There are two ways to send `transaction` events to Tenjin:

- `transactionWithReceipt(...)` (recommended): sends the store receipt with the purchase, so Tenjin validates it and reports the revenue as verified.
- `transaction(...)`: sends only the product, currency, quantity and price. Tenjin can't validate it, so the revenue isn't verified.

#### Validate receipts
Tenjin can validate `transaction` receipts for you. Pass the receipt fields for the platform the app is running on:

```dart
void transactionWithReceipt({
  required String productId,
  required String currencyCode,
  required double unitPrice,
  required int quantity,
  // Android
  String? androidPurchaseData,
  String? androidDataSignature,
  // iOS
  String? iosReceipt,
  String? iosTransactionId,
})
```

| Platform | Parameter | Value |
| --- | --- | --- |
| Android | `androidPurchaseData` | The purchase's original JSON from Google Play Billing (`Purchase.getOriginalJson()`) |
| Android | `androidDataSignature` | The purchase's signature from Google Play Billing (`Purchase.getSignature()`) |
| iOS | `iosTransactionId` | The App Store transaction ID |
| iOS | `iosReceipt` | The base64-encoded App Store receipt (StoreKit 1), or the transaction's JWS representation (StoreKit 2) |

Leave the other platform's parameters as `null`. If either receipt field for the current platform is `null`, the plugin prints `TenjinSDK.instance transaction is missing data` and **nothing is sent to Tenjin**.

Example:
```dart
TenjinSDK.instance.transactionWithReceipt(
  productId: 'com.example.coins_100',
  currencyCode: 'USD',
  unitPrice: 0.99,
  quantity: 1,
  // Android
  androidPurchaseData: '<PURCHASE-ORIGINAL-JSON>',
  androidDataSignature: '<PURCHASE-SIGNATURE>',
  // iOS
  iosReceipt: '<BASE64-RECEIPT-OR-JWS>',
  iosTransactionId: '<TRANSACTION-ID>',
);
```

**Android:** To validate Google Play purchases, you will need to add your app's Base64-encoded RSA public key in the [Tenjin dashboard](https://www.tenjin.com/dashboard/apps) > Your Android App > Edit. You can copy the key from the [Google Play Console](https://play.google.com/console) > Select your app > Monetize with Play > Monetization setup > Licensing.

![Dashboard](https://s3.amazonaws.com/tenjin-instructions/android_pk.png "dashboard")

:warning: Acknowledge the purchase before sending it to Tenjin. For more details, read [here](https://developer.android.com/google/play/billing/integrate#non-consumable-products).

#### Using `in_app_purchase`

With the [`in_app_purchase`](https://pub.dev/packages/in_app_purchase) package, send one-time purchases from your existing `purchaseStream` listener. Take the receipt fields from the platform-specific purchase details and the price and currency from the matching `ProductDetails`. Report subscriptions as described in [SUBSCRIPTIONS_TRACKING.md](SUBSCRIPTIONS_TRACKING.md) instead, so they aren't sent twice.

```dart
import 'package:in_app_purchase/in_app_purchase.dart';
import 'package:in_app_purchase_android/in_app_purchase_android.dart';
import 'package:in_app_purchase_storekit/in_app_purchase_storekit.dart';
import 'package:tenjin_plugin/tenjin_sdk.dart';

// Your app's subscription product IDs, reported through SUBSCRIPTIONS_TRACKING.md instead.
const subscriptionIds = {'com.example.premium_monthly'};

Future<void> onPurchasesUpdated(List<PurchaseDetails> purchases) async {
  for (final purchase in purchases) {
    // Complete (acknowledge) the purchase first: Google Play refunds purchases that aren't
    // acknowledged within three days.
    if (purchase.pendingCompletePurchase) {
      await InAppPurchase.instance.completePurchase(purchase);
    }
    if (purchase.status != PurchaseStatus.purchased) continue;
    if (subscriptionIds.contains(purchase.productID)) continue;

    final response = await InAppPurchase.instance
        .queryProductDetails({purchase.productID});
    if (response.productDetails.isEmpty) continue;
    final product = response.productDetails.first;

    if (purchase is GooglePlayPurchaseDetails) {
      TenjinSDK.instance.transactionWithReceipt(
        productId: purchase.productID,
        currencyCode: product.currencyCode,
        unitPrice: product.rawPrice,
        quantity: 1,
        androidPurchaseData: purchase.billingClientPurchase.originalJson,
        androidDataSignature: purchase.billingClientPurchase.signature,
      );
    } else if (purchase is SK2PurchaseDetails ||
        purchase is AppStorePurchaseDetails) {
      TenjinSDK.instance.transactionWithReceipt(
        productId: purchase.productID,
        currencyCode: product.currencyCode,
        unitPrice: product.rawPrice,
        quantity: 1,
        iosReceipt: purchase.verificationData.serverVerificationData,
        iosTransactionId: purchase.purchaseID,
      );
    }
  }
}
```

On Android, use `billingClientPurchase.originalJson` and `billingClientPurchase.signature`: `verificationData.serverVerificationData` is the purchase token, not the purchase data. On iOS, `in_app_purchase_storekit` 0.4.0+ uses StoreKit 2 by default (`SK2PurchaseDetails`), where `serverVerificationData` is the transaction's JWS representation; with StoreKit 1 (`AppStorePurchaseDetails`) it is the base64-encoded app receipt.

#### Without receipt validation

```dart
void transaction(String productName, String currencyCode, double quantity, double unitPrice)
```

```dart
TenjinSDK.instance.transaction('com.example.coins_100', 'USD', 1, 0.99);
```

`quantity` is a `double` here (it's an `int` in `transactionWithReceipt`), but pass a whole number: the native SDKs take an integer quantity. Revenue sent with `transaction` isn't verified; use `transactionWithReceipt` to get verified revenue.

You can verify if the IAP validation is working through our [Live Test Device Data Tool](https://www.tenjin.com/dashboard/sdk_diagnostics).  You should see a live event come in:
![](https://s3.amazonaws.com/tenjin-instructions/sdk_live_purchase_events.png)

**Disclaimer:** If you are implementing purchase events on Tenjin for the first time, make sure to verify the data with other tools you're using before you start scaling up your user acquisition campaigns using purchase data.

### Subscription Tracking
Track subscription purchases for server-side verification and attribution on **iOS** and **Android**. See [SUBSCRIPTIONS_TRACKING.md](SUBSCRIPTIONS_TRACKING.md) for the full guide, including integration examples with `in_app_purchase`.

```dart
TenjinSDK.instance.subscription(
  productId: 'com.example.monthly',
  currencyCode: 'USD',
  unitPrice: 9.99,
  // iOS parameters
  iosTransactionId: '...',
  iosOriginalTransactionId: '...',
  iosReceipt: '...',
  iosSKTransaction: '...',
  // Android parameters
  androidPurchaseToken: '...',
  androidPurchaseData: '...',
  androidDataSignature: '...',
);
```

For IAP libraries that don't expose SK2 transaction data (e.g., RevenueCat), use `subscriptionWithStoreKit()` — it fetches the SK2 data natively (iOS-only):

```dart
await TenjinSDK.instance.subscriptionWithStoreKit(
  productId: 'com.example.monthly',
  currencyCode: 'USD',
  unitPrice: 9.99,
);
```

### Custom Event

NOTE: **DO NOT SEND CUSTOM EVENTS BEFORE THE INITIALIZATION** `connect()` event (above). The initialization event must come before any custom events are sent.

**IMPORTANT: Limit custom event names to less than 80 characters. Do not exceed 500 unique custom event names.**

You can use the Tenjin SDK to pass a custom event: `eventWithName(String name)`.

The custom interactions with your app can be tied to level cost from each acquisition source that you use through Tenjin's service. Here is an example of usage:

```dart
//Integrate a custom event with a distinct name - ie. swiping right on the screen
TenjinSDK.instance.eventWithName("swipe_right");

```

Passing custom events with integer values:

To pass a custom event with an integer value: `eventWithNameAndValue(String name, int value)`.

Passing an integer `value` with an event's `name` allows marketers to sum up and track averages of the values passed for that metric in the Tenjin dashboard. If you plan to use DataVault, these values can be used to derive additional metrics that can be useful.

```dart
TenjinSDK.instance.eventWithNameAndValue("item", 100);
```

Using the example above, the Tenjin dashboard will sum and average the values for all events with the name `item`.

Keep in mind that this event will not work if the value passed is not an integer.

### LiveOps Campaigns
Tenjin supports retrieving of attributes, which are required for developers to get analytics installation id (previously known as tenjin reference id). This parameter can be used when there is no advertising id.

### App Subversion parameter for A/B Testing (requires DataVault)

If you are running A/B tests and want to report the differences, we can append a numeric value to your app version using the `appendAppSubversion` method.  For example, if your app version `1.0.1`, and set `appendAppSubversion: @8888`, it will report as `1.0.1.8888`.

This data will appear within DataVault where you will be able to run reports using the app subversion values.

```dart
TenjinSDK.instance.initialize(sdkKey: '<SDK-KEY>');
TenjinSDK.instance.appendAppSubversion(8888);
TenjinSDK.instance.connect();
```

## Other methods available

### Re-engagement Deeplinks
Report the deeplink your app was opened with, so re-engagement clicks can be attributed to the ad network. Forward both the launch link and links received while the app is running (example uses [app_links](https://pub.dev/packages/app_links)):

```dart
final appLinks = AppLinks();

final initial = await appLinks.getInitialLink();
if (initial != null) TenjinSDK.instance.handleOpenUrl(initial.toString());

appLinks.uriLinkStream.listen((uri) => TenjinSDK.instance.handleOpenUrl(uri.toString()));
```

On iOS this is safe to call before `initialize`. On Android, opens that start or recreate your activity are captured automatically, so this is only needed for links delivered to an already-running activity.

### Customer User ID
```
TenjinSDK.setCustomerUserId(userId)
```

```
TenjinSDK.getCustomerUserId()
```

### GetAnalyticsInstallationId
You can get the analytics id which is generated randomly and saved in the local storage of the device.

```dart
String? analyticsId = await TenjinSDK.instance.getAnalyticsInstallationId();
```

### Retry/cache events and IAP
You can enable/disable retrying and caching events and IAP when requests fail or users don't have internet connection. These events will be sent after a new event has been added to the queue and user has recovered connection.

```dart
TenjinSDK.instance.setCacheEventSetting(true);
```

> [!IMPORTANT]
> This setting is stored on the device and persists across app sessions on both iOS and Android. Once a build has enabled it, removing the `setCacheEventSetting` call in a later release will **not** disable caching for existing users, because the previously stored value stays in effect. To turn it off, explicitly call `TenjinSDK.instance.setCacheEventSetting(false);`.

### User Profile - LiveOps Metrics

The Tenjin SDK automatically tracks user engagement metrics to help you understand player behavior and lifetime value. These metrics are collected automatically and can be accessed programmatically.

#### Automatic Tracking

The SDK automatically tracks:
- **Session metrics**: Session count, duration, first/last session dates
- **In-App Purchases (IAP)**: Transaction count, revenue by currency, purchased product IDs
- **Ad Revenue (ILRD)**: Impression-level revenue from supported ad networks

#### Retrieving User Profile Data

Get the user profile as a dictionary with all metrics:

```dart
Map<String, dynamic>? profile = await TenjinSDK.instance.getUserProfileDictionary();

if (profile != null) {
  int sessionCount = profile['session_count'];
  int totalTime = profile['total_session_time'];
  int avgLength = profile['average_session_length'];
  int iapCount = profile['iap_transaction_count'];
  double adRevenue = profile['total_ilrd_revenue_usd'];
}
```

**Dictionary Keys (Always Present):**

| Key | Type | Description |
|-----|------|-------------|
| `session_count` | `int` | Total sessions |
| `total_session_time` | `int` | Total time (milliseconds) |
| `average_session_length` | `int` | Average session (milliseconds) |
| `last_session_length` | `int` | Last session (milliseconds) |
| `iap_transaction_count` | `int` | Total IAP count |
| `total_ilrd_revenue_usd` | `double` | Total ad revenue USD |

**Dictionary Keys (Conditional - only if available):**

| Key | Type | Description |
|-----|------|-------------|
| `first_session_date` | `String` | ISO8601 formatted date |
| `last_session_date` | `String` | ISO8601 formatted date |
| `current_session_length` | `int` | Active session duration (milliseconds) |
| `iap_revenue_by_currency` | `Map` | Map of currency → revenue |
| `purchased_product_ids` | `List` | Sorted array of product IDs |
| `ilrd_revenue_by_network` | `Map` | Map of network → revenue |

#### Reset Profile

Clear all user profile data (useful for testing or user logout):

```dart
TenjinSDK.instance.resetUserProfile();
```

### Impression Level Revenue Data (ILRD)
Tenjin supports the ability to integrate with the Impression Level Ad Revenue (ILRD) feature from,

- AppLovin
- Unity LevelPlay
- AdMob
- TopOn
- Clever Ads Solutions (CAS)
- TradPlus

### Custom mediation

If your mediation provider is not on the list above, report each impression with `eventAdImpressionCustom`. Required fields are `network_name`, `currency`, and either `revenue_decimal` (revenue for this impression) or `revenue_cpm` (revenue per 1,000 impressions); the full list of accepted fields is in the [ILRD API documentation](https://tenjin.com/docs/impression-level-revenue-data-api-s2s/). Impressions sent this way are reported under the `custom` mediation source.

```dart
TenjinSDK.instance.eventAdImpressionCustom({
  'network_name': 'my_network',
  'mediation_country': 'US',
  'currency': 'USD',
  'ad_unit_id': 'my_ad_unit_id',
  'ad_format': 'banner',
  'revenue_decimal': 0.001,
  'precision': 'BID',
});
```

## Support
If you have any issues with the plugin integration or usage, please contact us to support@tenjin.com
