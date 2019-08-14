# Built-in localizations

The SDK ships with localized strings for the following locales:

|  [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) | Locale |
|:-----:|:-----:|
| `en` | English |
| `nb` | Norwegian Bokmål |
| `nl` | Norwegian Nynosk |
| `nn` | Dutch |
| `tr` | Turkish |

The default locale is English, however if the user's device is set to one of the other supported languages, that language will be used instead.

# Forcing locale

If you would rather force the SDK to use a specific locale, you can do so by setting the relevant [iProov SDK option](https://github.com/iProov/ios#-options) and passing the ISO 639-1 code:

```
let options = Options()
options.ui.locale = Locale(identifier: "en") // Custom locale ISO code

IProov.launch(token: token, options: options, callback: { ... }
```

# Custom translation

If you wish to offer the SDK in a language not supported by iProov, you can create your own `Localizable.strings` entries and override the iProov strings.

For reference, you can find the English language strings file here: [`Localizable.strings`](https://github.com/iProov/ios/blob/master/Localizable.strings).

> Each iProov string is prefixed with `"IProov_"` to avoid collisions with any existing strings in your app.

# Further information

Feel free to [contact us](mailto:support@iproov.com) to discuss your localization needs in more detail, or how you can contribute your translations to be packaged with the iProov SDK.