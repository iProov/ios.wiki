## Upgrade Guide

### Upgrading from v6 to v7

iProov v7 is a significant overhaul, and provides many new features, removes old features, and has breaking API changes.

Please consult the [changelog for this release](https://github.com/iProov/ios/releases/tag/7.0.0-beta1) for further information about the changes in this release.

Follow the following steps to upgrade your app from v6 to v7:

1. **If you are upgrading from v6.2.1 or earlier:** You first need to remove the workaround for Socket.IO-Client-Swift being compiled in Swift 3.x. You should **delete** the following code from your `Podfile`:

```
post_install do |installer|
    installer.pods_project.targets.each do |target|
        if target.name == 'Socket.IO-Client-Swift'
            target.build_configurations.each do |config|
                config.build_settings['SWIFT_VERSION'] = '3.2'
            end
        end
    end
end
```

2. **If you are currently using `verify(withServiceProvider...)` or `enrol(withServiceProvider...)`:** ...Which you should not be doing in any production apps! You now need to call the iProov REST API yourself to obtain tokens, rather than relying on the SDK to do this for you. We have available sample Swift/Alamofire code to do this for both the new [Orchestration API](https://github.com/iProov/ios/blob/nextgen/Sample%20Code/OrchestrationAPIClient.swift), as well as [API v2](https://github.com/iProov/ios/blob/nextgen/Sample%20Code/APIV2Client.swift) if you wish to continue with a purely on-device demo.

3. Upgrade your `IProov` method calls to use the new public API. All calls should now be changed to `IProov.launch(token: token, animated: true, callback: { (status) in ... }`. See the README for more information on this.

4. **If you are using any `IProovConfig` options:** Update any use of `IProovConfig` to use the new `Options` struct instead. The commonly-used options are still there, however they are now better organised into sub-structs. Consult the README for more information on available options.

5. **If you make use of a custom `baseURL`:** Instead of setting a base URL, you should now pass a `streamingURL` (for Socket.IO streaming) when launching iProov, with `IProov.launch(streamingURL: "https://yoururl.com", token: ...)`.

4. Adapt your user interface to handle the asynchronous nature of iProov v7. You can implement your own streaming progress UI, or allow the user to continue with activities whilst the capture streams in the background. Consult the Waterloo Bank sample app to see a simple example of using [MBProgressHUD](https://github.com/jdg/MBProgressHUD) to provide a similar UX to iProov v6.

### Upgrading from v5 to v6

If you are upgrading from a previous version of iProov, please note the following:-

1. iProov is no longer distributed as a Git submodule, please use Cocoapods instead. Cocoapods allows much easier integration with your project, simpler integration with other libraries, and better distribution and version management.

2. iProov is only compatible with Swift 4+ and Objective-C in Xcode 8. Please upgrade your project to Swift 4 before upgrading to iProov 6.x.

3. Before upgrading your project, please remove iProov.framework, GPUImage.framework and SSKeychain.framework from your project, as all dependencies will now be handled automatically by Cocoapods.

4. Please follow the “Installation” steps in the previous chapter to integrate Cocoapods with your project (if you haven’t already) and install iProov 6.x in your Xcode project.

5. The public APIs of iProov have changed, and you will need to update your iProov method calls. Please consult the guide below for the new public iProov methods. The new APIs have been designed to be more Swift 3-like, make better use of Swift language features and conventions, as well as being easier to use. We always try and avoid making breaking API changes, however with the release of Swift 4 and iProov 6.0 we have taken this opportunity to fully modernise our API.