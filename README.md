# My Daily Dashboard — first prototype

This is the first mobile-friendly prototype for your Android dashboard.

## What works in this prototype
- Five sections: Home, Images, Calendar, News and Settings.
- Add image categories and import pictures from your phone.
- Photos and category choices are saved in this browser on this device.
- Monthly calendar display and month navigation.
- Choose Canadian and US news sources.
- Reserved bottom advertising area.
- Installable web-app shell when hosted over HTTPS.

## What is not connected yet
- Live Google/Samsung/Outlook calendar access.
- Live news headlines and article feeds.
- Guaranteed 5:00 AM background refresh.
- Ad network / revenue.
These need the native Android implementation or additional service integrations. The current calendar and news sections are clearly marked as prototype features.

## Try it on your Android phone
1. Extract this ZIP using your phone's Files app.
2. Open `index.html` with Chrome to try the interface. (Some browser features, including install/offline support, require HTTPS hosting.)
3. To install it like an app, the project must first be hosted over HTTPS. One phone-friendly route is to create a GitHub account, upload these files to a repository, enable GitHub Pages, then open the Pages address in Chrome and choose **Add to Home screen** / **Install app**.

## Next development stage
Convert this prototype into a native Android app (Kotlin + Jetpack Compose), then add Android calendar permissions, scheduled background refresh, RSS/news integration and an optional ad SDK. A native APK build will require a cloud build service or an Android build environment; this ZIP is not itself an APK.
