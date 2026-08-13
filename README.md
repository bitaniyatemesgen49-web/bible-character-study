# Bible Character Study — Android App v2

A mobile Bible character study app based on the uploaded worksheet.

## v2 features
- Home dashboard
- Bible character library with search
- Quick-start studies for Peter, Paul, David, Moses, Esther, Ruth, Mary, Joseph, Daniel, Abraham, Hannah and Nehemiah
- Favorites
- Full 8-part character study worksheet
- Multiple saved studies stored locally on the phone
- Open/delete saved studies
- Bible reading starter passages/references
- Print / Save as PDF from the Android print dialog
- Offline asset-based WebView app

## Build APK
Open this project in Android Studio, sync Gradle, then choose **Build > Generate App Bundles or APKs > Generate APKs**.

Debug APK output:
`app/build/outputs/apk/debug/app-debug.apk`

Or from the project directory:
`./gradlew assembleDebug`

The app uses no external network connection for its core features.
