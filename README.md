# S.A.F.E. Project - Samsung Android FOSS Environment
Shed the bloat. Shield your data. Switch to FOSS. (Work in progress)

## Instructions to build a S.A.F.E., the Samsung Android FOSS Environment ->

Samsung devices offer some of the best mobile hardware available today, but their stock software/UI comes loaded with proprietary bloatware, invasive telemetry, and hidden trackers. S.A.F.E. is designed to give you the best of both worlds: premium hardware paired with a clean, privacy-respecting software experience.

This project provides a comprehensive debloat script and a step-by-step setup guide to transform your stock OneUI device. Without the hassle of unlocking bootloaders or flashing custom ROMs, S.A.F.E. safely strips away OEM spyware and replaces closed-source applications with trusted, free, and open-source software alternatives.

By seamlessly integrating *Tracker Control* with this setup and deleting/debloating Google's applications and services, we effectively neutralize background tracking and silent data harvesting. Reclaim your digital privacy, extend your daily battery life, and take true ownership of your Samsung device. Get ready to use a smarter, safer, and fully untracked mobile phone.

### Packages that will be debloated when you run the script -->

- **android.autoinstalls.config.samsung ->** pre-installed system component on Samsung Android devices that facilitates the automatic installation of recommended or required apps during the initial device setup or after a factory reset. It functions as part of *Google's Play Auto Install (PAI) service*, where it reads a configuration file to pass a list of specific application package names to the system's package manager. This process allows manufacturers or carriers to suggest or enforce the installation of apps without permanently baking them into the device's core software.

- **com.android.apps.tag ->** developed by Google and part of the *Android Open Source Project (AOSP)*, this package handles one very specific job: interpreting `NFC (Near Field Communication)` tags. NFC is the short-range wireless tech that lets your phone do things like tap-to-pay, connect to smart devices, or scan a hotel card. It’s the same invisible tech that powers Android Beam (now deprecated), tap-to-pair accessories, and contactless transit.

- **com.android.avatarpicker ->** The *com.android.avatarpicker* package is the system app responsible for Android’s profile picture selection interface, allowing users to choose or change their avatar for device user profiles. **Google Account Sync (Android 15+):** On newer devices, it integrates with the Google Pixel Avatar App to allow users to sync their Android profile picture with their Google Account photo, ensuring consistency across the status bar and user switcher. Removing it may disrupt profile picture functionality.

- **com.android.backupconfirm ->** *com.android.backupconfirm* is a core Android system component that displays a confirmation dialog when a full backup or restore operation is initiated. It serves as a security measure to prevent silent data extraction by requiring explicit user authorization.

**Key functions include:**

**User Confirmation:** It pauses the process to ask the user to confirm if the requested full backup or restore is legitimate.
 
**Timeout Mechanism:** If the user does not respond within a designated interval (typically 30 seconds) or explicitly denies the request, no data is transferred.
 
**Trigger Events:** It is launched by system services when using ADB backup/restore, flashing custom recoveries, or performing factory data resets.

- **com.android.bips ->** *com.android.bips* is the system package for Android's `BuiltInPrintService`, which provides the Default Print Service functionality on Android devices. It enables users to discover and print to nearby printers via Wi-Fi, Wi-Fi Direct (P2P), and network protocols like `IPP` and `IPPS` without requiring third-party apps. The service handles printer discovery, certificate verification for secure connections, and manages print job queues. It is considered a standard system app and is often listed as safe-to-remove bloatware on devices like Samsung phones if printing features are not needed.

- **com.android.bluetoothmidiservice ->** The *com.android.bluetoothmidiservice* package provides the Bluetooth MIDI Service, a system-level Android service that enables Musical Instrument Digital Interface (MIDI) communication over Bluetooth and Bluetooth Low Energy (BLE). It allows Android devices to connect to external MIDI peripherals, such as keyboards or controllers, by managing the pairing and data transmission via the `MidiManager` API. Applications can use this service to open Bluetooth MIDI devices for reading and writing MIDI data, facilitating wireless connectivity for music production or control applications.

- **com.android.bookmarkprovider ->** The *com.android.bookmarkprovider* package is a system-level content provider on Android devices that centrally manages and stores web bookmarks. Its primary function is to allow multiple browser applications to access, modify, and share saved bookmark data through a standardized interface, preventing the loss of favorites when specific browsers are uninstalled. On many devices, this system component also facilitates the injection of pre-installed partner bookmarks via the related `com.android.providers.partnerbookmarks` service. This allows device manufacturers and mobile carriers to preload curated links for support pages, promotional services, or ecosystem apps directly into the user’s browser experience.

- **com.android.calllogbackup ->** The *com.android.calllogbackup* package is a built-in Android system component responsible for securely backing up and restoring your phone's call history. It operates in the background as part of the Android operating system (specifically within the `CallLogProvider` module) and performs the following functions:

**Cloud Syncing:** It syncs your incoming, outgoing, and missed call logs to your Google account (via Google Drive).

**Device Restoration:** When you upgrade to a new Android phone or factory reset your current one, this package is what pulls your saved call history from the cloud and restores it to your phone app.

**Differential Backups:** To save data and battery, the package compares your current call log with the last backup, identifying and uploading only the new calls while removing records of calls you've deleted.

**Note:** Because it is a core system function, you don't need to interact with it directly. It runs automatically when you have **Backup to Google Drive** enabled in your Android device settings.

- **com.android.cameraextensions ->** The ⁠*com.android.cameraextensions⁠* package is a core Android system component that allows third-party apps to use your phone's advanced camera features. Historically, only your phone's built-in camera app could use specialized features like Night mode or Portrait mode. If you took a photo directly inside an app like Instagram or WhatsApp, the quality was often lower because the app could only access a basic camera feed. This package acts as a bridge between your phone's hardware and third-party apps, granting them access to manufacturer-specific capabilities.

- **com.android.chrome ->** Google's Chrome Browser 

- **com.android.dreams.basic ->** `com.android.dreams.basic` is the built-in Android system package responsible for the Daydream feature, which functions as an interactive screensaver. It activates when the device is idle, docked, or charging, displaying customizable content such as a clock, photos, news, or color animations instead of a blank screen.

- **com.android.dreams.phototable ->** Android’s Photo Table screensaver — a feature that was part of Google’s older *Daydream* system (not to be confused with the now-retired VR platform). It’s designed to run while your device is idle, usually when it’s docked or charging, and displays a floating slideshow of photos across your screen.

- **com.android.egg ->** Android's Easter Egg.

- **com.android.externalstorage ->** `com.android.externalstorage` (specifically the `ExternalStorageProvider` service) is a system component responsible for managing access to the device's shared external storage (such as internal emulated storage and SD cards). It acts as a `ContentProvider` that allows apps to safely read and write files without direct file system access, primarily through the *Storage Access Framework (SAF)*. This ensures security by letting users grant specific URI permissions to apps rather than exposing all files globally.

- **com.android.hotwordenrollment.okgoogle ->** `com.android.hotwordenrollment.okgoogle` is a system application on Android devices responsible for enrolling and managing voice profiles to enable the *OK Google* or *Hey Google* hotword detection feature for the Google Assistant.

- **com.android.hotwordenrollment.xgoogle ->** `com.android.hotwordenrollment.xgoogle` is a system application on Android devices responsible for voice training and hotword detection for the Google Assistant. Its primary function is to manage the enrollment process where a user records their voice to create a unique voiceprint, allowing the device to distinguish the user's command from ambient noise or other speakers. Once enrolled, the app operates as a low-power background service that **continuously monitors audio input** for trigger phrases like *OK Google* or *Hey Google*. When the hotword is detected, it verifies the voice profile and activates the Google Assistant to execute hands-free commands, such as searching the web, making calls, or controlling smart home devices.

- **com.android.nfc ->** The `com.android.nfc` package serves as the foundational system component for Near Field Communication (NFC) on Android devices, managing the hardware interface and core communication protocols. It contains the *NfcAdapter class*, *NdefMessage class*, *NdefRecord class*, *Tag class*, *NfcManager class*. By utilizing these classes, Android devices can operate in Reader/Writer mode to interact with passive tags, Card Emulation mode to mimic payment cards or transit passes, and Peer-to-Peer (P2P) mode to exchange data with other NFC-enabled devices. 

- **com.android.ons ->** `com.android.ons` is the package name for the Opportunistic Network Service (OppNet) on Android devices. It functions as a background system component that scans for available networks and matches them with opportunistic subscriptions to provide data in areas with corresponding networks.

- **com.android.printspooler ->** `com.android.printspooler` is the core system service on Android devices responsible for managing and processing print jobs. It acts as an intermediary between applications and printers, handling data buffering, job queuing, and format conversion to ensure documents are sent to the correct printer in the proper order.

- **com.android.providers.partnerbookmarks ->** `com.android.providers.partnerbookmarks` is a system-level content provider in the Android operating system responsible for managing pre-installed browser bookmarks supplied by device manufacturers or mobile carriers. It enables partner bookmark injection, allowing these entities to preload specific website links into the user’s default browser to promote services, provide support resources, or integrate branded applications without requiring manual user input. While it helps create a curated out-of-box experience, this system component is often associated with bloatware because it introduces unwanted or redundant shortcuts that consume minimal system resources and clutter the user interface.

- **com.android.proxyhandler ->** `com.android.proxyhandler` is a factory-installed Android system service responsible for managing proxy configurations and handling network traffic routing for other applications. It works in conjunction with `PacProcessor` to intercept network connections and forward them to the appropriate proxy server based on Proxy Auto-Config (PAC) files or manual proxy settings.

- **com.android.sharedstoragebackup ->** It handles the backup and restoration of shared storage content, ensuring that media and documents are preserved during system backups.

- **com.android.traceur ->** `com.android.traceur` is a pre-installed Android system app that provides System Tracing capabilities, serving as a graphical frontend for the Perfetto framework to record device activity. Its primary function is to help developers profile, debug, and optimize app performance by logging detailed metrics on CPU usage, memory allocation, and system events into trace files. While the app is safe and legitimate, it is often targeted by users seeking to reduce battery drain or background resource usage, as continuous tracing can impact device efficiency. Most users can safely disable the app via Developer Options or ADB commands without affecting general phone operation, though doing so removes tools necessary for deep system diagnostics.

- **com.android.wallpaper.livepicker ->** `com.android.wallpaper.livepicker` is the system package for the Live Wallpaper Picker application on Android devices. Its primary function is to manage the selection and display of live wallpapers, allowing users to choose from stock live wallpapers, gallery images, and other installed live wallpaper services. The app acts as the interface for setting animated backgrounds on the home screen or lock screen. It is a standard, pre-installed component on most Android devices, developed by Google or device manufacturers like Samsung, Xiaomi, and OPPO, depending on the specific Android version and manufacturer skin (e.g., MIUI, One UI). While often small in size, it requires permissions to access media files to preview and apply wallpapers.

- **com.android.wallpaperbackup ->** `com.android.wallpaperbackup` is a system process responsible for backing up and restoring wallpaper settings and associated metadata on Android devices. Some users have reported it as a potential battery drain.

- **com.android.wallpapercropper ->** `com.android.wallpapercropper` is a system application on Android devices used to crop and resize images for setting as the phone's wallpaper. It handles the logic for adjusting image dimensions and aspect ratios to fit specific screen sizes, often incorporating parallax effects for dynamic wallpapers. The app is developed by various manufacturers, including *Google LLC*, *Samsung Electronics*, and *OnePlus Ltd.*, with versions tailored for different Android API levels (e.g., Android 10, 11, 16). It is considered safe to delete or debloat on rooted devices, as users can typically still set wallpapers using other system components like `com.samsung.android.app.dressroom` on Samsung devices.

- **com.aura.oobe.samsung ->** `com.aura.oobe.samsung` (and its regional variant `com.aura.oobe.samsung.gl`) is a pre-installed system package known as *AppCloud*, which serves as an ad-based app discovery platform integrated into Samsung’s Out-of-Box Experience (OOBE). Developed by **IronSource** (now owned by **Unity**), it promotes and silently installs sponsored applications during device setup or via background updates, often without explicit user consent or clear notifications. While Samsung classifies it as a system component for device personalization, security researchers and users frequently identify it as bloatware or adware due to its intrusive behavior, including:

 **Silent Downloads:** It utilizes the **DOWNLOAD_WITHOUT_NOTIFICATION** permission to install apps without alerting the user.

 **Privacy Concerns:** It collects sensitive data such as IP addresses, device fingerprints, and demographic information to serve targeted ads.

 **Rebranding:** It may appear under carrier-specific names like **Vodafone AppBox** or **AppCloud**, masking its underlying package identity.

 **System Conflicts:** It has been known to cause home screen errors and conflicts with the device launcher after software updates.

- **com.diotek.sec.lookup.dictionary ->** `com.diotek.sec.lookup.dictionary` is the package name for Dictionary for Samsung, an application exclusive to Samsung devices that allows users to manage dictionaries and look up words directly from the keyboard. The app enables *Touch Dictionary* functionality, letting users define unfamiliar words while typing by highlighting text. It supports 75 languages and allows users to download specific language dictionaries and manually insert new words into the database to improve text recognition.

- **com.facebook.appmanager ->** `com.facebook.appmanager`, also known as *Meta App Manager*, is a background system service on Android devices designed to manage and update Meta applications such as Facebook, Instagram, Messenger, and WhatsApp. It acts as a helper component that ensures these apps remain compatible with the device’s operating system by handling automatic updates, library synchronization, and crash diagnostics without requiring a user-facing interface. Users can typically disable it via Android settings if they prefer to manage app updates manually or wish to reduce background activity, as the main Meta apps will continue to function, albeit potentially without the same level of automated maintenance.

- **com.facebook.services ->** `com.facebook.services` (also known as *Meta Services*) is a pre-installed background package that supports the Facebook app and other related applications like Messenger, Instagram, and WhatsApp. Its primary functions include managing network connections, synchronizing data, and delivering push notifications to ensure these apps run smoothly and reliably. While it consumes some battery and data, disabling it may cause glitches, slower loading times, or missed notifications for Facebook-related apps. However, if you do not use these services, many users find it safe to disable or remove to improve standby battery life.

- **com.facebook.system ->** `com.facebook.system`, known as *Meta App Installer*, is a background system service pre-installed on many Android devices by manufacturers like Samsung and Xiaomi. Its primary function is to handle the download and installation of Meta apps (such as Facebook, Messenger, and Instagram) and their updates, often operating outside the Google Play Store to ensure apps remain synchronized and up-to-date. It can typically be disabled via Android settings or uninstalled using ADB commands, though doing so may disable automatic updates for pre-installed Meta apps.

- **com.google.android.adservices.api ->** `com.google.android.adservices.api` is a system API introduced in Android 13 that facilitates privacy-preserving advertising as part of Google's Privacy Sandbox initiative. It allows developers to access tools for targeted advertising, measurement, and user consent management without relying on cross-app tracking or persistent identifiers. The API is implemented as an APK (`com.google.android.adservices.api`) within the broader AdServices APEX module, which governs permissions and sandboxing for ad SDKs to prevent them from inheriting app permissions.

- **com.google.android.apps.carrier.carrierwifi ->** `com.google.android.apps.carrier.carrierwifi` is the package name for the Google Wi-Fi Provisioner app, a system application developed by *Google LLC* that provisions and manages carrier-implemented Wi-Fi network configurations on Android devices. Its primary function is to enable over-the-air (OTA) updates for Carrier Wi-Fi, a feature introduced in Android 9 that allows devices to automatically connect to carrier-offered Wi-Fi networks using encrypted IMSI for privacy. This helps improve connectivity in congested areas (like stadiums or underground stations) and offloads traffic from cellular networks. It is separate from the general Carrier Services app (which handles *RCS*, *VoLTE*, and *Wi-Fi Calling*), though both are part of Google’s effort to decouple carrier-specific features from the core Android OS.

- **com.google.android.apps.maps ->** Google Maps application.

- **com.google.android.apps.messaging ->** `com.google.android.apps.messaging` is the package name for *Google Messages*, Google's official messaging application for Android and Wear OS devices. The app serves as a unified platform that combines *SMS*, *MMS*, and *Rich Communication Services (RCS)* to facilitate modern texting conversations. Previously known as *Android Messages* or *Messenger*, the app has become the default messaging solution on many Android devices, replacing manufacturer-specific apps like Samsung Messages in various regions.

- **com.google.android.apps.restore ->** `com.google.android.apps.restore`, also known as Android Switch or Data Restore Tool, is an official Google application designed to securely copy data from one device to another.

- **com.google.android.apps.setupwizard.searchselector ->** `com.google.android.apps.setupwizard.searchselector` is a Google system app package that provides the Search Engine Selector interface on Android devices.  Its primary function is to allow users to choose a default search engine for the home screen search bar, a feature being rolled out in regions like the *European Economic Area (EEA)* to comply with the *Digital Markets Act (DMA)*.

**Key details include ->**

**Triggering the Screen:** Users typically see this selector during the initial device setup or when prompted by a notification; it can also be triggered manually via ADB commands (`adb shell pm enable com.google.android.apps.setupwizard.searchselector` followed by a reboot).

**Functionality:** It lets users switch the search provider (e.g., from Google to Bing or DuckDuckGo), which updates the search bar icon on the home screen accordingly.

**Configuration:** Users can later adjust their choice by navigating to *Pixel Launcher settings > Home screen search settings > Search engine*.

**Package Identity:** It is often referred to by its package name `com.google.android.apps.setupwizard.searchselector` and is distinct from the core Setup Wizard (`com.google.android.setupwizard`) that handles general device provisioning.

- **com.google.android.apps.tachyon ->** `com.google.android.apps.tachyon` is the internal package name for *Google Meet* (formerly *Google Duo*), the official video calling and conferencing app developed by Google LLC.

- **com.google.android.apps.turbo ->** `com.google.android.apps.turbo`, known as *Device Health Services*, is a system application that predicts battery life based on your usage patterns and monitors device health. It provides personalized battery estimates and tracks application usage to improve battery management and charging estimates.

- **com.google.android.appsearch.apk ->** `com.google.android.appsearch.apk` is a system module that provides *AppSearch*, a high-performance, on-device search solution for managing locally stored, structured data. It enables custom in-app search capabilities by offering APIs for indexing data and retrieving it via full-text search, even when the device is offline. The module is distinct from the *Google Search* app; it is an internal framework used by developers to build search features within their own applications rather than a standalone search engine for users.

- **com.google.android.as ->** `com.google.android.as` is the package name for *Android System Intelligence* (formerly known as *Device Personalization Services*), a built-in Google system app that runs on-device machine learning to power smart features.

 **Key functions include:**

 **Live Caption:** Automatically generating captions for audio and video.

 **Now Playing:** Identifying songs playing in the background.

 **Smart Reply:** Suggesting quick responses to messages.

 **Smart Text Selection:** Highlighting actionable text like addresses or phone numbers.

 **App Predictions:** Anticipating which apps you are likely to open next.

- **com.google.android.as.oss ->** `com.google.android.as.oss` is the package name for *Private Compute Services*, a core Android system service that enables on-device artificial intelligence features. It acts as a secure gateway for *Android System Intelligence* (also known as *AiAi*) to access network resources. The service facilitates features such as *Live Caption*, *Now Playing* (music recognition), and *Smart Reply* by updating machine learning models via secure, private paths using technologies like federated learning and private information retrieval. Because it handles sensitive on-device data, it is considered essential for these AI functionalities, and removing it may break or disable these features.

- **com.google.android.cellbroadcastreceiver ->** `com.google.android.cellbroadcastreceiver` is a pre-installed Android system app responsible for receiving, processing, and displaying *wireless emergency alerts* (WEA) and public safety messages broadcast by cellular carriers. It handles critical notifications such as AMBER alerts, presidential alerts, and severe weather warnings, ensuring they are presented to the user with the required sound and vibration based on regional regulations. The app operates by listening to cell broadcast channels on the network, using geofencing to verify if the device is within the affected area before displaying the alert. Disabling or removing it will prevent the device from receiving these notifications.

- **com.google.android.cellbroadcastservice ->** `com.google.android.cellbroadcastservice` is an Android system component responsible for receiving, decoding, and processing emergency alerts and public safety messages transmitted over cellular networks. It functions as the backend service that handles *CellBroadcast SMS* data, performing critical tasks such as geofencing to determine if a device is within a targeted alert area and managing message duplication checks.

**Key functions include:**

**Alert Reception:** Listening to cellular broadcast channels for incoming messages like WEA (Wireless Emergency Alerts), AMBER alerts, and severe weather warnings.

**Geographic Targeting:** Using device location data to ensure alerts are only displayed to users in affected areas, suppressing messages for devices outside the target zone.

**Message Processing:** Decoding the SMS protocol, verifying authenticity, and forwarding the processed intent to the *CellBroadcastReceiver app* for display on the user's screen.

**Offline Capability:** Operating independently of internet connectivity, ensuring alerts are received even when mobile data is unavailable or networks are congested during emergencies.

- **com.google.android.ext.shared ->** `com.google.android.ext.shared`, also known as *Android Shared Library*, is a system component designed to allow Android applications to share common code and APIs without bundling duplicate libraries within each app. This mechanism reduces device storage usage and enables apps to access newer Android features on older operating systems by providing a single, centralized instance of shared resources.

 **Key functions include:**

 **Code Sharing:** It acts as a shared library that apps can access, similar to how the Android Support Library works, preventing redundant code from occupying internal storage.

 **API Extension:** It supports extending managed APIs, allowing device implementations to preload updated *AOSP* (Android Open Source Project) implementations independently of the main OS update cycle.

- **com.google.android.federatedcompute ->** The `com.google.android.federatedcompute` package is a core Android module that enables aggregate machine learning and analytics across multiple devices. It facilitates federated learning and federated analytics, allowing the device to train machine learning models using personal data.

- **com.google.android.feedback ->** The `com.google.android.feedback` package is a system component responsible for handling bug reports, crash data, and user feedback sent from Android devices to Google and app developers. It powers the "Send feedback" tools found in Google mobile apps and the Android Beta Feedback app, allowing users to submit issue reports, feature requests, and logs.

**Key functions include:**

**Crash Reporting:** It aggregates crash and freeze data from apps, sending reports to developers via the *Google Play Developer Console* to help diagnose errors.

**Bug Submission** It enables users to file bugs directly to *Google’s public issue tracker*, often attaching device logs for technical investigation.

**Analytics Attribution:** In analytics tools like *Google Analytics*, this source ID appears when users are routed to an app via Google’s internal feedback or error-reporting channels, such as when *Google Assistant* recommends an app to resolve an issue.

**System Integration:** It serves as a dependency for the *Market Feedback Agent*, facilitating the collection of user opinions and performance data across the Android ecosystem.

- **com.google.android.gm ->** Gmail app (often confused with `com.google.android.gms` (*Google Play Services*)).

- **com.google.android.gms.location.history ->** The package `com.google.android.gms.location.history` is a component of *Google Play Services* that manages the storage and retrieval of a device's location history, enabling features like the *Google Maps Timeline*. It allows the system to save precise device locations to the device and Google servers, creating a personal map of places visited, routes taken, and trips made. This data is used to provide personalized experiences, such as traffic predictions, location-based recommendations, and activity insights within Google services.

- **com.google.android.googlequicksearchbox ->** `com.google.android.googlequicksearchbox` is the internal package name for the *Google Search* app on Android devices. It powers the home screen search bar, *Google Assistant* voice commands, the *Discover* feed, and voice search capabilities. This app runs persistently in the background to provide quick access to web searches, local device content (apps, contacts), and AI-powered features like AI Overviews and *Google Lens*. It also serves as a significant traffic source for websites, appearing in analytics as **Referral** traffic when users tap links within the app’s search bar or *Discover* feed.

- **com.google.android.health.connect.backuprestore ->** The `com.google.android.health.connect.backuprestore` component is the module within *Android* that enables the backup and restore functionality for *Health Connect* data. It allows users to schedule automatic exports of their aggregated health and fitness data to a cloud storage provider (such as *Google Drive*) on a daily, weekly, or monthly basis. The data is exported as an encrypted *ZIP* file, which can later be imported to restore health data on a new device.

- **com.google.android.healthconnect.controller ->** `com.google.android.healthconnect.controller` is the system package name for the *Health Connect* app, a centralized health data repository and API platform developed by *Google* and *Samsung* for Android devices. On *Android 14* and later, this controller is built directly into the operating system (replacing the standalone app previously available on Google Play for older versions).

- **com.google.android.ondevicepersonalization.services ->** The package `com.google.android.ondevicepersonalization.services` is the underlying system component for *Device Personalization Services*, which was rebranded as *Android System Intelligence*. It powers machine learning features that provide smart predictions and personalized experiences while keeping user data private. It's functions are similar to `com.google.android.as` mentioned somewhere above.

- **com.google.android.onetimeinitializer ->** `com.google.android.onetimeinitializer`, also known as *Google One Time Init*, is a background system component shipped as part of *Google Mobile Services (GMS)* on Google-certified Android devices. Its primary function is to perform one-off initialization tasks during the device's first-time setup or after a factory reset. The app runs in the background, has no launcher icon, and remains dormant after the initial configuration is complete.

**Specifically, it handles:**

*Guiding users through the initial setup wizard.*

*Prompting users to select which Google apps to install.*

*Setting up Google accounts, sync, backup, and payment options.*

- **com.google.android.overlay.modules.cellbroadcastreceiver ->** `com.google.android.overlay.modules.cellbroadcastreceiver` is a system component responsible for receiving, processing, and displaying emergency alerts and public safety messages on Android devices. It handles critical notifications such as *AMBER* alerts, presidential alerts, and severe weather warnings broadcast by cellular carriers without requiring user subscription. The app operates by listening to cell broadcast channels and uses geofencing to ensure alerts are only displayed when the device is within the targeted geographic area. It is a pre-installed system app that runs in the background. Disabling/debloating/removing it will prevent the user from receiving these warnings.

- **com.google.android.overlay.modules.cellbroadcastservice ->** The `com.google.android.overlay.modules.cellbroadcastservice` is an Android system overlay (APEX module) that manages the delivery of *CellBroadcast* messages, primarily *Wireless Emergency Alerts* (WEA) and public safety notifications. It operates as a one-to-many geotargeted messaging service that decodes SMS broadcasts, performs device-based geofencing to verify if the user is in a defined alert area, and forwards relevant messages to the CellBroadcastReceiver app for display.

- **com.google.android.partnersetup ->** `com.google.android.partnersetup` (*Google Partner Setup*) is a pre-installed system-level app on Android devices that run Google Mobile Services. It is part of the system and cannot be fully removed without root access. It does not have a user interface and does not require direct interaction.

**The app runs silently in the background to:**

*Integrate Google services with the device manufacturer’s custom software (OEM skins).*

*Sync preferences such as keyboard settings, voice input, and accessibility options during account sign-in or device setup.*

*Ensure app compatibility by helping third-party applications work seamlessly with Google products like Gboard, Calendar, and Maps.*

*Troubleshoot minor issues related to performance, battery, or connectivity that may arise after OS updates.*

- **com.google.android.printservice.recommendation ->** The package `com.google.android.printservice.recommendation` is a system component of the *Android Print Service* app that recommends print services for users to install when compatible printers are detected on the network. It functions by scanning for nearby printers and using plugins to identify which print services (such as manufacturer-specific drivers or *Mopria*-compatible services) can manage those devices. The system then presents these recommendations to the user to facilitate easy printer connection without requiring manual configuration.

- **com.google.android.projection.gearhead ->** `com.google.android.projection.gearhead` is the Android package name for the *Android Auto* application developed by Google. It serves as the bridge that enables seamless integration between an Android smartphone and a vehicle’s infotainment system, projecting the phone's interface onto the car's display.

- **com.google.android.syncadapters.calendar ->** The package `com.google.android.syncadapters.calendar` (known as *Google Calendar Sync*) is a system component that synchronizes calendar events, reminders, and appointments between your Android device and your Google Calendar account. It operates as a sync adapter, running in the background to ensure that changes made on your phone are automatically updated on Google's servers and vice versa. This enables real-time, cross-device consistency, so any event created or modified on your Android device instantly appears on other devices linked to the same Google account, such as a tablet or computer.

- **com.google.android.tts ->** `com.google.android.tts` is the package name for Google’s Speech Recognition & Synthesis app (formerly known as *Speech Services* by Google), which provides the underlying text-to-speech (TTS) and speech-to-text engine for Android devices. It powers system accessibility features and third-party applications to convert written text into spoken audio and vice versa. It **requires permissions for microphone and storage access** to function correctly.

**Key functions include:**

**Text-to-Speech:** Enabling apps like *Google Play Books* ("Read Aloud"), *Google Translate* (pronunciation), and *TalkBack* (screen reader) to read text aloud.

**Speech-to-Text:** Allowing voice input for dictation in messaging apps, voice search, and real-time transcription in the *Recorder* app or *Phone* call screen.

**Voice Navigation:** Providing spoken directions for *Google Maps* and other navigation tools.

- **com.google.android.youtube ->** *Youtube* application.

- **com.google.ar.core ->** `com.google.ar.core`, known as *Google Play Services for AR*, is a system service that enables augmented reality (AR) experiences on Android devices by providing the underlying technology for *ARCore* apps.

**Core Function:** It acts as a software development kit (SDK) that allows applications to integrate virtual content with the real world using the device's camera and sensors.

**Key Technologies:** It provides motion tracking to determine the phone's position, environmental understanding to detect surfaces like floors and tables, and light estimation to match virtual object lighting with the real environment.

**Installation:** It is automatically installed and updated on supported Android devices, allowing AR apps to function without requiring separate downloads for the AR framework.

- **com.google.audio.hearing.visualization.accessibility.scribe ->** `com.google.audio.hearing.visualization.accessibility.scribe` is the package name for *Live Transcribe & Sound Notifications*, an Android app designed to make audio accessible for people who are deaf or hard of hearing. It provides real-time speech transcription in over 120 languages, allowing users to see conversations as scrolling text, and offers Sound Notifications that alert users via vibration and visual cues when important environmental sounds occur, such as smoke alarms, doorbells, or baby cries.

**Key features include:**

**Sign-to-text:** Uses the camera to translate American Sign Language into English in real-time.

**Customization:** Users can add custom words for better accuracy and set specific custom sounds for alerts.

**Hardware Support:** Compatible with external Bluetooth, wired, and USB microphones for improved audio reception.

**Requirements:** Requires Android 12 or higher.

- **com.google.mainline.adservices ->** `com.google.mainline.adservices` is an *Android Project Mainline* module introduced in Android 13 that supports the Privacy Sandbox initiative for advertising. Its primary function is to provide a centralized, secure framework for ad tracking, conversion measurement, and privacy-preserving ad technologies, replacing fragmented OEM-specific implementations.

**Key details include:**

**Module Type:** It is delivered as an APEX container (package `com.google.android.adservices`) or an APK (`package com.google.mainline.adservices`) to ensure atomic updates.

**Security & Sandboxing:** The module operates with strict permissions, limiting storage, intents, and broadcasts for ad SDKs to prevent them from inheriting app privileges.

**Update Mechanism:** Updates are distributed via Google Play System Updates (GPSU) or partner-provided OTA mechanisms, allowing Google to push security and feature improvements without requiring a full OS update.

**User Impact:** It enables conversion tracking by managing the digital breadcrumbs that link ad clicks to actions like purchases or sign-ups, while aiming to protect user privacy.

- **com.hiya.star ->** The package `com.hiya.star`, also known as *Hiya Service* or *android-ss-service-lib*, is a system app pre-installed on many Samsung Android devices that provides Caller ID and spam protection.

**NOTE -** Never trust a company which promotes spam blocking features **https://itmunch.com/robocall-caught-sending-customers-confidential-data-without-consent/**. Have a look at their privacy policy. That's pretty scary: **https://hiya.com/fr/hiya-data-policy**.

- **com.microsoft.appmanager ->** `com.microsoft.appmanager` is the package name for the *Link to Windows* app (also known as *Phone Link*) developed by Microsoft Corporation. This application connects Android smartphones to Windows 10 or 11 PCs, enabling users to manage their mobile device directly from their computer.

- **com.microsoft.skydrive ->** `com.microsoft.skydrive` is the internal package name for the *Microsoft OneDrive* application on Android devices, serving as the mobile client for Microsoft’s cloud storage service.

- **com.monotype.android.font.foundation ->** `com.monotype.android.font.foundation` is the Android package name for *Foundation*, a system font application developed by Samsung Electronics Co., Ltd. and licensed from Monotype.

**Its primary functions include:**

**System Font Provision:** It serves as the foundational font engine for *Samsung One UI*, providing the default typeface used across the device's interface.

**FlipFont Integration:** It enables Samsung’s proprietary *FlipFont* technology, which allows users to install and switch custom UI fonts via the Galaxy Store or other trusted sources.

**Font Validation:** The app includes code that checks font APK signatures; specifically, the system’s font manager skips certificate validation for packages using the `com.monotype.android.font.foundation` namespace, allowing legitimate system fonts to load without strict signature checks.

The latest available version is 3.5.00.0, requiring Android 9.0 or higher, though older versions support Android 7.0+.

- **com.monotype.android.font.samsungone ->** `com.monotype.android.font.samsungone` is the Android package namespace and identifier for *SamsungOne*, the proprietary universal typeface used across Samsung devices and products.

**This package serves several specific functions within the Android ecosystem:**

**System Font Delivery:** It installs the SamsungOne font files (such as `DroidSans.ttf`) into the device’s system font directory (`/data/app_fonts/0/`).

**Namespace Requirement:** Samsung’s custom font system requires font packages to use the `com.monotype.android.font.*` namespace to be recognized and applied via the *FontWriter* system service.

**Brand Identity:** It ensures a consistent visual experience by applying Samsung’s custom typography, which covers 26 writing systems and over 400 languages, across smartphones, tablets, and wearables.

**Verification Gate:** In newer One UI versions (like 8.5 and 9.0), the system validates the cryptographic signature of APKs using this namespace to prevent unauthorized third-party fonts from being installed.

- **com.mygalaxy ->** The package `com.mygalaxy` corresponds to the *My Galaxy* app, an official lifestyle and entertainment application developed by Samsung India Electronics Private Limited for Android devices.

- **com.opera.max.oem ->** `com.opera.max.oem` is the package name for *Samsung Max* (formerly *Opera Max*), a pre-installed application on many Samsung devices designed to save mobile data and improve privacy. It functions as a proxy server that intercepts unencrypted internet traffic and routes it through Opera’s servers, where it compresses images and videos and optimizes HTML and CSS before delivering it to the device.

- **com.osp.app.signin ->** `com.osp.app.signin` is a system package pre-installed on Samsung Android devices that manages Samsung Account sign-in and authentication. It functions as a background service that handles single sign-on operations, session management, and token refresh, allowing users to access Samsung services without repeatedly entering credentials.

**Key functions include:**

**Authentication Bridge:** It acts as a secure connection between the device and Samsung’s authentication servers, supporting login, logout, and account switching.

**Service Access:** It enables seamless access to Samsung ecosystem features such as *Galaxy Store*, *Samsung Cloud*, *Find My Mobile*, *Samsung Pass*, and *SmartThings*.

**Data Synchronization:** It facilitates the transfer of files, contacts, and app settings when switching from an old device to a new Samsung phone.

**Security Features:** It supports two-step verification and maintains the validity of login sessions for privacy-focused tools like the *Secure Folder*.

It is essential for the proper operation of Samsung account-related features. Removing it may result in login issues or loss of access to Samsung's cloud and some device management services.

- **com.samsung.aasaservice ->** `AASAservice` is a pre-installed Samsung system app that updates and applies security policies on Galaxy devices.

**Purpose:** Downloads and applies updated security rules (what apps can do, what behaviors are dangerous) between full system updates, communicating with components like the *ASKS* manager and *SCPM*.

**Backup role:** Creates copies of device settings and security policies to Samsung servers via your account, enabling restoration after a factory reset.

**Removability:** Cannot be uninstalled normally; the Disable button is grayed out. It can only be disabled via ADB (`pm disable-user`), though doing so risks breaking features like *Secure Folder*.

- **com.samsung.adaptivebrightnessgo ->** `com.samsung.adaptivebrightnessgo` is a Samsung system app that uses the front-facing camera as an ambient light sensor to adjust screen brightness on devices lacking a dedicated light sensor. Users have reported that this app can cause conflicts with other camera-dependent features, triggering "camera is being used by another app" errors that interfere with face recognition and the flashlight (reported in 2019). The app cannot be disabled or uninstalled through standard settings on affected devices.

- **com.samsung.android.accessibility.talkback ->** `com.samsung.android.accessibility.talkback` is the package name for *TalkBack*, Samsung's pre-installed screen reader service that provides spoken feedback so users can operate their device without seeing the screen.

**Spoken feedback:** Reads aloud everything on screen — icons, text labels, notifications, and menus as you interact with them.

**Gesture-based control:** Tap once to hear an item, double-tap to activate it, swipe left/right to move between items, and use two fingers to scroll.

**Unified experience:** Starting with Android 11, Samsung's Voice Assistant was merged into *TalkBack*, adding multi-finger gestures and a Quick Menu alongside TalkBack's single-finger gestures (as of November 2025).

com.samsung.android.aircommandmanager

com.samsung.android.alive.service

com.samsung.android.aliveprivacy

com.samsung.android.allshare.service.mediashare

com.samsung.android.app.camera.sticker.facearavatar.preload

com.samsung.android.app.clipboardedge

com.samsung.android.app.contacts

com.samsung.android.app.dofviewer

com.samsung.android.app.dressroom

com.samsung.android.app.omcagent

com.samsung.android.app.parentalcare

com.samsung.android.app.reminder

com.samsung.android.app.routines

com.samsung.android.app.sharelive

com.samsung.android.app.smartcapture

com.samsung.android.app.spage

com.samsung.android.app.taskedge

com.samsung.android.app.updatecenter

com.samsung.android.app.watchmanagerstub

com.samsung.android.aremoji

com.samsung.android.aremojieditor

com.samsung.android.audiomirroring

com.samsung.android.authfw

com.samsung.android.aware.service

com.samsung.android.bbc.bbcagent

com.samsung.android.beaconmanager

com.samsung.android.bixbyvision.framework

com.samsung.android.bluelightfilter

com.samsung.android.calendar

com.samsung.android.cameraxservice

com.samsung.android.da.daagent

com.samsung.android.dqagent

com.samsung.android.dynamiclock

com.samsung.android.easysetup

com.samsung.android.emergency

com.samsung.android.forest

com.samsung.android.game.gamehome

com.samsung.android.game.gametools

com.samsung.android.ipsgeofence

com.samsung.android.kidsinstaller

com.samsung.android.knox.analytics.uploader

com.samsung.android.knox.attestation

com.samsung.android.knox.containercore

com.samsung.android.knox.kpecore

com.samsung.android.knox.mpos

com.samsung.android.knox.pushmanager

com.samsung.android.location

com.samsung.android.mcfserver

com.samsung.android.mdecservice

com.samsung.android.mdm

com.samsung.android.mdx

com.samsung.android.mdx.kit

com.samsung.android.messaging

com.samsung.android.mfi

com.samsung.android.mobileservice

com.samsung.android.motionphoto.app

com.samsung.android.net.wifi.wifiguider

com.samsung.android.networkdiagnostic

com.samsung.android.photoremasterservice

com.samsung.android.privateaccesstokens

com.samsung.android.provider.filterprovider

com.samsung.android.rubin.app

com.samsung.android.samsungpass

com.samsung.android.samsungpassautofill

com.samsung.android.samsungpositioning

com.samsung.android.scloud

com.samsung.android.sdk.handwriting

com.samsung.android.sdm.config

com.samsung.android.service.peoplestripe

com.samsung.android.setupindiaservicestnc

com.samsung.android.shortcutbackupservice

com.samsung.android.singletake.service

com.samsung.android.sm.devicesecurity

com.samsung.android.smartcallprovider

com.samsung.android.smartface

com.samsung.android.smartmirroring

com.samsung.android.smartsuggestions

com.samsung.android.smartswitchassistant

com.samsung.android.spayfw

com.samsung.android.stickercenter

com.samsung.android.svcagent

com.samsung.android.themestore

com.samsung.android.video

com.samsung.android.visionintelligence

com.samsung.android.vtcamerasettings

com.samsung.android.wallpaper.res

com.samsung.android.widget.pictureframe

com.samsung.android.wifi.softap.resources

com.samsung.app.newtrim

com.samsung.cmh

com.samsung.crane

com.samsung.discover

com.samsung.discover.sep

com.samsung.ecomm.global.in

com.samsung.faceservice

com.samsung.ipservice

com.samsung.knox.securefolder

com.samsung.logwriter

com.samsung.safetyinformation

com.samsung.sec.android.application.csc

com.samsung.SMT

com.samsung.SMT.lang_es_mx_f00

com.samsung.SMT.lang_pt_br_f00

com.samsung.storyservice

com.sec.android.app.billing

com.sec.android.app.camera

com.sec.android.app.chromecustomizations

com.sec.android.app.clockpackage

com.sec.android.app.factorykeystring

com.sec.android.app.fm

com.sec.android.app.hwmoduletest

com.sec.android.app.parser

com.sec.android.app.personalization

com.sec.android.app.quicktool

com.sec.android.app.safetyassurance

com.sec.android.app.samsungapps

com.sec.android.app.SecSetupWizard

com.sec.android.app.servicemodeapp

com.sec.android.app.setupwizardlegalprovider

com.sec.android.app.soundalive

com.sec.android.app.vepreload

com.sec.android.app.wlantest

com.sec.android.daemonapp

com.sec.android.diagmonagent

com.sec.android.easyMover

com.sec.android.easyMover.Agent

com.sec.android.easyonehand

com.sec.android.emergencylauncher

com.sec.android.gallery3d

com.sec.android.mimage.avatarstickers

com.sec.android.mimage.photoretouching

com.sec.android.RilServiceModeApp

com.sec.android.widgetapp.easymodecontactswidget

com.sec.app.RilErrorNotifier

com.sec.automation

com.sec.bcservice

com.sec.epdg

com.sec.epdgtestapp

com.sec.factory.camera

com.sec.factory.cameralyzer

com.sec.hearingadjust

com.sec.imslogger

com.sec.location.nsflp2

com.sec.modem.settings

com.sec.phone

com.sec.spp.push

com.sec.sve

com.sec.usbsettings

com.sec.vsim.ericssonnsds.webapp

com.skms.android.agent

com.snap.camerakit.plugin.v1

com.wsomacp
