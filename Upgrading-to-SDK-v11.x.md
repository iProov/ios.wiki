### Deployment Target

SDK v11 drops support for iOS 11 and now only supports iOS 12+.

### Certificates option

Certificates are now passed as a `String` array instead `Data` array. It contains the certificate's Subject Public Key Info as SHA-256 hash. Please see the [readme](https://github.com/iProov/ios#certificate-pinning) on instructions for how to configure this.

### Pose control options have been removed

The deprecated pose control options `maxYaw`, `maxPitch` and `maxRoll` have now been removed.

### Failures change to Errors

From 11.x, the two failure reasons `user_timeout` and `not_supported` will be received as Errors as `IProovError`, since they both represent an incompletion of the scan, which is more suited to Errors.

### New failure reason

`multiple_faces` has been added as a new Failure Code in LA. Translations are provided as usual.
