---
description: Sign this iOS app and upload it to TestFlight
argument-hint: "[bundle id]"
---

Use the `orchard-ios` skill.
1. Run `check_build` first and fix any errors.
2. Call `ship_testflight`. If `$ARGUMENTS` names a bundle ID, pass it as `bundle_id`.
3. If it says no Apple developer account is linked, call `connect_apple`, give the user the link, and stop until they say it is done.
4. If it says App Store Connect has no app for the bundle ID, give the user the steps from the message (create the app once in App Store Connect) and stop until they say it is done. Then call `ship_testflight` again.
5. When the upload succeeds, tell the user the version and build number, and that Apple usually takes 5 to 15 minutes to process the build. It then appears in TestFlight for the account's internal testers, and can be picked for an App Store version.
