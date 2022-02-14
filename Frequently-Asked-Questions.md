## How does certificate pinning work?

[Certificate pinning](https://owasp.org/www-community/controls/Certificate_and_Public_Key_Pinning) is the process of associating a host with their expected certificate or public key. This serves to increase security by protecting against certificate missusance, CA compromise, or, more commonly, man-in-the-middle attacks.

By default, the iProov Biometrics SDK will pin to the public key of iProov's intermediate certificate provided by AlphaSSL, which is used by *iproov.me*, the hostname of our global streaming platform.

The iProov SDK also has the ability to set a custom certificate to pin to, for example if you are using your own reverse proxy for streaming. The provided certificate(s) should be added to your app bundle as a DER-encoded X.509 certificate. In SDK v9.1.0 and above, you can also now pass certificates directly as `Data`, if you prefer.

Remember: The iProov SDK pins to the **public key** of the certificate.

A custom pinning certificate can be specified as follows:

```swift
options.network.certificates = [Bundle.main.path(forResource: "custom_cert", ofType: "der")!]
```

Or (SDK v9.1.0+):

```swift
options.network.certificates = [Data(base64Encoded: "...")!]
```

The SDK can also pin to multiple certificates, which may be useful in certain circumstances.

> If you have a .cer file, this can be converted to .der with the following command:
> 
> ```bash
> openssl x509 -in {cert.crt} -outform der -out {cert.der}
> ```

The process for determining the validity of pinned certificates is as follows:

1. The domain name of the pinning certificate(s) are checked against the host domain.

2. The public key of the pinning certificate(s) are extracted and compared against the public keys of each certificate in the host's chain.

If any of the certificates in the host's chain have the same public key as any of the pinning certificates - and the domain matches - the connection is allowed.

Certificate pinning can also be disabled entirely which may be useful for testing and development, **however this is strongly discouraged for production apps**.

## How can I translate the SDK/customize the strings?

Please consult our dedicated [Localization Guide](https://github.com/iProov/ios/wiki/Localization).

## What is the size impact of the iOS SDK?

We know that SDK size impact is an important factor, and we continue to do everything we can to pack iProov's advanced technologies into as small a payload as possible. We get asked this question quite a bit, and it's a hard one to answer.

**The short answer:** It depends. Approximately 800 KB in real terms.

**The long answer:**

You might have noticed that iProov.framework is approximately 16.8 MB, however, this size bears no resemblance to the actual size impact on your app in terms of what the end-user downloads, for the following reasons:

1. The framework is a so-called "fat" universal framework, as it includes the necessary architectures for physical devices (armv7 & arm64) as well as the iOS simulator (i386 & x86_64). When submitting your app to the App Store, the simulator architectures are removed, leaving only the device architectures.

2. The framework also includes Bitcode. Bitcode is an intermediate code representation that is used by Apple to dynamically recompile your app during the App Store submission process. Regardless of whether you have Bitcode enabled for your app or not, Bitcode is always stripped from your app before delivery to end-users.

3. The App Store submission process utilizes a process called "App Thinning" to create an optimized version of your app, which creates separate slices of your app for each architecture.

4. The iProov SDK is written in Swift. Prior to iOS 12.2, all Swift apps had to include a copy of the Swift standard libraries in their app, which increased the app size. Since iOS 12.2, this is no longer necessary.

5. All apps downloaded from the App Store are compressed, which can provide a significant size reduction.

6. When a user updates to a new version of your app, it only downloads the delta (or, difference) between the two versions (on a file-by-file basis). This means that if you include the iProov SDK in your app and the user subsequently updates their version of your app without changing the iProov SDK version, they won't need to download the SDK for a second time.
 
7. The iProov SDK has a dependency on Socket.IO-Client-Swift (which in turn depends on Starscream). These third-party dependencies are not part of iProov.framework, but must instead be added to your app project separately, either manually or via a dependency management tool like Cocoapods or Carthage.

    If your app already happens to include any of these dependencies, iProov can simply share the existing copy, which means that it will reduce the size impact of adding the iProov SDK.

Clearly, when taking all these factors into consideration, producing a definitive size impact is very tricky, if not impossible. But, in order to get a fair estimate of the approximate size impact of adding the iProov SDK to your app, we followed the following approach:

A. Produce a basic app with the iProov SDK included and generate an archive

B. Using the same basic app, remove the iProov SDK and generate an archive

We then look at the "App Thinning Size Report" generated by Xcode, and calculated the difference in size (size = A-B) for the compressed size of the thinned architecture-specific variant. This incorporates all of the App Store optimization/thinning/stripping steps, and the size of all iProov dependencies (but will exclude the effect of any dependencies shared with your app or delta download updates for updating users, and assumes you are already using Swift or are running iOS 12.2 and above).

This provides a size impact estimation of **800 KB**.

_These calculations were performed in February 2021 using Xcode 12.4 with iProov Biometrics SDK 8.1.1._

## What is module stability?

[Module stability](https://swift.org/blog/abi-stability-and-more/) is a feature introduced with Swift 5.1 which means that frameworks can be consumed by any version of the Swift compiler.

Prior to the introduction of module stability, the version of Xcode/Swift used to compile iProov (or any other binary framework) was version-locked to the exact version of Xcode/Swift used to consume the framework (i.e. the version that you, the developer, use to build your app).

You would typically see a compiler error such as:

```
Module compiled with Swift 5.0 cannot be imported by the Swift 5.1 compiler
```

The only way to resolve this error would be for the framework vendor to provide a new version of their framework, compiled against the new compiler version.

With module stability, this is no longer necessary, as frameworks can be consumed by Swift 5.1 and above, regardless of compiler version.

## Does iProov support module stability?

Yes, in SDK v7.2.0 and above.

## Why does iProov require workarounds for Cocoapods/Carthage?

To enable module stability for a specific framework, one must enable the "Build Libraries for Distribution" option in Xcode at compile-time. This ensures that Xcode enables the necessary settings for module stability, including generation of the `.swiftinterface` files.

Since iProov SDK v7.2.0, this option is enabled at compile-time on our build machines.

However, iProov's framework dependencies (KeychainAccess, Socket.IO & SwiftyJSON) are all built from source on _your_ machine, this option must be enabled when compiling your app.

Unfortunately neither Cocoapods nor Carthage currently support this behaviour, therefore it must be enabled manually via workarounds.

You can track the development of this feature for Cocoapods [here](https://github.com/CocoaPods/CocoaPods/issues/9148) and for Carthage [here](https://github.com/Carthage/Carthage/pull/2881).

## Help! I'm getting a Carthage error about "Incompatible Swift version"

When installing iProov via Carthage, you may end up with an error similar to the following:

```
Incompatible Swift version - framework was built with 5.1.2 (swiftlang-1100.0.278 clang-1100.0.33.9) and the local version is 5.2.4 (swiftlang-1103.0.32.9 clang-1103.0.32.53).
```

**This error is wrong!** The fact that iProov was built with a different version of the Swift compiler is actually perfectly fine, as we support module stability. However, Carthage is overly strict with version checking which causes this false-positive error. This has been [an issue for over a year](https://github.com/Carthage/Carthage/issues/2887) with Carthage, and has still not been fixed.

This is one of the reasons we advise using Cocoapods for dependency management instead of Carthage. You may be able to find a workaround to skip the unnecessary version checks, or if you cannot use Cocoapods then you can do a manual installation of the framework directly into Xcode.

## Help! My app crashes on launch with `__abort_with_payload`

If you are using Cocoapods or Carthage, check you have applied the required workarounds to ensure that iProov's dependencies are built with the correct settings for modular stability.

If you are managing iProov's dependencies manually (not recommended), you must ensure they were built with the "Build Libraries for Distribution" option enabled.

If you continue to encounter issues, please [contact iProov](mailto:support@iproov.com).

## Does iProov support the new XCFramework format?

Yes. As of SDK v7.4.0 the framework is distributed both as an XCFramework and as "fat" dynamic framework. We recommend the use of the XCFramework.

Carthage users and our Xamarin bindings continue to rely on the legacy fat framework as these tools do not yet have proper support for XCFrameworks.

## Does iProov have plans to support Swift Package Manager?

We would love to support Swift Package Manager, and whilst the latest version of SPM does now (at last!) support binary targets, there are still major obstacles to be overcome in terms of dynamically linking binary targets to their dependencies. We are still working on a solution... watch this space!

In the meantime we recommend Cococapods for the simplest installation.

## Whilst developing, can I use iProov from the iOS Simulator?

Whilst the iProov SDK is distributed with the i386 and x86_64 architectures to allow your app to continue to be built to run on the simulator, it is not possible to actually run an iProov claim in the simulator.

The simple reason for this is because the iProov SDK requires access to the camera in order to capture imagery, and the iOS Simulator has no access to the camera.

We are looking at providing a fake camera input in a future SDK update to allow simulation of a dummy iProov claim. For the time being, if you attempt to iProov from the simulator, you will get a `cameraError`.

## Does iProov support SwiftUI?

Yes

## Help! I get "unknown attribute" errors when attempting to build my app on Xcode 11.3 or earlier

If attempting to use the latest iProov SDK versions in Xcode 11.3 or earlier, you will get compiler errors such as:

- `Unknown attribute '_inheritsConvenienceInitializers`
- `Unknown attribute '_hasMissingDesignatedInitializers`

This is due to these being new attributes which are not supported in older Xcode versions.

We strongly advise upgrading to the latest version of Xcode, however if that is not possible for whatever reason, the following workaround can be applied to strip the offending attributes from the SDK at build-time:

1. Edit the Scheme(s) used to build your app.

2. Under the "Build" section, select "Pre-actions".

3. Press the + button at the bottom left of the pane and select "New Run Script Action".

4. Next to "Provide build settings from", select your app target.

5. Add the following script:

	```
	# Cocoapods
	if [ -d "${PROJECT_DIR}/Pods/iProov" ]; then
		find ${PROJECT_DIR}/Pods/iProov/iProov.xcframework -type f -name '*.swiftinterface' -exec sed -i '' s/'@_inheritsConvenienceInitializers '// {} +
		find ${PROJECT_DIR}/Pods/iProov/iProov.xcframework -type f -name '*.swiftinterface' -exec sed -i '' s/'@_hasMissingDesignatedInitializers '// {} +
	fi
	
	# Carthage
	if [ -d "${PROJECT_DIR}/Carthage/Build/iOS/iProov.framework" ]; then
	    find ${PROJECT_DIR}/Carthage/Build/iOS/iProov.framework -type f -name '*.swiftinterface' -exec sed -i '' s/'@_inheritsConvenienceInitializers '// {} +
	    find ${PROJECT_DIR}/Carthage/Build/iOS/iProov.framework -type f -name '*.swiftinterface' -exec sed -i '' s/'@_hasMissingDesignatedInitializers '// {} +
	fi
	```

6. You should now be able to build your app successfully.

## Help! I get an error when attempting to distribute my app: "IPA processing failed"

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

## Help! I get an error when running my app: `dyld: Symbol not found: ...`

If iProov's dependencies are not built with the "Build Libraries for Distribution" option enabled, you will get `dyld` errors when running your app.

A typical error in this case is as follows:

```
dyld: Symbol not found: _$s8SocketIO0A11ClientEventO10disconnectyA2CmFWC

  Referenced from: /Users/me/Library/Developer/CoreSimulator/Devices/117048E7-4BE7-418B-AE3F-49C833078BF7/data/Containers/Bundle/Application/3BE3039D-3F9C-4249-9F17-4896DE96D7CA/MyApp.app/Frameworks/iProov.framework/iProov
  Expected in: /Users/me/Library/Developer/CoreSimulator/Devices/117048E7-4BE7-418B-AE3F-49C833078BF7/data/Containers/Bundle/Application/3BE3039D-3F9C-4249-9F17-4896DE96D7CA/MyApp.app/Frameworks/SocketIO.framework/SocketIO
 in /Users/me/Library/Developer/CoreSimulator/Devices/117048E7-4BE7-418B-AE3F-49C833078BF7/data/Containers/Bundle/Application/3BE3039D-3F9C-4249-9F17-4896DE96D7CA/MyApp.app/Frameworks/iProov.framework/iProov
```

The solution for this is to ensure that "Build Libraries for Distribution" is enabled when building iProov's dependencies (including SocketIO).

If you are using Cocoapods or Carthage you should make sure you have applied the module stability workarounds to your Podfile, or the `carthage build` command. See the [installation instructions](https://github.com/iProov/ios#-installation) for further details.

## Can I use iProov from React Native/Xamarin/Cordova/Flutter/etc?

We currently support [Xamarin](https://github.com/iProov/xamarin) and [Flutter](https://github.com/iProov/flutter). Follow the links to learn more.

At this point in time, we do not currently officially support any other cross-platform development platform. If you wish to express an interest in iProov being made available on other platforms, we'd love to hear from you! Please contact [support@iproov.com](mailto:support@iproov.com).

## Does the iProov SDK support bitcode?

Yes, the SDK has full support for bitcode.

## Does the iProov SDK support landscape orientation?

No. The iProov SDK currently only supports portrait orientation.

## Does the iProov SDK run on iPad?

Yes, the SDK will run on iPad, however you should take special care around multitasking (Slide Over/Split View). There are two important side-effects to consider when an iPadOS app allows multitasking:-

1. When multitasking is enabled, the conventional rules around auto-rotation and orientation do not apply. All interface orientations are supported, and this is a problem as the iProov SDK does not support landscape orientations.
2. Also, iPadOS does not allow camera access whilst an app is multitasking.

To disable multitasking, you must either:

1. Set `UIRequiresFullScreen=YES` in your `Info.plist`, or
2. Remove one or more orientations from `UISupportedInterfaceOrientations~ipad` (you must not remove `UIInterfaceOrientationPortrait`)

This behaviour will be improved in a future SDK upgrade with the detection of multitasking being enabled and an appropriate error being raised.