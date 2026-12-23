# S9 Studio Personal

A mobile-first personal finance, career, work-task, habit, rewards and yearly-goal tracker.

## Current prototype features
- Daily transactions with income/expense types, categories, dates and notes.
- Monthly/yearly/all-time category spending review and charts.
- Monthly job revenue history and growth chart.
- Work tasks/projects with due dates and completion tracking.
- Custom habits with frequency, target completions, streaks, milestone days, optional medals and a personal gift/reward.
- Yearly goals with target dates and gifts, shown in a calendar.
- Local device storage and JSON backup/restore.
- Currency code can be changed in Settings (default: EGP).

## Build an APK with GitHub Actions
This repository includes `.github/workflows/build-apk.yml`.

1. Create a new GitHub repository (for example, `s9-studio-personal`).
2. Upload the contents of this project folder to the repository. Make sure `.github/workflows/build-apk.yml` is included and the default branch is named `main`.
3. Open the repository on GitHub and select **Actions**. If GitHub asks, enable workflows for the repository.
4. Select **Build APK** in the workflow list, then choose **Run workflow** and run it on `main`.
5. Wait for the workflow run to finish successfully. Open that run and find **Artifacts** near the bottom.
6. Download `s9-studio-personal-debug-apk`. Unzip it to get `app-debug.apk`.
7. Transfer `app-debug.apk` to your Android phone and open it to install. You may need to allow your browser or file manager to install unknown apps.

The workflow also runs automatically whenever you push changes to the `main` branch. It uses GitHub Actions, Java 17, Gradle 8.9 and Android SDK 35. The uploaded APK artifact is retained for 14 days.

## Build locally with Android Studio
1. Install Android Studio (current stable) and its Android SDK Platform 35.
2. Open this folder (`s9-studio-personal`) in Android Studio.
3. Allow Gradle sync to complete.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location, normally `app/build/outputs/apk/debug/app-debug.apk`.

## Data and privacy
All entries are stored locally in the app's WebView storage on this device. There is no account, cloud sync, bank connection or automatic price comparison. Export a JSON backup from Money > Settings before clearing app data or uninstalling.


## Version 2.0 enhancements
- S9 Studio logo in the app header and launcher icon.
- Habit reward photos selected from the Android gallery, shown in habit cards, medals, and estimated calendar milestone dates.
- Career revenue automatically creates/updates a matching income entry in the financial ledger.
- Daily, monthly, and yearly expense frequency labels.
- Saved expense templates with quick-fill buttons for repeat purchases.
- Item/brand spending breakdown for the selected month, year, or all-time period.
- Android WebView gallery file chooser support.

Expense frequency is a label for the planned pattern. Purchases are recorded only when the user saves them; no future expense is automatically charged or created.


## Updating an existing GitHub repository
Extract the ZIP, open the inner `s9-studio-personal` folder, and upload its contents (including `.github`) to the existing repository root. Commit the replacement files to `main`; the workflow will run on the push.

## Existing app data and APK signatures
The app keeps its records in on-device WebView storage. Export a JSON backup from Settings before replacing the installed APK, and verify the backup file exists before uninstalling anything. Debug APKs built on separate hosted runners may have different debug signing certificates; if Android reports a signature conflict, do not uninstall until the backup has been confirmed.
