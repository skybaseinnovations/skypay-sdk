## 0.0.8

* Manual Mode: payers can attach a payment screenshot, and merchants can require one. Shown only when the server supports it.
* Adds `image_picker`; on iOS add `NSPhotoLibraryUsageDescription` to your `Info.plist`.

## 0.0.7

* Manual Mode: confirm before Mark as Paid (setting-specific next-step copy); `continue` auto-returns to merchant, `wait` stays verifying until Complete
* Show submitted-for-review UI instead of blocking verify overlay in continue mode
* Expose `SkyPayment.allowsContinueAfterMarkPaid` from provider config

## 0.0.6

* Align default API base URL to `https://app.skypay.dev/api/v1/checkout`
* Update checkout redirect detection for monolith `/checkout/handle` paths
* Refresh README, pubspec metadata, and example app branding
* Remove hardcoded API key from example app

## 0.0.5

* Published on pub.dev with expanded documentation

## 0.0.4

* SkyPay v2 checkout flow with provider list, in-app browser, and status polling

## 0.0.1

* Initial release
