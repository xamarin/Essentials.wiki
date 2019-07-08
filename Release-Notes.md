## Release Notes
Below you will find detailed release notes for Xamarin.Essentials.

## [1.2.0](https://github.com/xamarin/Essentials/milestone/14)

Includes everything from `1.2.0-pre` as well as:

### Bug Fixes
* [GH-823](https://github.com/xamarin/Essentials/pull/823) Put in check for iOS 12 to use new openurlasync method
* [GH-825](https://github.com/xamarin/Essentials/pull/825) Updated GeolocationRequest.shared.cs to correct power setting comment
* [GH-829](https://github.com/xamarin/Essentials/pull/829) Fixes #807 Put TrySetResult
* [GH-832](https://github.com/xamarin/Essentials/pull/832) Made ShareActivityItemSource members readonly.

## [1.2.0-pre](https://github.com/xamarin/Essentials/milestone/14)
### Features
* New experimental file features have been added. See release notes below.

### Bug Fixes
* [GH-817](https://github.com/xamarin/Essentials/issues/817) Android Idiom Crash on disposed object
* [GH-808](https://github.com/xamarin/Essentials/issues/808) Don't Strip URL fragments from Browser OpenAsync
* [GH-800](https://github.com/xamarin/Essentials/issues/800) Emailing with multiple file attachments on Android fails
* [GH-788](https://github.com/xamarin/Essentials/issues/788) Emailing on pre-n Android devices with attachments fail
* [GH-794](https://github.com/xamarin/Essentials/issues/794) Fix for iOS Launch.OpenAsync crash with spaces in URL
* [GH-740](https://github.com/xamarin/Essentials/issues/740) Possible crash on iOS geolocation null reference
* [GH-745](https://github.com/xamarin/Essentials/issues/745) Ensure return of full Android device size
* [GH-771](https://github.com/xamarin/Essentials/issues/771) Ensure correct return of PlatformRemove in SecureStorage
* [GH-776](https://github.com/xamarin/Essentials/issues/776) Cleanup UWP VM for DeviceType.Virtual
* [GH-786](https://github.com/xamarin/Essentials/issues/786) Ensure android playback speed is always 1 on Android
* [GH-510](https://github.com/xamarin/Essentials/issues/510) Additional Null checks for UWP mainview

### Experimental Features - Updates
* [GH-425](https://github.com/xamarin/Essentials/issues/425) Add file to share API
* [GH-601](https://github.com/xamarin/Essentials/issues/601) Add file to launcher API

## [1.1.0](https://github.com/xamarin/Essentials/milestone/12)
### Features
* [GH-126](https://github.com/xamarin/Essentials/issues/126) Detect Shake API (part of accelerometer)
* [GH-196](https://github.com/xamarin/Essentials/issues/196) Browser customization for colors and browser title mode
* [GH-676](https://github.com/xamarin/Essentials/issues/676) New IsFromMockProvider flag on Location from Geolocation
* [GH-182](https://github.com/xamarin/Essentials/issues/182) Helper libraries for Color/Point/Rect/Size


### Bug Fixes
* [GH-714](https://github.com/xamarin/Essentials/issues/714) Use original string for URI with launcher. 
* [GH-698](https://github.com/xamarin/Essentials/issues/698) Longer delay to handle Android connectivity changes
* [GH-704](https://github.com/xamarin/Essentials/issues/704) Better handling of duplicate items on iOS Secure Storage
* [GH-694](https://github.com/xamarin/Essentials/issues/694) Ensure VS Hyper-V Emulator is marked at Emulator device
* [GH-636](https://github.com/xamarin/Essentials/issues/636) Optimization on Android Preferences
* [GH-707](https://github.com/xamarin/Essentials/issues/707) Don't add empty emails to emails on UWP

### Experimental Features
* [GH-130](https://github.com/xamarin/Essentials/issues/130) Built in Android File Provider
* [GH-129](https://github.com/xamarin/Essentials/issues/129) Add file to email as attachment
* [GH-425](https://github.com/xamarin/Essentials/issues/425) Add file to share API


## [1.0.1](https://github.com/xamarin/Essentials/milestone/11)
* [GH-649](https://github.com/xamarin/Essentials/issues/649) Connectivity - Fix for duplicate connection profiles showing up
* [GH-656](https://github.com/xamarin/Essentials/issues/656) Connectivity - Some Android devices were showing "Local" when in airplane mode.
* [GH-621](https://github.com/xamarin/Essentials/issues/621) Permissions - Ensure we only call items on main thread when needed.

## 1.0.0
* `DeviceIdiom`: now supports Watch on Android
* `SecureStorage`: Several fixes for older devices
* `UnitConverters`: New static helpers that convert units!

### Migrating to 1.0.0
There were several breaking changes from earlier preview versions of Xamarin.Essentials. Here is a guide on transitioning:

* **All Sensors**: Throw an `InvalidOperationException` if already monitoring
* **AppInfo**: `OpenSettings` is now `ShowSettingsUI`
* **Barometer**: `Pressure` is now `PressureInHectopascals`
* **Battery**: If no battery 1 is returned for charge level
* **Battery**: `BatteryChangedEventArgs` is now `BatteryInfoChangedEventArgs`
* **Browser**: `OpenAsync` now returns a boolean if launched successfully
* **Browser**: `BrowserLaunchMode.SystemPrefered` is now 0 and `External` is 1 
* **Clipboard**: `SetText` is now `SetTextAsync`
* **Compass**: `ApplyLowPassFilter` is removed and now a parameter for Start
* **Connectivity**: `Profiles` is now `ConnectionProfiles`
* **Connectivity**: `WiMAX` is removed and now returns `Cellular` for `ConnectionProfile`
* **Connectivity**: `Other` is now `Unknown` for `ConnectionProfile` and 0
* **Data Transfer**: Renamed to `Share`
* **DeviceInfo.Idioms**: `DeviceInfo.Idioms` no longer exists and is now `DeviceIdiom`
* **DeviceInfo.Platforms**: `DeviceInfo.Platforms` no longer exist and is now `DevicePlatform`
* **DeviceDisplay**: `ScreenMetrics` property is now `MainDisplayInfo`
* **DeviceDisplay**: `ScreenMetrics` struct is now `DisplayInfo`
* **DeviceDisplay**: `ScreenRotation` is now `DisplayRotation`
* **DeviceDisplay**: `ScreenOrientation` is now `DisplayRotation` and returns Unknown if not known
* **DeviceDisplay**: `ScreenMetricsChanged` is now `MainDisplayInfoChanged`
* **DeviceDisplay**: `ScreenMetricsChangedEventArgs` is now `DisplayInfoChangedEventArgs`
* **Geocoding**: `MapKey` for UWP is now `Platform.MapServiceToken` and only available in the UWP platform
* **Geolocation**: `GeolocationAccuracy` now has a Default, which is Medium
* **Location**: `CalculateDistance` parameters have changed, take in (LatitudeStart, LongitudeStart, LatitudeEnd, LongitudeEnd) for consistency.
* **Maps**: `Maps` is now `Map`
* **Maps**: `MapDirectionMode` is now `NavigationMode`
* **Maps**: `MapsLaunchOptions` is now `MapLaunchOptions`
* **Platform**: No longer exists in the .net standard library
* **Power**: `EnergySaver` is now located in `Battery`
* **ScreenLock**: Has moved into `DeviceDisplay` and is a single property `KeepScreenOn`
* **SensorSpeed**: `Normal` is now `Default` for all sensors
* **TextToSpeech**: `SpeakSettings` is now `SpeechOptions`


## [0.11.0-preview](https://github.com/xamarin/Essentials/milestone/8?closed=1)
* [GH-448](https://github.com/xamarin/Essentials/issues/448) Fix exception in SecureStorage when backup is turned on for newer devices
* [GH-466](https://github.com/xamarin/Essentials/issues/466) Add ToString overrides to help with debugging [#531](https://github.com/xamarin/Essentials/pull/531)
* [GH-464](https://github.com/xamarin/Essentials/issues/464) SecureStorage Optimizations on iOS for disposing objects [#499](https://github.com/xamarin/Essentials/pull/499)
* [GH-523](https://github.com/xamarin/Essentials/issues/523)iOS Fix exception when info.Pist doesn't have key in AppInfo [#525](https://github.com/xamarin/Essentials/pull/525)
* [GH-383](https://github.com/xamarin/Essentials/issues/383) Support for multiple recipients when sending SMS [#484](https://github.com/xamarin/Essentials/pull/484)
* [GH-492](https://github.com/xamarin/Essentials/issues/492) Fix Android P string parsing of version number, now returns 9.0 [#491](https://github.com/xamarin/Essentials/pull/491)
* [GH-260](https://github.com/xamarin/Essentials/issues/260) Integrated sourcelink [#260](https://github.com/xamarin/Essentials/pull/260)
* [GH-476](https://github.com/xamarin/Essentials/issues/476) Geolocation updates to ensure geolocation is turned on [#488](https://github.com/xamarin/Essentials/pull/488)
* [GH-464](https://github.com/xamarin/Essentials/issues/464) Ensure Invariant Culture is used in text to speech api [#483](https://github.com/xamarin/Essentials/pull/483)
* [GH-373](https://github.com/xamarin/Essentials/issues/373) Ensure permission prompts happen on UI thread. [#487](https://github.com/xamarin/Essentials/pull/487)
* [GH-474](https://github.com/xamarin/Essentials/issues/474)  All structs now implement IEquality [#474](https://github.com/xamarin/Essentials/pull/474)

## [0.10.0-preview](https://github.com/xamarin/Essentials/milestone/7?closed=1)
* [GH-453](https://github.com/xamarin/Essentials/issues/453) Fix OnScreenMetricsChanged from being called multiple times if no changes. [#455](https://github.com/xamarin/Essentials/issues/455)
* [GH-440](https://github.com/xamarin/Essentials/issues/440) iOS Maps only show if set to None for Navigation [#444](https://github.com/xamarin/Essentials/issues/444)
* [GH-450](https://github.com/xamarin/Essentials/issues/450) Browser now supports uri with port [#452](https://github.com/xamarin/Essentials/issues/452)

* Additional optimiations of all structs to implement IEquatable

### Features
* [GH-348](https://github.com/xamarin/Essentials/issues/348) Add Barometer Sensor API [#459](https://github.com/xamarin/Essentials/issues/459)
* Maps - Ability to do navigation on UWP/Android [#444](https://github.com/xamarin/Essentials/issues/444)
* Geolocation now has Course and Speed on Location [#445](https://github.com/xamarin/Essentials/issues/445)

## [0.9.1-preview](https://github.com/xamarin/Essentials/milestone/6?closed=1)
* [GH-287](https://github.com/xamarin/Essentials/issues/287) NEW Maps API to open maps to location or placemark  [#404](https://github.com/xamarin/Essentials/issues/404)
* [GH-250](https://github.com/xamarin/Essentials/issues/250) NEW Launcher API - used to open generic URIs. [#405](https://github.com/xamarin/Essentials/issues/405)
* [GH-366](https://github.com/xamarin/Essentials/issues/366) iOS - now returns specific hw.machine for DeviceInfo.Model  [#395](https://github.com/xamarin/Essentials/issues/395)
* [GH-365](https://github.com/xamarin/Essentials/issues/365) All - Use Generic EventHandler<T> for all event delegates  [#375](https://github.com/xamarin/Essentials/issues/375)
* [GH-367](https://github.com/xamarin/Essentials/issues/367) All - Change naming of SensorSpeed.UI and BatterySource.AC [#374](https://github.com/xamarin/Essentials/issues/374)
* [GH-337](https://github.com/xamarin/Essentials/issues/337) Android - Added "Low Pass Filter" option on android compass by @Mrnikbobjeff  [#354](https://github.com/xamarin/Essentials/issues/354)
* [GH-388](https://github.com/xamarin/Essentials/issues/388) Android - Provide better exception when Activity is null on Android due to Init not being called. [#396](https://github.com/xamarin/Essentials/issues/396)

### Issues Fixed
* [GH-343](https://github.com/xamarin/Essentials/issues/343) iOS - Take VerticalAccuracy into consideration when returning iOS Altitude by @dotmorten [#344](https://github.com/xamarin/Essentials/issues/344)
* [GH-380](https://github.com/xamarin/Essentials/issues/380) Android - Fix issue with "valid handle" in secure storage[#386](https://github.com/xamarin/Essentials/issues/386)
* Fixed typo in ScreenMetricsChanagedEventArgs -> ScreenMetricsChangedEventArgs
* [GH-434](https://github.com/xamarin/Essentials/issues/434) Android: Use unique identifier for each feature for preferences. Resets VersionTracking if used.
* [GH-419](https://github.com/xamarin/Essentials/issues/419) UWP: Fixes for sensor stops. All: Sync sensor speeds. 

## [0.8.0-preview](https://github.com/xamarin/Essentials/milestone/5?closed=1)

* [GH-294](https://github.com/xamarin/Essentials/issues/294) Geolocation - Added Altitude [#329](https://github.com/xamarin/Essentials/issues/329)
* [GH-291](https://github.com/xamarin/Essentials/issues/291) Rename Platform to MainThread [#325](https://github.com/xamarin/Essentials/issues/325)
* [GH-231](https://github.com/xamarin/Essentials/issues/231) **New API** - Open Settings on AppInfo [#328](https://github.com/xamarin/Essentials/issues/328)
* [GH-310](https://github.com/xamarin/Essentials/issues/310) Android - Update nuget packags to 27.0.2.1 [#311](https://github.com/xamarin/Essentials/issues/311)
* [GH-304](https://github.com/xamarin/Essentials/issues/304) Secure Storage - Add Remove and RemoveAll [#330](https://github.com/xamarin/Essentials/issues/330)

### Issues Fixed
* [GH-306](https://github.com/xamarin/Essentials/issues/306) Fix for Calculate Distance between two locations [#307](https://github.com/xamarin/Essentials/issues/307)
* [GH-316](https://github.com/xamarin/Essentials/issues/316) Secure Storage - Return null for key with no value [#320](https://github.com/xamarin/Essentials/issues/320)
* [GH-317](https://github.com/xamarin/Essentials/issues/317) Secure Storage - Fix to broaden accessible query from .6 to .7 [#321](https://github.com/xamarin/Essentials/issues/321)
* [GH-309](https://github.com/xamarin/Essentials/issues/309) Android - Optimizations to tracking activity state [#323](https://github.com/xamarin/Essentials/issues/323)

## [0.7.0.17-preview](](https://github.com/xamarin/Essentials/milestone/4?closed=1))
This release adds new APIs and additional enhancements.

* [GH-245](https://github.com/xamarin/Essentials/issues/245) Add Orientation Sensor API. 
* [GH-254](https://github.com/xamarin/Essentials/issues/254) Build against Android 8.1 and depend on Support 27.X libraries. [#279](https://github.com/xamarin/Essentials/pull/279)
* [GH-192](https://github.com/xamarin/Essentials/issues/192) Add DateTime to Preferences API. [#232](https://github.com/xamarin/Essentials/pull/232)
* [GH-281](https://github.com/xamarin/Essentials/issues/281) Add API to allow setting heading calibration on iOS. Also default to false for compass. [#282](https://github.com/xamarin/Essentials/pull/282)
* [GH-240](https://github.com/xamarin/Essentials/issues/240) Add IsMainThread API to Platform and refactor code. [#277](https://github.com/xamarin/Essentials/pull/277)

### Issues Fixes
* [GH-229](https://github.com/xamarin/Essentials/issues/229) - Email subject and body missing on iOS. [#230](https://github.com/xamarin/Essentials/pull/230)
* [GH-236](https://github.com/xamarin/Essentials/issues/236) Fix Dependencies on Android (Update SDK Extras) could cause install issues on older projects.
* [GH-246](https://github.com/xamarin/Essentials/issues/246) - Fix up and document secure storage tests on iOS. [#278](https://github.com/xamarin/Essentials/pull/278) [#247](https://github.com/xamarin/Essentials/pull/247)
* [GH-272](https://github.com/xamarin/Essentials/issues/272) - Fix null exception on iOS Simulator for querying last known location. [#276](https://github.com/xamarin/Essentials/pull/276)


## 0.6.0-preview
* Initial Release. See documentation at: https://docs.microsoft.com/en-us/xamarin/essentials/