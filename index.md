RANGLUME: COLOUR MEMORY
Privacy Policy for Ranglume: Colour Memory
Effective / Last Updated Date: 15 December 2026
Application Package: com.karanbhatia.colourmemorychess (displayed in-app as Ranglume)
Developer: Karan Bhatia
At a Glance

Developer-controlled data collection: Ranglume: Colour Memory does not require an account, does not ask for personal information, and does not transmit data to developer servers or analytics/ad services.
Local settings only: Only six non-personal app preferences are saved locally on your device. Active game boards, scores, and move history stay in temporary memory during play and are not saved as persistent history.
No internet permission: The App does not request Android's INTERNET permission. Tapping Privacy Policy on the Home screen opens this webpage in your device's external web browser.
OS backup & platform behaviour: If Android Backup or Device Transfer is enabled on your device, Android/Google backup services may back up or transfer your local settings file according to your device and Google Account settings.
1. Scope and Developer Identity #

This Privacy Policy describes how the Android mobile application Ranglume: Colour Memory (displayed in-app as Ranglume, referred to in this policy as “the App”) handles information on your device.

The App is published by Karan Bhatia. This policy also applies to this static Privacy Policy webpage hosted at https://kbkary-lab.github.io/colour-memory-chess-privacy/.

2. Preferences Stored Locally on Your Device #

To remember your choices between app launches, the App stores six non-personal settings locally inside its private Android Jetpack DataStore file (datastore/user_settings.preferences_pb):

Setting	Stored Key	Default Value	Purpose
Sound Effects	sound_enabled	Enabled (true)	Controls whether local sound effects play during UI and board interactions.
Haptics	haptics_enabled	Enabled (true)	Controls whether tactile vibration feedback plays on supported devices using Android's VIBRATE permission.
Reduced Motion	reduced_motion	Disabled (false)	Minimizes peg animations, screen transitions, and ambient backdrop particle effects.
Colour Assist	colour_assist	Disabled (false)	Displays distinct geometric symbols alongside colour names on the target indicator and revealed pegs.
Selected Level	selected_level	Level 3	Remembers your last selected level in Level Select (Levels 1–3 in Solo mode; Level 3 in VS Computer mode).
Selected Visual Theme	selected_theme	DEFAULT (Royal Mahogany)	Remembers your chosen visual theme: Royal Mahogany, Enchanted Forest, Midnight Rain, Deep Ocean, Crystal Stream, or Cozy Hearth.
These six entries contain configuration choices only. The App does not store names, email addresses, contacts, device identifiers, advertising IDs, or location data, and does not use SharedPreferences, local SQL/Room databases, or external storage files.

3. Temporary In-Memory Gameplay State #

All active gameplay and match state—including peg positions, target colours, player and computer scores, combos, move counts, accuracy percentages, the computer opponent's observations of revealed pegs during a round, and temporary session or UI deduplication identifiers—is kept in temporary device memory (RAM) and short-lived Android UI/navigation state during play. Temporary gameplay and round-summary results state (such as final score, opponent score, move counts, accuracy, best combo, and pegs collected) may remain in memory and Android UI/navigation state while the Results screen is displayed.

The App does not maintain persistent match history, career statistics, high-score tables, or leaderboards, and does not write match records to disk or transmit them off your device. Temporary gameplay and results state is cleared when replaced by a new round or navigation flow, and is disposed of when the relevant app session ends (for example, when the App task or process is closed).

4. Network Access, Permissions, and Technical Limitations #

The App declares only the standard android.permission.VIBRATE permission (used solely for haptic feedback when Haptics is enabled) and a package-visibility <queries> entry for external https browser links. The App does not request android.permission.INTERNET or ACCESS_NETWORK_STATE, contains no HTTP clients or embedded WebViews, and requests no sensitive runtime permissions (such as location, camera, microphone, contacts, notifications, or storage).

What the absence of internet permission does and does not guarantee
Because the App does not request internet permission, the App's own code cannot initiate direct network connections to developer servers or third-party endpoints. However, the absence of internet permission inside the App binary does not prevent network activity performed outside the App by your operating system, app store, or browser:

Android Backup Services: If Android Backup is enabled in your device and Google Account settings, the Android operating system may transmit backed-up preference data to Google's backup servers outside the App's direct control (see Section 5).
Google Play & OS Diagnostics: Depending on your Android and Google Play settings, Google Play Services and the Android OS may collect or transmit standard store, update, or stability telemetry (such as Android Vitals crash/ANR diagnostics) independently of the App.
External Browser Navigation: Opening the Privacy Policy link from the Home screen hands the static policy URL to your device's web browser, which uses its own network permission to load this page (see Section 6).
When an internal error occurs (such as a settings read/write issue or failure to launch a browser), the App may write a brief technical warning to Android's on-device system log (logcat). These log entries contain no personal information, URLs, or gameplay records, and the App itself never transmits them off your device.

5. Android Backup and Device-to-Device Transfer #

The App supports Android's built-in backup and device transfer framework (android:allowBackup="true"). In the App's backup configuration (backup_rules.xml for Android 11 and earlier; data_extraction_rules.xml for Android 12 and later), cloud backup and device-to-device transfer are scoped specifically to the local preferences file: datastore/user_settings.preferences_pb.

If Android Backup or device-to-device transfer is enabled on your device, Android and Google backup services may automatically back up your six saved preferences to your Google Account or transfer them to a new device during setup. Backup availability, retention, and deletion are controlled by Android, your device manufacturer, and applicable Google Account settings (and subject to their respective backup policies), rather than by the App. The developer has no access to your backups.

6. Static Privacy Policy Link & Webpage Hosting #

The App's Home screen provides a Privacy Policy button. Tapping it launches an external web browser installed on your device (via an Android ACTION_VIEW / CATEGORY_BROWSABLE intent) to open this static webpage hosted on GitHub Pages at: https://kbkary-lab.github.io/colour-memory-chess-privacy/.

App Data Handling: The App itself does not append query parameters, user identifiers, local preferences, or gameplay values to the URL, does not perform web requests itself, and does not receive web server access logs. Standard Android intent handling may notify the chosen browser of the launching app package, and the visited link may appear in your browser history according to your browser settings.
Webpage Hosting (GitHub Pages): Separate from the Android App's own data handling, when your browser requests this webpage, the hosting provider (GitHub Pages) may process technical request information—including your IP address and browser information (such as user-agent and standard HTTPS request metadata)—to deliver and secure the webpage, subject to GitHub's own hosting and privacy practices.
7. Advertising, Analytics, Accounts, and Third-Party SDKs #

Based on the App's source code and resolved release dependencies:

No Advertising: The App displays no advertisements, includes no ad network SDKs, and does not access the Android Advertising ID.
No Analytics or Tracking SDKs: The App contains no analytics, telemetry, user-profiling, or third-party crash-reporting SDKs.
No User Accounts or Backend Servers: The App offers no account registration, login, cloud saves, social features, or in-app purchases, and communicates with no developer-operated backend.
Self-Contained Policy Page: This Privacy Policy webpage is static HTML with embedded styling. It loads no third-party scripts, analytics tools, advertising trackers, fonts, or external CDN resources.
8. Managing and Deleting Your Locally Stored Preferences #

You can remove the App's locally stored preferences from your device at any time:

Clear App Storage: Open Android Settings → Apps → Ranglume → Storage & cache → Clear storage (wording may vary by Android version or device manufacturer) to reset all six stored preferences on the device.
Uninstall the App: Uninstalling Ranglume removes the local user_settings.preferences_pb file from that device's internal app storage.
Important Note Regarding Backups: Clearing app storage or uninstalling the App removes only the local copy stored on that device; it does not delete existing backup copies that Android Backup or device transfer may have previously created or synced to your Google Account or another device. Backup availability, retention, and deletion for those backup copies are controlled by Android, your device manufacturer, and applicable Google Account settings, where you can manage or disable device backup settings.

9. Children’s Privacy and Intended Audience #

Ranglume: Colour Memory is intended for adults aged 18 and over. It is not designed for, directed to, or intended for use by children.

Within the Android App itself, Ranglume: Colour Memory includes no user accounts, text input fields, social features, advertisements, analytics SDKs, or developer-operated backend servers, and the App itself is not built to collect or transmit personal information from anyone.

Separate from the App’s on-device functionality, if someone voluntarily emails the contact address listed in Section 11, the sender’s email address, message contents, and any information included in that message are processed outside the App by the email services used to transmit and receive that correspondence. If a parent or guardian believes a child has voluntarily sent personal information by email, they may contact the developer at the Section 11 address to inquire about that correspondence.

10. Changes to This Privacy Policy #

If future updates to Ranglume: Colour Memory introduce new storage, permissions, online features, or third-party services, this Privacy Policy will be updated before those changes take effect and the Effective / Last Updated Date at the top of this page will be revised accordingly.

11. Contact #

If you have questions about this Privacy Policy or how Ranglume: Colour Memory handles local settings on your device, please contact:

Developer: Karan Bhatia
Email: kbkary@gmail.com
Ranglume: Colour Memory · Privacy Policy
