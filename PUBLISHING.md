# Publishing VolumeRestore for Android

## Visual Studio 2026

1. Open `VolumeRestore.sln`.
2. Select the `Release` solution configuration.
3. Right-click the `VolumeRestore` project and select **Publish**.
4. Select the existing `FolderProfile` profile.
5. Publish the project.

The ARM64 output is written to:

`bin\Release\net10.0-android36.0\publish\android-arm64\`

## Command line

From the repository root, run:

```powershell
.\scripts\Initialize-ReleaseSigning.ps1 # first release only
.\scripts\Publish-Sideload.ps1
```

## Signing

Release builds are signed using the local `release-signing\volumerestore-release.p12` PKCS12 keystore (`CN=VolumeRestore Release, OU=dbak91.co.uk, O=dbak91.co.uk, C=GB`) with its Windows DPAPI-encrypted `release-signing\password.dpapi`. The `release-signing\` directory is excluded from source control.

Back up the entire `release-signing\` directory securely. Every future APK update must use the same key. Losing the key or credentials prevents new builds from updating an installed copy of the app.

The installable output is:

`artifacts\android-arm64\VolumeRestore-Signed.apk` (`uk.co.dbak91.volumerestore`)
