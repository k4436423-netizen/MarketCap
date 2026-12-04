# MarketCap Android
Independent native Java Android demo, not affiliated with CompaniesMarketCap.

## Build on GitHub (no Android Studio required)
1. Create a GitHub repository. Extract this ZIP and upload its contents, including the hidden `.github` directory, at repository root. GitHub web upload may omit hidden directories; create `.github/workflows/build.yml` manually if necessary using the included file content.
2. Open Actions, enable workflows if prompted, choose Build Android APK, then Run workflow (or push a commit).
3. After a successful run, download the MarketCap-APK artifact, unzip it, and install app-debug.apk on Android (allow installation from the chosen source if prompted).

Local build: JDK 17, Android SDK 35, Gradle 8.9; run `gradle :app:assembleDebug`. No Gradle wrapper included. Debug APK is not a production-signed release.

## Demo versus live
All company metrics, daily changes, and exchange rates are hardcoded illustrative samples in MainActivity.java. Charts are synthetic. Country/industry totals are computed from the sample companies only. No internet permission or network requests are included. Refresh settings are saved preferences only. The app saves watchlist and theme locally using SharedPreferences.

For live integration, obtain a licensed provider covering global equities and all required metrics, including historical series and FX. Replace the hardcoded arrays with a typed repository and asynchronous HTTP client, add INTERNET permission, normalize currencies and units, preserve missing values, display source and timestamps, implement caching and rate limits, and use a backend for secret API keys. Do not scrape or redistribute CompaniesMarketCap data without permission. No live provider has been selected or implemented.

## Verification
Source package only; Android compilation and device testing have not been performed in this environment. The native UI approximates the approved prototype; company logos use letter tiles and charts are simplified. Five currencies are included in the demo. The ten pages and ten ranking metrics are implemented in Java.
