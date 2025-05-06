> <span style="background-color: #FFFF00"> **_NOTE:_** 2.5.18 and later Legacy 2.5.x SDKs are available as a code-signed iOS SDK build with a PrivacyInfo.xcprivacy file.</span>

## v2.5.21
* iOS
   * Enable in-line video playback in surveys.

## v2.5.20
* Android
   * Update Android SDK to v2.5.18
   * Fixed screen insets issue on Survey Wall for apps targeting Android Api 35+ installed on Android 15+ devices
   * Fixed back button issue on apps targeting Api 33+ with enableOnBackInvokedCallback = true in AndroidManifest.xml

## v2.5.19
* Upgrade the iOS SDK to v2.5.14.
* Upgrade the Android SDK to v2.5.17.
* SDKs have improved internal logging.

## v2.5.18
* iOS: No longer sending placement unavailable message when placement is being displayed.

## v2.5.17
* Update iOS SDK to 2.5.13 with orientation fix

## v2.5.16
* Update Android SDK to 2.5.16 with orientation fix
* Update iOS SDK to 2.5.12 with orientation fix

## v2.5.15
* Android changes:
- Undo force portrait mode
- Update SDK version string to 2.5.15

## v2.5.14
* Android changes:
 - Force portrait-mode in Survey Wall via manifest XML not via code - fixes a tablet issue.
 - Remove unnecessary PlacementUnavailable callback after the Survey Wall has been closed.
 - Handle edge-case if SDK is initialized more than once at the same time.
 - Update SDK version string to 2.5.14

## v2.5.13
* iOS framework updated to 2.5.11 with PrivacyInfo.xcprivacy file and code-signed.

## v2.5.12
* Update reward collection listener setter
* Android Bridge update to 2.5.6

## v2.5.11
* Fixed an issue with rewarding on SDK startup.
* Android Bridge update to 2.5.5

## v2.5.10
* Improved offers support.
* Android SDK 2.5.12
* iOS SDK 2.5.10

## v2.5.9
* Update to support offers
* Android SDK v2.5.11
* iOS SDK 2.5.9

## v2.5.8
* Remove erroneous setting of iOS deployment version from BuildPostprocessoriOS.cs.

## v2.5.7
* Removing accidental EDM inclusions.

## v2.5.6
* Upgrade the Android SDK to v2.5.8.

## v2.5.5
* Upgrade the iOS SDK to v2.5.8.
* Upgrade the Android SDK to v2.5.7.

## v2.5.4
* Upgrade the iOS SDK to v2.5.7.

## v2.5.3
* Upgrade the Android SDK to v2.5.5.
* Upgrade the iOS SDK to v.2.5.6.
* Fixed an error that prevented Google rewards from returning to C#.

## v2.5.2
* Upgrade the iOS SDK to v2.5.5.

## v2.5.1
* Replaced directory copy with replace.
* Corrected some bridge-to-c# message names.

## v2.5.0
* Embedded frameworks added for UnityPackage.
* Removed reliance on Cocoapods for iOS.
* Upgrade the Android SDK to v2.5.4.
* Upgrade the iOS SDK to v2.5.4.

## v2.4.2
* Fix for potential missed reward.
* Fix for offer staying unavailable after showing it.
* Navigation bar styling fix.
* Expose version in Unity bridge.

# v2.4.1
* Improved stability.
* Removed usage of deprecated iOS functions.
* Fixed an issue that caused a run-away cache.
* Fixed a compatibility issue with pure Swift projects.

# v2.4.0
* Upgrade the Android SDK to v2.4.0.
* Update the iOS SDK cocoapod version to v2.4.0.

# v2.3.1
* Upgrade the Android SDK to v2.3.1.
* Update the iOS SDK cocoapod version to v2.3.1u.

# v2.3.0
* Upgrade the Android SDK to v2.3.0.
* Update the iOS SDK cocoapod version to v2.3.0u.
* Change bridges for when custom parameters are passed to the SDK.
* Change bridges to handle new placement callbacks.

# v2.2.1
* Upgrade the Android SDK to v2.2.1.
* Update the iOS SDK cocoapod version to v2.0.21.

# v2.2.0
* Upgrade the Android SDK to v2.2.0.
* Update the iOS SDK cocoapod version to v2.0.20.
* Update bridges to include array-based reward callback.

# v2.1.3
* Upgrade the Android SDK to v2.0.15
* Upgrade the iOS SDK to v2.0.15
* Update postBuildProcess for iOS to update Podfile for v2.0.15 of SDK.

# v2.1.2
* Unity 2019 iOS compatibility fix
* Upgrade the iOS SDK to v2.0.11

# v2.1.1 (Not backward compatible)
* Moving all the classes to TapResearch namespace
* Managing all the dependencies with [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver)
* Introducing Custom Parameters

# v2.0.8
* Fix - Android secure url handling fix

# v2.0.7
* iOS 13 full screen window support
* Fix session identifier cookie storage

# v2.0.6
* Fix - iOS post processing scripts not executing on Unity2018

# v2.0.5
* Android - Support non secure urls

# v2.0.4
* More survey availablity
* Fix - Android 4.+ back button crashes
* Fix - Android crash when closing the unity app
* Fix - iOS initialize on Restart
* Fix - Android fix in app rewards

# v2.0.3
* Fix the callbacks status

# v2.0.2
* Support Pure Spectrum surveys

## v2.0.1
* Send a placement response when the SDK isn't ready
* Bug fixes

## v2.0.0
* Introducing TRPlacement to evaluate availability and to display the survey wall
* Introducing TRReward to handle in app rewards