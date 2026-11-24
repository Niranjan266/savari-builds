# Savari test builds

Latest test APK: **v0.7.9** — GPay fix to TEST: pausing Savari for a payment now also turns off its Notification access (a second screen-access service that stayed on when you only turned off Accessibility). Built on the trusted 0.7.4 base.

**Test on a real phone with GPay** — emulators can't exercise UPI. Flow: open Savari → "Pause for UPI payment" → pay in GPay. If GPay still blocks, the card now has a one-tap "Turn off Notification access" too.

**Download:** [savari-latest.apk](https://github.com/Niranjan266/savari-builds/raw/main/savari-latest.apk) · [savari-0.7.9.apk](https://github.com/Niranjan266/savari-builds/raw/main/savari-0.7.9.apk)

Install over the existing app (same signing key). Not yet in production — production stays on 0.7.8 until this is verified.
