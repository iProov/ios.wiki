## Known issue when using Xcode 27.0

If you build your app with Xcode 27, use 27.1 or later. In apps built with Xcode 27.0, a scan on iPhone Duo starting with the phone open shows a stretched camera preview once the phone is closed.

## Known issues in v12.0.0

Due to obfuscation there's an error you may receive from iProov with `iProov.CqlF.Errors` in the description. Don't be alarmed by this, `CqlF` is just the result of obfuscation. This will not be obfuscated in future releases.

## Known issues in previous SDK versions

### Network error on some devices using iProov SDK v11.0.1 after upgrading to iOS 17.1.x

We have identified an issue in iProov iOS SDK 11.0.1 affecting a subset of devices on iOS 17.1.x following Apple’s recent iOS upgrades.
At the end of a GPA and LA scan the SDK throws a Socket timeout error. 

The issue appears to only affect iPhone 11 Pro devices and below on iOS 17.1.x.

A [11.0.2 patch](https://github.com/iProov/ios/releases/tag/11.0.2) remediating the issue is available and we recommend to upgrade.

We have not observed abnormal behaviour prior to 11.0.1, all previous versions including 11.0.0 appear unaffected.

***

### Face detector unable to find face after multiple hours

A very intermittent issue has been found around the face detector not being able to detect a face for Genuine Presence Assurance after multiple hours/days. The error received indicates it occurs within Apple's face detection library, for which we have currently logged an issue with Apple and are awaiting feedback.

***

> 💡 If you have any additional insights to provide regarding the above issues, please [contact support](mailto:support@iproov.com), referencing the MOB number.