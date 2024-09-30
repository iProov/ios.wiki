## Upgrading to v12.1.0

This version adds a new `IProovError` case called `consentRequired` which can be used in your callback like so:

```
case let .error(error):
    switch error {
    case .consentRequired:
        // act on consentRequired error
    default:
        // handle default case as desired
    }
```

## Upgrading to v12.0.0

### Deployment Target

SDK v12 drops support for iOS 12 and now only supports iOS 13+.

### Objective-C integrations can now cancel

It is now possible to cancel the SDK programmatically from your app when using Objective-C like so if you keep a reference to `IPSession`:

```
session = [IProov launchWithStreamingURL: /* your URL */
                                   token: /* your token */
                                 options:[IPOptions new]
                              connecting:^{
    } connected:^{
    } processing:^(double progress, NSString * _Nonnull message) {
    } success:^(IPSuccessResult * _Nonnull result) {
    } canceled:^(enum IPCanceler canceler) {
        NSLog(@"received canceled");
    } failure:^(IPFailureResult * _Nonnull result) {
    } error:^(NSError * _Nonnull error) {
    }];
    
...

BOOL hasCanceled = [session cancel];

```