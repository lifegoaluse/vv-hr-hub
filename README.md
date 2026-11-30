# Hr Hub

APK releases for app.hrhub

> Archived and distributed with **VersionVault** via GitHub Releases.

## What's Shared in This Repository

| Field | Value |
| --- | --- |
| **Repository** | `lifegoaluse/vv-hr-hub` (Private) |
| **Android Package** | `app.hrhub` |
| **Latest Version** | `v1.2.2` (Build `#25`) |
| **APK Artifact** | `hr-hub-1.2.2.apk` (13.5 MB) |
| **APK SHA-256** | `32a9221bfb56117b864931d523b049a7e55ca11e6e88f178b22540cb39e7d119` |
| **Source Snapshot** | Optional (`source.zip` not yet attached) |

### Latest Release Notes (`v1.2.2`)

new

## How to Access on Desktop

### 1. Download via Browser
1. Open the Releases page: <https://github.com/lifegoaluse/vv-hr-hub/releases>
2. Sign in to GitHub (required if this repository is private).
3. Under **Assets** on the latest release, download:
   - **`*.apk`** — Android build artifact ready to install or inspect.

### 2. Download & Extract via GitHub CLI (`gh`)
```bash
# Authenticate once on desktop
gh auth login

# Clone repository metadata, README, and .env.example
git clone https://github.com/lifegoaluse/vv-hr-hub.git
cd vv-hr-hub

# Download the latest APK and source snapshot
gh release download --repo lifegoaluse/vv-hr-hub --pattern "*.apk"
```

### 3. Install APK & Verify Checksum from Desktop
```bash
# Verify APK SHA-256 integrity (macOS / Linux)
shasum -a 256 hr-hub-1.2.2.apk

# Install onto a connected Android device via ADB
adb install -r hr-hub-1.2.2.apk
```

