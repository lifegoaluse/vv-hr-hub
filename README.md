# Hr Hub

APK releases for app.hrhub

> Archived and distributed with **VersionVault** via GitHub Releases.

## What's Shared in This Repository

| Field | Value |
| --- | --- |
| **Repository** | `lifegoaluse/vv-hr-hub` (Private) |
| **Latest Version** | No releases uploaded yet |
| **Source Snapshot** | Optional (`source.zip` not yet attached) |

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
shasum -a 256 <app>.apk

# Install onto a connected Android device via ADB
adb install -r <app>.apk
```

