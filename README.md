<img src="TechSmith%20Design%20Apps%20Scripts%20Icon.png" alt="TechSmith Design Apps Scripts" width="128">

# TechSmith Camtasia and Snagit
![platform][platform-Jamf-shield] ![language][language-zshell-shield]

**macOS** scripts for use in **Jamf** that remove old versions of Camtasia and Snagit, install the TechSmith license key, and set each app's enterprise preferences.

---

## Overview

| Script | Quits Running App | Removes Old Versions | Verifies Removal | Writes License Key | Sets Preferences | Uses Jamf Parameters |
|--------|-------------------|----------------------|------------------|--------------------|------------------|----------------------|
| [Uninstall TechSmith Camtasia](Uninstall%20TechSmith%20Camtasia.zsh) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Uninstall TechSmith Snagit](Uninstall%20TechSmith%20Snagit.zsh) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Install TechSmith License](Install%20TechSmith%20License.zsh) | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| [Settings TechSmith Camtasia](Settings%20TechSmith%20Camtasia.zsh) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [Settings TechSmith Snagit](Settings%20TechSmith%20Snagit.zsh) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Quits and removes every version of Camtasia or Snagit in `/Applications`, then checks nothing is left
- Writes the TechSmith license key where Camtasia or Snagit looks for it on first launch
- Sets Camtasia and Snagit enterprise preferences (sign-in, updates, tracking, etc.) for all users
- Logs each step to Terminal and a log file

---

## Where It Looks

**Apps:**
```
/Applications/Camtasia*.app
/Applications/Snagit*.app
```

**License key:**
```
/Users/Shared/TechSmith/Camtasia/LicenseKey
/Users/Shared/TechSmith/Snagit/LicenseKey
```

**Preferences:**
```
/Library/Preferences/com.techsmith.camtasia.plist
/Library/Preferences/com.TechSmith.Snagit.plist
```

**Log file:**
```
~/Library/Logs/ORG/<Script Name> <date>.log
/Library/Logs/ORG/<Script Name> <date>.log (no user logged in)
```

---

## How It Works

1. **Uninstall TechSmith Camtasia / Uninstall TechSmith Snagit**
   - Finds every `Camtasia*.app` or `Snagit*.app` in `/Applications`
   - Exits 0 if none are found
   - Quits anything running from a Camtasia or Snagit app
   - Deletes each app it finds, and keeps going if one fails
   - Checks again and exits 1 if anything is still there

2. **Install TechSmith License**
   - Exits 1 if no license key is passed or the product isn't `Camtasia` or `Snagit`
   - Creates `/Users/Shared/TechSmith/<Product>` if needed
   - Writes the key to `LicenseKey`
   - Sets `/Users/Shared/TechSmith` to `777` so every user can read it

3. **Settings TechSmith Camtasia / Settings TechSmith Snagit**
   - Writes each setting to the app's preferences in `/Library/Preferences`
   - Sets the plist to `644` so every user can read it
   - Exits 1 if any setting fails to write

**Camtasia settings:**

| Setting | Value |
|---------|-------|
| `DisableAssetSearch` | `YES` |
| `DisableQuizzingSupport` | `YES` |
| `DisableSigninRequirement` | `YES` |
| `HideRegistrationKey` | `YES` |
| `DisableAutomaticUpdates` | `YES` |
| `DisableAutomaticUpdateChecks` | `YES` |
| `DisableAllUpdateChecks` | `YES` |
| `DisableNetworkExports` | `YES` |
| `DisableEventTracking` | `YES` |
| `CMACFSCaffeinateExport` | `NO` |
| `DisableDynamicCaptions` | `YES` |

**Snagit settings:**

| Setting | Value |
|---------|-------|
| `DisableProductLogin` | `YES` |
| `HideRegistrationKey` | `YES` |
| `DisableCheckForUpdates` | `YES` |
| `DisableTracking` | `YES` |
| `DisableExperiments` | `YES` |
| `DisableVideoCapture` | `YES` |

---

## Usage

Intended to be deployed as Jamf policies:

- Must be run as root
- The uninstall scripts run first to clear out old versions before the new install
- Install TechSmith License runs once per product, with parameter 5 set to `Camtasia` or `Snagit`
- The settings scripts don't need a logged-in user

**Parameters:**

| Parameter | Variable | Description | Default |
|-----------|----------|-------------|---------|
| 4 | `reg_key` | TechSmith license key (Install TechSmith License) | None |
| 5 | `ts_title` | Product to license: `Camtasia` or `Snagit` (Install TechSmith License) | None |

---

## Notes for Developers

- Settings come from TechSmith's Mac enterprise install guides for Camtasia and Snagit
- TechSmith's examples use a plain `defaults write`, which lands in root's preferences when run from Jamf, so these scripts write to `/Library/Preferences` instead
- The uninstall scripts only remove the app bundles, not user preferences or `/Users/Shared/TechSmith`
- The license key only unlocks versions that aren't already registered; it won't overwrite a key that's already entered

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green
