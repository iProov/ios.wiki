### How can I translate the SDK/customize the strings?

Please consult our dedicated [Localization Guide](https://github.com/iProov/ios/wiki/Localization).

### What is the size impact of the iOS SDK?

We know that SDK size impact is an important factor, and we continue to do everything we can to pack iProov's advanced technologies into as small a payload as possible. We get asked this question quite a bit, and it's a hard one to answer.

**The short answer:** It depends. Approximately 785 KB in real terms.

**The long answer:**

Let's talk about the framework first. iProov.framework is approximately 16.5 MB, however, this size bears no resemblance to the actual size impact on your app in terms of what the end-user downloads.

Firstly, the framework is a so-called "fat" framework, as it includes the necessary architectures for physical devices (armv7 & arm64) as well as the iOS simulator (i386 & x86_64). When submitting your app to the App Store, the simulator architectures are removed, leaving only the device architectures.

Secondly, the framework also includes Bitcode. Bitcode is an intermediate code representation that is used by Apple to dynamically recompile your app during the App Store submission process. Regardless of whether you have Bitcode enabled for your app or not, Bitcode is always stripped from your app before delivery to end-users.

Thirdly, the App Store submission process utilizes a process called "App Thinning" to create an optimized version of your app, which creates separate slices of your app for each architecture.

Fourth, all apps downloaded from the App Store are compressed, which can provide a significant size reduction.

Finally, when a user updates to a new version of your app, it only downloads the delta (or, difference) between the two versions (on a file-by-file basis). This means that if you include the iProov SDK in your app and the user subsequently updates their version of your app, they may only need to download very little - if any - new iProov executable code.

Then we have the topic of dependencies. The iProov SDK has dependencies on the following libraries:

- KeychainAccess
- Socket.IO-Client-Swift (which in turn depends on Starscream)
- SwiftyJSON

If your app already happens to include any of these dependencies, iProov can simply share the existing copy, which means that it will reduce the size impact of adding the iProov SDK.

Clearly, when taking all these factors into consideration, producing a definitive size impact is very tricky, if not impossible. But, in order to get a fair estimate of the approximate size impact of adding the iProov SDK to your app, we followed the following approach:

A. Produce a basic app with the iProov SDK included

B. Produce a basic app with the iProov SDK excluded

We then generated an "App Thinning Size Report" using Xcode, and calculated the difference in size (size = A-B) for the compressed size of the thinned architecture-specific variant. This incorporates all of the App Store optimisation/thinning/stripping steps, and the size of all iProov dependencies (but will exclude the effect of any  dependencies shared with your app or delta download updates for updating users).

This provides a size impact estimation of **785 KB**.

_These calculations were performed in February 2020 using Xcode 11.3.1 and are correct as of iProov SDK 7.2.2._

### What is module stability?

[Module stability](https://swift.org/blog/abi-stability-and-more/) is a feature introduced with Swift 5.1 which means that frameworks can be consumed by any version of the Swift compiler.

Prior to the introduction of module stability, the version of Xcode/Swift used to compile iProov (or any other binary framework) was version-locked to the exact version of Xcode/Swift used to consume the framework (i.e. the version that you, the developer, use to build your app).

You would typically see a compiler error such as:

```
Module compiled with Swift 5.0 cannot be imported by the Swift 5.1 compiler
```

The only way to resolve this error would be for the framework vendor to provide a new version of their framework, compiled against the new compiler version.

With module stability, this is no longer necessary, as frameworks can be consumed by Swift 5.1 and above, regardless of compiler version.

### Does iProov support module stability?

Yes, in SDK v7.2.0 and above.

### Why does iProov v7.2.0 require workarounds for Cocoapods/Carthage?

To enable module stability for a specific framework, one must enable the "Build Libraries for Distribution" option in Xcode at compile-time. This ensures that Xcode enables the necessary settings for module stability, including generation of the `.swiftinterface` files.

Since iProov SDK v7.2.0, this option is enabled at compile-time on our build machines.

However, iProov's framework dependencies (KeychainAccess, Socket.IO & SwiftyJSON) are all built from source on _your_ machine, this option must be enabled when compiling your app.

Unfortunately neither Cocoapods nor Carthage currently support this behaviour, therefore it must be enabled manually via workarounds.

You can track the development of this feature for Cocoapods [here](https://github.com/CocoaPods/CocoaPods/issues/9148) and for Carthage [here](https://github.com/Carthage/Carthage/pull/2881).

### Help! My app crashes on launch with `__abort_with_payload`

If you are using Cocoapods or Carthage, check you have applied the required workarounds to ensure that iProov's dependencies are built with the correct settings for modular stability.

If you are managing iProov's dependencies manually (not recommended), you must ensure they were built with the "Build Libraries for Distribution" option enabled.

If you continue to encounter issues, please [contact iProov](mailto:support@iproov.com).

### Does iProov support the new XCFramework format?

With iOS 13, Apple introduced the new [XCFramework](https://developer.apple.com/videos/play/wwdc2019/416/) format for binary frameworks. The main advantage of this new format is that it allows the packaging of multiple architectures into a single package without requiring the use of `lipo`.

Currently, this format is not supported by Cocoapods (our main distribution channel), although [work is in progress](https://github.com/CocoaPods/CocoaPods/issues/9148) to do so. We will provide an update on this in due course.

### Does iProov have plans to support Swift Package Manager?

Swift Package Manager does not support binary frameworks, so unfortunately the answer is no.

There are discussions within the SwiftPM community as to whether to support binary frameworks in the future.

### Help! I get an error when attempting to distribute my app: "IPA processing failed"

The iProov SDK is distributed as a "fat" framework which includes both simulator & device architectures within a single framework.

When you distribute your app you must remove the simulator architectures. Cocoapods will automatically do this for you (one of the reasons we recommend Cocoapods!) but you can also do this manually by adding a "Run Script" build phase in Xcode after the "Embed Frameworks" step, with the following code:

```
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

# This script loops through the frameworks embedded in the application and
# removes unused architectures.
find "$APP_PATH" -name '*.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```

Check the box entitled "Run script only when installing" which means this script will only be executed when archiving.