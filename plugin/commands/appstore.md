---
description: Get this iOS app ready for the App Store and submit it for review
---

Use the `orchard-ios` skill and follow its `appstore.md` from the top.
1. If the app has never been shipped, run `/orchard:ship` first: App Store submission uses the newest TestFlight build.
2. Go through the App Review checklist in the code, draft `appstore/listing.json`, and ask the user only for what the code cannot tell you.
3. Take the screenshots with `appstore_screenshots` and look at every one.
4. Run `appstore_check` until nothing needs fixing. Give the user the App Privacy steps it lists and wait until they confirm.
5. Show the user the listing and screenshots. Submit with `appstore_submit` only after they say yes.
6. Tell them what happens next: Apple usually reviews within 24 to 48 hours, and `appstore_status` shows where it is.
