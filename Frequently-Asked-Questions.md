### How can I translate the SDK/customize the strings?

Please consult our dedicated [Localization Guide](https://github.com/iProov/ios/wiki/Localization).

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

When you distribute your app you must remove the simulator architectures. Cocoapods will automatically do this for you (one of the reasons we recommend Cocoapods!) but you can also do this manually by adding a "Run Script" build phase in Xcode as the final step, with the following code:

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

> NOTE: Ensure you add this script phase _before_ embedding frameworks, to avoid code signing failures.