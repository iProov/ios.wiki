Starting on the 29th of April 2024, Apple will impose a requirement for applications submitted to the App Store to be developed using Xcode 15 and iOS 17 SDK. 
Official details available [here](https://developer.apple.com/news/upcoming-requirements/?id=04292024a).
 
Moreover, all third-party SDKs part of the commonly used SDK list provided by Apple must include a privacy manifest. 
Please check if your application utilizes third-party SDKs part of that list, which also offers additional information.

Official details available [here](https://developer.apple.com/news/?id=3d8a9yyh).

Full list of affected SDKs available [here](https://developer.apple.com/support/third-party-SDK-requirements/).

iProov SDK is not included in Apple's list, but started providing a privacy manifest and a signed framework since version 11.0.2 and 10.3.2 as recommended by Apple.

iProov SDK employs one SDK that is included on the aforementioned list: Starscream.
Starscream is now compliant with Apple's requirement and does not contain any API or data usage that is not allowed or needs to be declared in a privacy manifest.
That means the existing privacy manifest currently in the iProov SDK version mentioned above (and beyond) covers also Starscream code and is not expected to cause any issues with new app or app update submissions.




