# Volume Restore
(See later for all solutions to this problem)

- **Website:** [dbak91.co.uk/projects/volumerestore.html](https://dbak91.co.uk/projects/volumerestore.html)
- **Android Package ID:** `uk.co.dbak91.volumerestore`
- **Releases:** [GitHub Releases](https://github.com/dbak91/VolumeRestore/releases/latest) (signed under `dbak91.co.uk`, with SHA-256 checksums)

> **Upgrading from v3.1 or earlier:** From v3.2 onward, Volume Restore uses the `uk.co.dbak91.volumerestore` package ID and a dedicated `dbak91.co.uk` release signing key. Please uninstall the previous `com.example.volumerestore` build before installing v3.2+.

Volume Restore is a small .NET MAUI Android app that watches the media volume (`%VOLM` equivalent) and restores a configured level when a trigger level is reached.

The purpose (and default setting) is to restore Google's auto lowering of detected headphone device from full(25) to low (6). This app when toggled will restore full volume within ~1second.

The app is designed for a specific volume-state workflow without internet access, accounts, analytics, or cloud services.

![V3.0 image](sceeen3.png)

NOTE: The actual C# is 'vibe' coded. What came from me was the design of watching media volume instead of notifications, finding Googles auto lower level to be 6 which took some heavy debugging. and the user rocker protection.

## Behavior

With the default volume settings:

- Restore trigger: `6`
- Restore level: `25` Note this corresponds to full 100% volume
- Lower pause level: `5`
- Higher pause level: `7`
- Pause duration: `1 minute`

A direct media-volume change to `6` restores the level to `25`.

The lower and higher pause levels are discrete rocker-protection events, not a range. Reaching either `5` or `7` starts or restarts the pause timer. Trigger events are ignored while the pause is active, allowing normal manual volume adjustment with the device buttons.

## All solutions

**Free & simple:**
- This app. Dbak91/VolumeRestore

**Free & involved:**
- adb commands, either through pc or complicated self adb.

Run the following commands:

* `adb shell settings put global audio_safe_csd_next_warning 999999.0` (Sets the next CSD threshold to a level you will never reach).
* `adb shell settings put global safe_media_volume_enabled 0` (Disables the legacy 20-hour volume warning).
* `adb shell settings put global audio_safe_volume_state 3` (Tells the system you have already acknowledged and accepted all warnings).

**Free but non dedicated:**
- Some random Equaliser apps on PlayStore have a volume lock facility. However this option is not the main feature of the Apps and not always clearly advertised so you may be searching for a while.


**Paid Apps(or sail):**
- Tasker or MacroDroid. Can be configured to watch notifications and press undo, one of these has a simple plug in called "My Volume, My way"
- Essentials (v18.2 not to be confused with all the bs ai apps on playstore). Can be configured to essentially do what my VolumeRestore does however this app is OTT for this one minor use case.

**Other *potential* workarounds depending on location.**
- Atleast for Bluetooth, in most locations you can change the connected Bluetooth device registered type on the fly in Android settings. However this does not fix usb/aux or certain earphones.
- Keep volume at <80% and compensate on output at the loss of frequency quality. Obviously only an option if your output device has extra loud maximum.or manual volume  unlike most headphones.
## Sideload installation

1. Copy the signed APK to the Android device.
2. Open the APK using a File manager app.
3. If prompted, allow that Files source to install unknown apps.
4. Install or update Volume Restore.
5. Open the app and enable Event Monitoring when required.


## Monitoring control

Event monitoring defaults to **off**. The user must enable it with the switch near the top of the app.

The selected state is saved locally. The status below the switch reports:

- `ACTIVE` when the Android service is running
- `STARTING` while service startup is pending
- `OFF` when monitoring is disabled
- `ERROR` if Android rejects service startup

When enabled, monitoring uses a sticky Android foreground service. Removing the app from Android Recents does not normally stop monitoring. Android **Force stop** always stops the app and service until the app is opened again. After restarting the phone, open the app to start enabled monitoring again.

## Settings

The app stores these settings locally with .NET MAUI Preferences:

1. Level to restore to
2. Restore trigger
3. Lower pause level
4. Higher pause level
5. Pause duration in minutes

No network connection is used.

## Android permissions

The app declares only the normal permissions required to control media volume and run the foreground monitor:

- `android.permission.MODIFY_AUDIO_SETTINGS`
- `android.permission.FOREGROUND_SERVICE`
- `android.permission.FOREGROUND_SERVICE_SPECIAL_USE`

These permissions do not display runtime consent prompts. The app does not request notification permission. Android still requires foreground-service visibility and may show the service under **Active apps**.

## Requirements

- .NET 10 SDK with the MAUI Android workload
- Android SDK 36
- Visual Studio 2026 or the .NET CLI
- Android 7.0 (API 24) or later

The configured release publish target is Android ARM64.

## Build

```powershell
dotnet build VolumeRestore.csproj
```

## Publish

```powershell
.\scripts\Initialize-ReleaseSigning.ps1 # first release only
.\scripts\Publish-Sideload.ps1
```

The installable signed APK is written to:

```text
artifacts\android-arm64\VolumeRestore-Signed.apk
```

Release signing is loaded from the local `release-signing` directory (`volumerestore-release.p12` + DPAPI-encrypted `password.dpapi`). That directory is excluded from Git and must never be committed. Back it up securely because Android updates must be signed with the same key.

## Privacy

Volume Restore operates entirely on the device. It does not request internet access, send telemetry, or collect personal data.
