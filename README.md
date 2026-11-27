# Savari test builds

Latest test APK: **v0.8.0** — TEST build. Adds **soft block**: when you block a driver in the dashboard, they can still open the app, pay and toggle ON/OFF, but **auto-accept stops working** for them. Also includes the 0.7.9 GPay-pause change. Built on the trusted 0.7.4 base.

**How to test the block:** install 0.8.0 on a test phone → in the dashboard, Block that driver's number → open Savari on the phone and toggle ON → rides are NOT auto-accepted. Unblock → auto-accept works again. (The app picks up the block on its next open/refresh.)

**Download:** [savari-latest.apk](https://github.com/Niranjan266/savari-builds/raw/main/savari-latest.apk) · [savari-0.8.0.apk](https://github.com/Niranjan266/savari-builds/raw/main/savari-0.8.0.apk)

Install over the existing app (same signing key). Not in production — production stays on 0.7.8.
