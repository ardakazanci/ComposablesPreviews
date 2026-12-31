# Jetpack Compose Previews with PreviewParameterProvider

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/ComposablesPreviews?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

One preview function that shows four variations of a button: primary and secondary, with an icon or with text only.

## How it works

```kotlin
class CustomButtonConfigProvider : PreviewParameterProvider<CustomButtonData> {
    override val values = sequenceOf(
        primaryIconButton, secondaryIconButton, primaryTextButton, secondaryTextButton
    )
}
```

Android Studio calls the preview once for each value. Each value is a `CustomButtonData`, a `fun interface` with a `@Composable` function, so the configuration can read colors from `MaterialTheme`.

## Run it

Open the project in Android Studio, go to [`MainActivity.kt`](app/src/main/java/com/ardakazanci/composablespreviews/MainActivity.kt) and switch to the split or design view. The app itself shows an empty screen, because the sample is about the previews.

## License

[MIT](LICENSE)
