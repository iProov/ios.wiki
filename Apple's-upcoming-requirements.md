## Important Changes to Apple App Store Submissions

Starting April 28th, 2026, Apple requires that all Apps uploaded to App Store Connect must be built with [Xcode 26](https://apps.apple.com/us/app/xcode/id497799835?mt=12) or later using an SDK for [iOS 26](https://developer.apple.com/ios/) or [iPadOS 26](https://developer.apple.com/ipados/). 

iProov recommends that all customers upgrade to Xcode 26 if they haven't already done so, iProov has dropped support for Xcode 26

See Apple's official details [here](https://developer.apple.com/news/upcoming-requirements/?id=02032026a).

***

## Important Changes to Privacy Requirements

Every third party SDK is required to include a privacy manifest file if it uses required reasons API, collects data about the person using apps that include the third-party SDK, enables the app to collect data about people using the app, or contacts tracking domains.

### iProov SDK Compliance
iProov SDK started providing a privacy manifest and signed framework in v11.0.0 and v10.3.2, aligning with Apple's recommendations.
The privacy manifest describes the use of required reason APIs used within the iProov SDK.

### Warning
Submitting an app (or app update) using older iProov SDK versions that do not provide a privacy manifest could lead to unexpected rejection issues during Apple's app review process. 
 
Sources:
Official details and timelines from Apple available [here](https://developer.apple.com/news/?id=3d8a9yyh).
Details about privacy manifests available [here](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files)
