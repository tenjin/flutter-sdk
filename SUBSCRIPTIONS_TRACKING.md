# Tenjin – Flutter Subscription Tracking

Track subscription purchases with Tenjin for server-side verification and attribution.

## Installation

```yaml
dependencies:
  tenjin_plugin: '1.4.0'
```

Use `TenjinSDK.instance.subscription()` to track subscription purchases on **iOS** and **Android** and send purchase data to Tenjin for server-side verification and attribution.

> **Note:** Android subscription tracking requires `tenjin_plugin` 1.4.0+ (bundles Tenjin Android SDK 1.20.0+).


### Method

Pass the iOS parameters on iOS and the Android parameters on Android (leave the others as `null`).

```dart
TenjinSDK.instance.subscription(
  productId: String,           // Required: Product ID
  currencyCode: String,        // Required: e.g., "USD"
  unitPrice: double,           // Required: e.g., 9.99
  // iOS parameters
  iosTransactionId: String?,
  iosOriginalTransactionId: String?,
  iosReceipt: String?,
  iosSKTransaction: String?,
  // Android parameters
  androidPurchaseToken: String?,      // Google Play purchase token
  androidPurchaseData: String?,       // original JSON from the purchase object
  androidDataSignature: String?,      // signature for purchase verification
);
```

> **Android note:** Tenjin derives the purchase date from the `purchaseTime` field inside `androidPurchaseData`. On Android, `productId`, `currencyCode`, `androidPurchaseToken`, `androidPurchaseData`, and `androidDataSignature` are all required.

---

## Using `in_app_purchase` (Direct Integration)

A single `purchaseStream` listener can handle both platforms — branch on the concrete `PurchaseDetails` type (`SK2PurchaseDetails`, or `AppStorePurchaseDetails` with StoreKit 1, for iOS; `GooglePlayPurchaseDetails` for Android). Complete each purchase before anything that can fail: Google Play refunds purchases that aren't acknowledged within three days.

### iOS (StoreKit 2)

```dart
import 'package:in_app_purchase/in_app_purchase.dart';
import 'package:in_app_purchase_storekit/in_app_purchase_storekit.dart';
import 'package:in_app_purchase_storekit/store_kit_2_wrappers.dart';
import 'package:tenjin_plugin/tenjin_sdk.dart';

InAppPurchase.instance.purchaseStream.listen((purchases) async {
  for (final purchase in purchases) {
    if (purchase.status == PurchaseStatus.purchased &&
        (purchase is SK2PurchaseDetails ||
            purchase is AppStorePurchaseDetails)) {
      if (purchase.pendingCompletePurchase) {
        await InAppPurchase.instance.completePurchase(purchase);
      }

      // Get product details
      final response = await InAppPurchase.instance
          .queryProductDetails({purchase.productID});
      if (response.productDetails.isEmpty) continue;
      final product = response.productDetails.first;

      // Get receipt and transaction
      final receipt = purchase.verificationData.serverVerificationData;
      final transactions = await SK2Transaction.transactions();
      final tx = transactions.firstWhere(
        (t) => t.productId == purchase.productID,
        orElse: () => transactions.first,
      );

      TenjinSDK.instance.subscription(
        productId: purchase.productID,
        currencyCode: product.currencyCode,
        unitPrice: product.rawPrice,
        iosTransactionId: tx.id.toString(),
        iosOriginalTransactionId: tx.originalId.toString(),
        iosReceipt: receipt,
        iosSKTransaction: tx.jsonRepresentation,
      );
    }
  }
});
```

### Android (Google Play Billing)

The `GooglePlayPurchaseDetails.billingClientPurchase` wrapper exposes the `purchaseToken`, `originalJson`, and `signature` that Tenjin needs.

```dart
import 'package:in_app_purchase/in_app_purchase.dart';
import 'package:in_app_purchase_android/in_app_purchase_android.dart';
import 'package:in_app_purchase_android/billing_client_wrappers.dart';
import 'package:tenjin_plugin/tenjin_sdk.dart';

InAppPurchase.instance.purchaseStream.listen((purchases) async {
  for (final purchase in purchases) {
    if (purchase.status == PurchaseStatus.purchased &&
        purchase is GooglePlayPurchaseDetails) {

      if (purchase.pendingCompletePurchase) {
        await InAppPurchase.instance.completePurchase(purchase);
      }

      final PurchaseWrapper p = purchase.billingClientPurchase;

      // Get product details for price/currency
      final response = await InAppPurchase.instance
          .queryProductDetails({p.products.first});
      if (response.productDetails.isEmpty) continue;
      final product = response.productDetails.first;

      TenjinSDK.instance.subscription(
        productId: p.products.first,
        currencyCode: product.currencyCode,
        unitPrice: product.rawPrice,
        androidPurchaseToken: p.purchaseToken,
        androidPurchaseData: p.originalJson,
        androidDataSignature: p.signature,
      );
    }
  }
});
```


---

## Helper Methods (iOS only)

### `subscriptionWithStoreKit`

Fetches the latest StoreKit 2 transaction for a product and sends it to Tenjin in a single native call. No SK2 data needs to be extracted in Dart. This is the recommended approach when your IAP library (e.g., RevenueCat, Adapty, Qonversion) doesn't expose SK2 transaction data.

```dart
await TenjinSDK.instance.subscriptionWithStoreKit(
  productId: 'com.example.monthly',
  currencyCode: 'USD',
  unitPrice: 9.99,
);
```

> **Note:** Requires iOS 15.0+ (StoreKit 2). This method is iOS-only and will no-op on Android.

---
