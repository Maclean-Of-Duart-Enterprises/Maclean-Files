# Maclean-Files
An android files, app management with Shizako, Shizuku capabilities like Canta. Built fully open source no trackers, based on systems like Twig, Canta, App Manager, And Obtainium. 


<img width="1536" height="1024" alt="1000082386" src="https://github.com/user-attachments/assets/cd56082e-056c-40e5-9c2d-fc577b1f5906" />

Maclean Files

Private • Open Source • No Tracking • Customizable

Your files and applications, managed your way.

Maclean Files is an Android file manager and application-management utility developed by Maclean Of Duart Enterprises. It combines local file management, network storage, application inspection, APK installation, and source-based update checking in one interface.

Designed with privacy, user control, and open-source software in mind.

Version: 0.2.8
Package: "com.macleanofduartenterprises.files"
License: GNU Affero General Public License v3 (AGPLv3)

---

1. File Management

Maclean Files provides an organized interface for accessing and managing files.

Storage and navigation

- Internal storage and removable USB/SD storage
- Root directory browsing, subject to Android access restrictions
- Private space, favorites, and trash
- Local network shares through SMB and NFS
- Websites and indexed file access
- File and folder searching, sorting, and navigation

File operations

- Copy, move, rename, and delete
- Compress and extract supported archives
- File properties and comparison utilities
- File sharing through Android's share system
- Customizable file-management interface

External application integration

Maclean Files is designed to open ordinary files using compatible applications already installed on the device.

Examples include:

- PDFs and office documents → Maclean Office or another compatible document application
- Audio and video → VLC or another installed media player
- Images → the user's preferred gallery
- Web links → the user's browser

Android determines which compatible application opens a file according to its available handlers and default-app settings.

---

2. Android Application Manager

The integrated Apps section provides application inspection and management capabilities.

Application information

- Installed and system applications
- Available records of removed or uninstalled applications
- Application name, package identifier, and version
- Installation status and package location
- APK signing certificate information
- Declared activities, services, receivers, and providers
- Requested and granted permissions
- Static tracker-signature detection

Application actions

- Launch an installed application
- Open Android application settings
- Share available APK packages
- Request application uninstallation
- Find application updates
- Install or update APK packages

Optional Shizuku integration supports certain operations requiring elevated Android privileges, subject to the permissions and capabilities available on the device.

---

3. APK Installer and Updater

Maclean Files includes a dedicated APK installation interface.

An APK can be selected inside Files or passed to Files from another application through a supported Android share/open intent.

Pre-installation security review

Before installation or updating, Files can compare the selected APK against an existing installed package.

The review identifies changes in:

- Trackers: Detected tracker signatures added or removed
- Permissions: Declared permissions added or removed
- Activities: Android activities added or removed

This comparison helps users evaluate application changes before proceeding.

Tracker detection uses static signatures and does not guarantee that an application is secure or tracker-free.

Installation process

1. Select or share an APK with Files.
2. Review available package information and changes.
3. Choose to continue installation.
4. Approve Android's required installation confirmation.

Android's package installation and signing restrictions remain enforced.

---

4. Application Update Sources

Maclean Files includes user-initiated update discovery inspired by Obtainium.

Supported source types include:

- GitHub repositories and releases
- F-Droid package listings
- Direct APK download URLs

Users can associate an application with an update source, request an update check, inspect release information, and proceed with a compatible download when available.

Update discovery is not a guarantee of source authenticity. Users should verify that a repository or download belongs to the application's legitimate developer.

---

5. Privacy and Security

Maclean Files is designed to operate without advertising or user-tracking infrastructure.

The supplied source documentation identifies no integration with:

- Google Play Services
- Firebase
- Advertising SDKs
- Analytics or telemetry SDKs
- Crash-reporting services
- Hidden background reporting

Network access supports user-selected network storage, websites, and explicitly requested update checks.

The project uses AndroidX and other open-source dependencies. External websites, network services, and applications may have their own privacy practices.

---

6. Customization

Maclean Files includes interface personalization options such as:

- Dark-themed interface
- Accent color wheel
- Color lightness adjustment
- Rounded file and folder cards
- File navigation and display preferences
- Shortcut and action-panel configuration

The interface is designed for touchscreen navigation while maintaining access to detailed file and application information.

---

7. Android Permissions

The application manifest declares permissions supporting:

- External storage reading, writing, and management
- Network access
- Installed application enumeration
- APK installation and package deletion requests
- Foreground file-transfer and indexing services
- Notifications
- Biometric authentication
- Optional Shizuku integration

Permission availability varies by Android version. Certain capabilities require explicit user authorization or elevated access.

---

8. Build Instructions

The source project uses Kotlin, Java, native components, and Gradle.

Build requirements include a compatible JDK, Android SDK, Android NDK, CMake 3.22.1, and the included Gradle wrapper.

Full release build:

./gradlew :app:assembleFullRelease

Libre release variant:

./gradlew :app:assembleLibreRelease

The release signing configuration reads local "keystore.properties".

Signing credentials and private keystores must never be committed to public source repositories.

---

9. Open-Source Licensing

Maclean Files application code and project-specific modifications are released under the GNU Affero General Public License, version 3 (AGPLv3).

Third-party components retain their respective upstream licenses and copyright notices.

Consult the included files:

- "AGPL-3.0.txt"
- "LICENSE"
- "LICENSE-EXCEPTIONS.md"
- "THIRD_PARTY.md"

The project incorporates file-manager-derived components and other open-source dependencies. Canta and Obtainium served as functional references; the supplied project documentation states that their source code was not copied.

Maclean Of Duart Enterprises branding and artwork remain separately protected brand assets.

---

10. Project Information

Maclean Of Duart Enterprises

Website: https://macleanofduartenterprises.com

Application: Maclean Files
Version: 0.2.8
Android package: "com.macleanofduartenterprises.files"
License: AGPLv3

Private files. Independent applications. Your device, your control.
