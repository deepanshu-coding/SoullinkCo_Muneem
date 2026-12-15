SoulLinkCo Muneem (Android)
An Android application that runs soullinkco_muneem.html inside a WebView. The HTML file is located at:

app/src/main/assets/index.html
How to Build the APK
1. Push this project folder to a new GitHub repository. Ensure that app/ and .github/ are visible in the repository root.
2. Open GitHub → Actions → Build Android APK.
3. The workflow runs automatically after a push. Alternatively, select Run workflow to trigger it manually.
4. Once the workflow completes, open Artifacts and download SoulLinkCo-Muneem-APK.
5. Extract the ZIP file and install app-debug.apk on your Android phone.
To update the HTML: Replace app/src/main/assets/index.html with the updated HTML file and push the changes to GitHub. A new APK will be built automatically.
Automatic Reading (SMS / UPI / Email)
- First launch: The app requests SMS permission. Grant permission when prompted.
- Notification access: Open the Auto-capture page and tap Allow SMS and notification access. Enable both permissions.
- Enable notification access manually: Go to Android Settings → Notification Access → SoulLinkCo Muneem → ON. This allows the app to read notifications from UPI apps and email apps such as Gmail and Outlook.
Android 13+ – Restricted Settings
Sideloaded APKs may be blocked from accessing notification permissions.

To resolve this:
1. Open Settings → Apps → SoulLinkCo Muneem.
2. Tap the three-dot menu (⋮) in the top-right corner.
3. Select Allow restricted settings.
4. Return to the app settings and grant notification access.
Important: SMS and notification access are sensitive permissions. The app should read only the information necessary for its intended auto-capture functionality.
