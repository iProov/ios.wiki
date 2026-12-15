## Known issues in current SDK versions (14.1.0 and earlier)

### Known issues on the iPhone Duo

#### Scanning with the iPhone Duo open

**Affects:** iProov iOS SDK versions earlier than 14.1.0, and the SDKs built on it, when the iPhone Duo is open. Both Express Liveness and Dynamic Liveness are affected.

**Does not affect:** Scans with the iPhone Duo closed, which use the outer front camera. Other iPhones are not affected.

##### Symptom

With the phone open, the SDK uses the front camera under the inner screen. Compared with the outer camera, this camera performs noticeably worse in bright light and in dim light, so scans are more likely to fail. The brightness of the inner screen also cannot be reliably controlled, which affects Dynamic Liveness because it relies on bright screen flashes.

Opening, closing or rotating the phone during a scan can also cause display problems, such as a stretched camera preview and incorrect screen rotation. The stretching only affects what the user sees, not the images the SDK sends for verification.

With the phone closed, every scan passed in our testing, including in very low light where the inner camera failed.

##### Fix

Update to iOS SDK 14.1.0. Whenever the iPhone Duo is open during a scan, the SDK stops capturing and shows a "Close device to continue" message, for both Express and Dynamic Liveness. VoiceOver announces the message. Once the phone is closed, the scan carries on with the outer camera. The usual time limit for a scan still applies, and imagery from the inner camera is not used in the claim.

iOS decides when to switch to the inner camera, depending on how far the phone is opened. If the phone is only slightly bent and iOS is still using the outer camera, the scan carries on as normal.

After updating, test the prompt on a physical iPhone Duo: start a scan with the phone open, check the prompt appears, then close the phone and confirm the scan completes.

##### Workaround for earlier SDK versions

Ask iPhone Duo users to close the phone before they start a scan. Users on older versions of your app will not see the SDK prompt, so we recommend showing this message before the scan until most iPhone Duo users have updated. For example: "Using a foldable phone? Close it before you start."

#### Stretched camera preview in apps built with Xcode 27.0

**Affects:** all iProov iOS SDK versions in apps built with Xcode 27.0, on the iPhone Duo.

##### Symptom

If a scan is started with the phone open, the camera preview appears stretched once the phone is closed.

##### Workaround
Build your app with Xcode 27.1 or later.

#### Note on data
These findings come from hands-on engineering testing on physical iPhone Duo devices. iPhone Duo scan volumes are still low, so we do not yet have production data to measure the impact.

If you are affected, or would like to know more, please contact support.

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