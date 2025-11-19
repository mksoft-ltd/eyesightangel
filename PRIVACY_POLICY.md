# Privacy Policy for Eye Sight Angel

**Last Updated:** November 19, 2025
**Effective Date:** November 19, 2025

## Introduction

Eye Sight Angel ("we," "our," or "the app") is committed to protecting your privacy. This Privacy Policy explains how we handle information when you use our mobile application.

## Our Privacy Commitment

**Eye Sight Angel is designed with privacy as a core principle. We do NOT collect, store, transmit, or share any personal data.**

## Information We Do NOT Collect

We want to be absolutely clear about what we DO NOT do:

- ❌ **No personal information collection** - We do not collect names, email addresses, phone numbers, or any identifying information
- ❌ **No image storage** - Camera frames are processed in real-time and immediately discarded
- ❌ **No facial recognition** - We only detect face position and size, not facial features or identity
- ❌ **No facial data storage** - No biometric data, facial templates, or recognition data is created or stored
- ❌ **No analytics or tracking** - We do not use analytics services or track your behavior
- ❌ **No advertising** - We do not show ads or share data with advertisers
- ❌ **No internet connection** - The app works completely offline and never transmits data over the internet
- ❌ **No third-party services** - No data is shared with any third-party companies
- ❌ **No location tracking** - We do not access or use your location
- ❌ **No usage statistics** - We do not collect information about how you use the app

## Permissions We Require

Eye Sight Angel requires the following permissions to function. Here's exactly what we do with each:

### 1. Camera Permission
**Why we need it:** To detect your face position and measure viewing distance
**What we do:**
- Access your device's front-facing camera
- Process camera frames to detect face position using Google ML Kit (on-device)
- Calculate distance based on face size
- **Immediately discard** each frame after processing
- **Never save, store, or transmit** any images

**What we DON'T do:**
- Store camera images or video
- Perform facial recognition
- Identify individuals
- Create facial templates or biometric data

### 2. Display Over Other Apps Permission
**Why we need it:** To show warning overlays when you're using other applications
**What we do:**
- Display a warning screen when the device is too close to your face
- Show the warning over any app you're currently using

**What we DON'T do:**
- Monitor what apps you use
- Capture screenshots of other apps
- Access data from other applications

### 3. Foreground Service & Notifications Permission
**Why we need it:** To keep monitoring active while the app runs in the background
**What we do:**
- Show a persistent notification that monitoring is active
- Keep the face detection service running

**What we DON'T do:**
- Send push notifications
- Track your activity
- Access notification content from other apps

### 4. Wake Lock Permission
**Why we need it:** To prevent your screen from turning off during monitoring
**What we do:**
- Keep the screen on while monitoring is active to ensure continuous protection

**What we DON'T do:**
- Drain your battery unnecessarily (monitoring can be stopped at any time)

## Data Storage

### What is Stored Locally on Your Device

The only data stored on your device is:

1. **Parent PIN Code**
   - Stored encrypted in Android Keystore (iOS Keychain)
   - Used to protect parent settings
   - Never transmitted or shared
   - Can be reset by reinstalling the app

2. **App Settings**
   - Minimum safe distance preference (e.g., 30cm)
   - Grace period setting (e.g., 2 seconds)
   - Block screen mode preference
   - Stored locally using SharedPreferences
   - Not accessible to other apps

**All data remains on your device and is never uploaded or shared.**

## Face Detection Technology

Eye Sight Angel uses **Google ML Kit Face Detection**, which:

- ✅ Runs entirely **on your device** (no cloud processing)
- ✅ Only detects face **position and size** (bounding box)
- ✅ Does **NOT** perform facial recognition
- ✅ Does **NOT** identify individuals
- ✅ Does **NOT** create facial templates or biometric profiles
- ✅ Processes frames in **real-time** and immediately discards them

**Technical Details:**
- Each camera frame is processed to find face location
- Only the face bounding box dimensions are extracted
- This information is used solely to calculate viewing distance
- No facial features, characteristics, or identity data is analyzed
- No frames are saved to disk or memory beyond immediate processing

## Children's Privacy

Eye Sight Angel is designed to protect children's eyesight. We take children's privacy extremely seriously:

- **No data collection from children** - We do not collect any information from users of any age
- **No profiles** - We do not create user profiles or accounts
- **COPPA compliant** - The app complies with Children's Online Privacy Protection Act (COPPA)
- **Parental control** - Parents set a PIN to control app settings
- **Safe by design** - No internet, no data sharing, no external communication

## Third-Party Services

Eye Sight Angel does **NOT** use any third-party services for:
- Analytics
- Advertising
- Crash reporting
- Data storage
- User tracking

The only third-party component is **Google ML Kit Face Detection**, which:
- Runs entirely on-device
- Does not transmit data to Google
- Does not collect user information
- Is used solely for face position detection

## Data Security

Since we do not collect or transmit data, there is minimal security risk. However, we implement security best practices:

- **Encrypted PIN storage** - Parent PIN is stored using Android Keystore/iOS Keychain
- **Local-only processing** - All face detection happens on your device
- **No network communication** - App does not connect to the internet
- **No data transmission** - Nothing is sent to external servers
- **Sandboxed storage** - App data is isolated from other applications

## Your Rights and Choices

### You have complete control:

- **Start/Stop monitoring** - Enable or disable monitoring at any time
- **Uninstall** - Remove the app to delete all local data
- **Revoke permissions** - Remove camera or overlay permissions in device settings
- **Change settings** - Adjust distance thresholds and behavior preferences
- **Reset PIN** - Reset parent PIN by clearing app data or reinstalling

### To delete all app data:
1. **Android:** Go to Settings → Apps → Eye Sight Angel → Storage → Clear Data
2. **iOS:** Uninstall the app
3. **Or:** Simply uninstall the app

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of any changes by:
- Updating the "Last Updated" date at the top of this policy
- Displaying a notice in the app (for significant changes)

Continued use of the app after changes constitutes acceptance of the updated policy.

## Open Source Transparency

Eye Sight Angel is committed to transparency:
- The app's source code may be reviewed to verify our privacy claims
- You can inspect exactly what the app does with camera access
- No hidden functionality or data collection

## Legal Compliance

Eye Sight Angel complies with:
- **GDPR** (General Data Protection Regulation) - EU privacy law
- **CCPA** (California Consumer Privacy Act) - California privacy law
- **COPPA** (Children's Online Privacy Protection Act) - Children's privacy law
- **Android Privacy Requirements**
- **iOS App Store Privacy Guidelines**

## Contact Information

If you have questions about this Privacy Policy or Eye Sight Angel's privacy practices:

**Developer:** [Your Name/Company]
**Email:** [your-email@example.com]
**GitHub:** [repository-url] (if open source)

## Consent

By installing and using Eye Sight Angel, you acknowledge that you have read and understood this Privacy Policy and agree to its terms.

---

## Summary (TL;DR)

**Eye Sight Angel is a privacy-first app:**

✅ **Zero data collection** - We collect absolutely nothing
✅ **On-device only** - All processing happens on your device
✅ **No internet** - App works completely offline
✅ **No storage** - Camera frames are immediately discarded
✅ **No tracking** - No analytics, no ads, no third parties
✅ **No facial recognition** - Only face position detection
✅ **Open and transparent** - Clear about what we do and don't do

**Your privacy is protected by design, not just by policy.**

---

*This privacy policy is provided in good faith for transparency. Since Eye Sight Angel does not collect, store, or transmit any personal data, there is minimal privacy risk.*
