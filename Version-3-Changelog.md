> <span style="background-color: #FFFF00"> **_NOTE:_** A 3.2.4 and later SDKs are available as a code-signed iOS SDK build with a PrivacyInfo.xcprivacy file.</span>

## v3.8.1--beta01
* Updated Android and iOS SDKs with profile qualifications feature.
* Android SDK, bridge and iOS SDK to v3.8.1--beta01

## v3.8.0--rc1
* Update Android SDK to v3.8.0--rc2
   - Internal improvements.
* Update Android bridge to v3.8.0--rc1
* Update iOS SDK to v3.8.0--rc1
   - Fix for show survey with custom parameters.

## v3.8.0--rc0
* Updated Android SDK to v3.8.0--rc1
   - Internal improvements.
* Updated Android bridge to v3.8.0--rc1
* Updated iOS SDK to v3.8.0--rc0
   - Internal improvements.

## v3.8.0--beta01
* Updated Android SDK to v3.8.0--beta02
   - Edge-to-edge Survey Wall
   - Internal improvements
* Updated Android bridge to v3.8.0--beta01
* Updated iOS SDK to v3.8.0--beta02
   - Internal improvements.

## v3.7.4
* Updated Android SDK to v3.7.4
* Updated iOS SDK to v3.7.7--xc26

## v3.7.2
* Updated Android SDK to v3.7.2
* Updated Android bridge to v3.7.2
* Updated iOS SDK to v3.7.3

## v3.7.2--rc2
* Updated Android SDK to v3.7.1--rc5
   - Bug fixes and performance improvements

## v3.7.2--rc1
* Updated iOS SDK to v3.7.2--rc1
   - Improved internal logging

## v3.7.2--beta01
* Updated Android SDK to v3.7.1--rc4
   - Added 'category' field to TRSurvey
* Updated iOS SDK to v3.7.2--beta01
   - Additional protections around displaying TapResearch content
   - Added a category value to TRSurvey
   - UI fix

## v3.7.1--rc1
* Updated Android SDK to v3.7.1--rc1
  - Bug fixes and internal optimizations

## v3.6.3
* Updated Android SDK to v3.6.4
  - Bug fixes 

## V3.7.1--rc0
* Added Grant Boost feature.

## v3.7.0--rc0
* Android
  * Added new public initialize API that does not require context or activity parameter.
  * Updated the content provider authorities name in order to eliminate any potential conflicts/crashes.
  * Add portrait-lock functionality for phone.
* iOS:
  * Add portrait-lock functionality for iPhone.
  * Safer and stricter handling of parameters to SDK interfaces.

## v3.6.0
* Android
  * https://github.com/TapResearch/TapResearch-Android-SDK/wiki/Changelog
* iOS
  * https://github.com/TapResearch/TapResearch-iOS-SDK/wiki/Changelog

## v3.6.0--rc5
* Android
   * Android v3.6.0--rc3 SDK
   * Enhanced data tracking

## v3.6.0--rc4
* iOS
   * Enable in-line video playback in surveys.

## v3.6.0--rc2
* Android
   * Android v3.6.0--rc1 SDK
   * Enhanced security per Google Play Store recommendations
   * Enhanced error handling around placement ready events
* iOS
   * Include iOS v3.6.0--rc3 SDK
   * Fix an issue with Quick Question data callback that was introduced in v3.5.0.

## v3.6.0--rc1
* Update iOS SDK to v3.6.0--rc2.
* Update Android SDK and bridge to v3.6.0--rc0.
* Add hot tile and currency sale info to TRSurvey.

## v3.6.0--rc0
* Update iOS SDK to v3.6.0--rc1.
  - Prevent a possible animation crash.
* Update Android SDK to v3.5.2.
  - Fixed edge-case crash in Survey Wall onDestroy.

## v3.5.5
* iOS
   * Enable in-line video playback in surveys.

## v3.5.4
* Update Android SDK to v3.5.3+
  - Enhanced security per Google Play Store requirements.
* Update iOS SDK to v3.5.3  
	
## v3.5.3
* Update Android SDK to v3.5.2.
  - Fixed edge-case crash in Survey Wall onDestroy.
	
## v3.5.2
* Update Android SDK to 3.5.1.
  - Fixed UI insets issue in Survey Wall on devices running Android 15 (api 35)
  - Handle onBackPressed issue when enableOnBackInvokedCallback is true on api 33+

## v3.5.1
* Update iOS SDK to 3.5.2.
  - Surveys callback issue fixed.

## v3.5.0
* Update iOS SDK to 3.5.1.
  - Added new callback setters for rewards and Quick Questions.
  - Updated handling of some malformed survey URLs.
  - Improved internal logging.
* Update Android SDK to 3.5.0 with bridge 3.5.0.
  - Added new callback setters for rewards and Quick Questions.
  - Fixed parse bug when errors are reported.
  - Improved internal logging.
* Update included example to show reward and Quick Questions data callbacks setters.

## v3.4.1
* Add Survey Wall Preview.
* Update iOS SDK to 3.4.1.
* Update Android SDK to 3.4.0 wiht bridge 3.4.0.
* Update included example to show Survey Wall Preview.

## v3.2.8
* Update iOS SDK to 3.2.10.

## v3.2.7
* Update Android SDK to 3.3.4.
* Update iOS SDK to 3.2.8.
* Adding isReady() call.

## v3.2.6
* Update Android SDK to 3.3.0.
  - Ability for SDK to self-heal
  - Handle rare error conditions gracefully, such as the unforeseen inability to create new WebView object
  - More logging to be able to diagnose and troubleshoot mentioned conditions
  - Add stack trace and memory snapshot to remote logger
  - Use 'default' WebView caching to improve loadUrl performance

## v3.2.5
* Update iOS SDK to 3.2.6.
* Update Android SDK to 3.3.0-alpha01.
* Update included example scene and scripts.

## v3.2.4
* Send correct error packet from iOS bridge to C#.

## v3.2.3
* Update native iOS SDK to 3.2.5
  - Code-signed iOS framework
  - Added privacy XML to iOS framework
  - iOS banner display fix
  - Additional anti-fraud measures
  - Quick questions response callback
  - Added support for clear previous attributes
* Android
  - Updated to Android 3.2.8 native SDK
  - Added support for clear previous attributes
  
## v3.2.1-beta2
- Update native iOS SDK to 3.2.4.

## v3.2.1-beta1
- Update native Android SDK to 3.2.2.
- Update native Android bridge to 3.2.1-beta.
- Update native iOS SDK to 3.2.3.

## v3.1.0-beta4
- Update native Android SDK v3.1.1-beta3.
- Update native iOS SDK 3.1.0-beta8.

## v3.1.0-beta3
- Update Android SDK to v3.1.0-beta12 and bridge to v3.1.0-beta8.
- Update iOS SDK to v3.1.0-beta5.
- Updated native and C# files to accommodate native SDK changes.

## v3.1.0-beta2
- Rebuild package to include all iOS framework files.

## v3.1.0-beta1
- Update Android SDK and bridge to v3.1.0-beta5.
- Update iOS SDK to v3.1.0-beta2.
- Updated native and C# files to accommodate native SDK changes.

## v3.0.0-beta4
- Update Android SDK and bridge.

## v3.0.0-beta3
- Update iOS SDK to dismiss a banner when tapping outside the banner.

## v3.0.0-beta2
* Fixed JVM and Java support for Android.

## v3.0.0-beta1
### This is a breaking change!
* Upgrade the Android SDK to v3.0.0-beta1.
* Upgrade the iOS SDK to v3.0.0-beta2.
* SDK rewritten for stability, simplicity, and performance.
* Added ability for some realtime feature updates and bug fixes.
* Partial screen interstitials and banners.
* Removed the need to store placement objects.
* Improved error reporting.