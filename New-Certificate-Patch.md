# Certificate Pinning Updates to the iProov iOS Biometric SDK

If you are using iProov directly or indirectly in your app or library then you can immediately update to patch version 10.1.3.

## Why do I need to?

If your connection does not use a reverse proxy then our default pinned certificates become invalid on 9th Dec 2023.

All apps will no longer be able to use iProov without this update.

Don't worry, even if you are using a reverse proxy or don't know, this update will not affect that, so you can add the version safely either way.

The patch version simply has a new certificate added to our default certificates, which extends your uninterrupted service until 2027.

## How do I update?

It is an easy update: to add a direct dependency in your app to the new patch version.

Even if your security library depends indirectly on iProov, you can check your dependency tree and see what version of iProov it depends on.

Then you upgrade to the new patch version using your preferred method - Cocoapods, Carthage or Swift Package Manager.