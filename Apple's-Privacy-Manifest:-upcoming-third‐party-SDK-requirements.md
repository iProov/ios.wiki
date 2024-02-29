Effective in the spring of 2024, Apple will impose a requirement for applications submitted to the App Store to be developed using Xcode 15 and iOS 17 SDK. Moreover, All third-party SDKs part of the commonly used SDK list provided by Apple must include a privacy manifest. Please check if your application utilizes third-party SDKs listed in this provided article, which also offers additional information.

Apple has released a list of SDKs that are subject to the requirement of providing a privacy manifest and has elaborated on the potential consequences for non-compliant applications and SDKs. We have verified that our SDK is not included in this list.

Despite our compliance, our SDK employs one SDK that is included on the aforementioned list: Starscream, which has not yet made its privacy manifest accessible. We are closely monitoring the Starscream library and will incorporate the manifest as soon as it becomes available.

Upon reviewing Apple's guidelines, we have concluded that the app rejection mentioned by Apple for non-compliant SDKs will only be applicable to new applications or updates that integrate one of the listed SDKs, and not to applications and SDKs that are already present in the store. Nevertheless, this situation may pose a challenge for new customers.

Starscream is also scheduled for removal from the iProov iOS SDK in its next major release, as we will transition to our native WebSockets implementation following the discontinuation of support for iOS 12.

For comprehensive details regarding the affected SDKs, please refer to the following resources:
* https://apnspush.com/privacy-manifest-sdks
* https://developer.apple.com/support/third-party-SDK-requirements/


