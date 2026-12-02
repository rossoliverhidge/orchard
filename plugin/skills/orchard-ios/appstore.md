# Putting an app on the App Store with Orchard

Use this after the app is on TestFlight (`ship_testflight` succeeded). Everything lives in an
`appstore/` folder at the project root, next to the .xcodeproj, project.yml or Package.swift:

```
appstore/listing.json          the listing; you draft it from the code, the user approves it
appstore/demo-account.json     only if the app needs a sign-in; never committed, never uploaded with builds
appstore/screenshots/iphone/   filled by appstore_screenshots
appstore/screenshots/ipad/     filled by appstore_screenshots when the app runs on iPad
```

Add `appstore/demo-account.json` to `.gitignore`.

## The steps

1. **Check the code against App Review first.** Most rejections come from these, so fix any that apply before anything else:
   - The app must do something useful on its own, not just wrap a website (Guideline 4.2).
   - Every permission the app asks for has a clear `NS...UsageDescription` saying why, in plain words.
   - If people can create an account in the app, they must also be able to delete it from inside the app (5.1.1(v)).
   - If the app offers Google, Facebook or similar sign-in, it must also offer Sign in with Apple (4.8).
   - Digital goods and subscriptions must use In-App Purchase. Orchard does not set up In-App Purchases yet; if the app sells anything digital, tell the user before going further.
   - No placeholder text, "coming soon" features, test buttons or broken links anywhere in the app (2.1, 2.2). Never show made-up results when something fails.
   - If the app collects personal data, it needs a way to reach the privacy policy from inside the app (a link in settings is enough).
   - Subscriptions: the purchase screen shows each price and period, a Restore Purchases button, and working links to the Terms of Use and privacy policy (3.1.1, 3.1.2). Buy with `@Environment(\.purchase)`, not `product.purchase()`, or the button does nothing on iPad (2.1).
   - Tracking or the advertising identifier needs App Tracking Transparency and `NSUserTrackingUsageDescription` (5.1.2).
   - Apps using UserDefaults/@AppStorage, file dates, disk space or boot time need a `PrivacyInfo.xcprivacy` in the app target declaring those APIs and their reasons.
   - Health or medical claims only for what the app really does; AI features name the AI service in the privacy section.
   - Anything slow (AI, uploads) shows progress and a time estimate: a reviewer who waits with no feedback rejects under Guideline 4.
   `appstore_check` reads the code for most of these and says which line to fix.
2. **Draft `appstore/listing.json`** from what the code actually does (format below). Read the code to answer the privacy questions truthfully: what is stored, what is sent off the device and to whom (look for network calls, analytics and crash SDKs, sign-in providers). Never invent features.
3. **Ask the user only for what the code cannot tell you**: developer or company name as it should appear, the support email, the App Review contact (name, email, phone with country code), the price (default free), and, if the app has a sign-in, a working demo account. Do not make these up: Apple contacts the reviewer contact and rejects apps whose demo account fails.
4. **Screenshots.** List 3 to 6 screens that show what the app is for in `screens`. Each screen is opened by relaunching the app with its `launch_arguments`, so make the app honour them in Debug builds, for example:
   ```swift
   #if DEBUG
   if ProcessInfo.processInfo.arguments.contains("-screen-history") { selectedTab = .history }
   if ProcessInfo.processInfo.arguments.contains("-sample-data") { store.loadSampleData() }
   #endif
   ```
   Sample data must look like real use (believable names, numbers, dates), never "Lorem ipsum" or "Test 1". Then call `appstore_screenshots`, read every saved PNG, and fix and retake any that show an empty screen, an error, a keyboard over content, or a permission prompt.
5. **Call `appstore_check`** and fix every FIX line. It reads the newest build at Apple, so it also tells you when Apple is still processing it.
6. **The App Privacy label** cannot be set through Apple's API. The check gives the exact answers to pick from your `privacy` section; give them to the user, ask them to set it at https://appstoreconnect.apple.com (their app, App Privacy, then Publish), and once they confirm, set `"label_done": true`.
7. **Show the user the listing** (name, subtitle, description, keywords, category, price, age rating answers, what the privacy section says) and the screenshots, and ask them to approve submitting. Only then call `appstore_submit` with `confirmed: true`.
8. **Afterwards**, `appstore_status` says where the review is. Most apps are reviewed within 24 to 48 hours. If it is rejected, Apple's message is only in App Store Connect: send the user the link it gives, then fix the problem, ship again if code changed, and submit again. An approved app on manual release waits for the user: `orchard appstore release` (CLI) puts it live.

## listing.json

```json
{
  "bundle_id": "com.example.tally",
  "locale": "en-US",
  "name": "Tally Counter",
  "subtitle": "Count anything, fast",
  "description": "Tally Counter keeps simple counts for anything you track.\n\nTap to add one, hold to subtract, and swipe to start again. Your counts stay on your iPhone.",
  "keywords": "counter,tally,clicker,count,score",
  "promotional_text": "Now with history for every counter.",
  "primary_category": "UTILITIES",
  "secondary_category": "PRODUCTIVITY",
  "support_email": "help@yourdomain.com",
  "developer_name": "Jane Smith",
  "price_usd": 0,
  "release": "manual",
  "uses_third_party_content": false,
  "age_rating": {},
  "review": {
    "first_name": "Jane", "last_name": "Smith", "email": "jane@yourdomain.com", "phone": "+44 7700 900123",
    "sign_in": "none"
  },
  "privacy": { "collects_data": false, "data": [], "third_parties": [], "label_done": false },
  "screens": [
    { "name": "Counters", "launch_arguments": ["-sample-data"] },
    { "name": "History", "launch_arguments": ["-sample-data", "-screen-history"] }
  ]
}
```

The values above are only an example of the shape: every value must come from the code or the user.

Rules Apple enforces (the check catches these too):
- `name` and `subtitle` at most 30 characters. `keywords` at most 100 bytes, comma separated, no spaces after commas, and do not repeat the name.
- `description` at most 4000 characters; plain text, describe the app as it is now. Never mention Android or other platforms, prices or "beta".
- Categories: BOOKS, BUSINESS, DEVELOPER_TOOLS, EDUCATION, ENTERTAINMENT, FINANCE, FOOD_AND_DRINK, GAMES, GRAPHICS_AND_DESIGN, HEALTH_AND_FITNESS, LIFESTYLE, MAGAZINES_AND_NEWSPAPERS, MEDICAL, MUSIC, NAVIGATION, NEWS, PHOTO_AND_VIDEO, PRODUCTIVITY, REFERENCE, SHOPPING, SOCIAL_NETWORKING, SPORTS, STICKERS, TRAVEL, UTILITIES, WEATHER. Games add `game_subcategories` (up to 2, such as GAMES_PUZZLE).
- `version` is optional: it defaults to the build's version. To submit a new version after one is live, raise MARKETING_VERSION and ship again first.
- `whats_new` is only used from the second version on.
- `support_url`, `privacy_policy_url`, `marketing_url` are optional. Leave out the first two and Orchard hosts a plain support page and a privacy policy written from the `privacy` section. If you give your own, they must load.
- `release`: `manual` (the user releases it after approval) or `after_approval`.
- `subscriptions` (only for apps that sell subscriptions): `{"name": "Tally Pro", "plans": [{"label": "Monthly", "price": "$1.99", "period": "month"}], "terms_url": "optional, defaults to Apple's standard EULA"}`. Orchard adds the plans, the renewal terms and the Terms of Use (EULA) link to the end of the description: Apple rejects subscription apps without that link in the listing (3.1.2). The products themselves are created in App Store Connect, and the first ones are added to the version by hand on its page.
- `include_china`: false by default. China mainland needs government approvals (and has AI content rules) and blocks the submission without them, so Orchard leaves it off.
- `locale` must be the app's primary language in App Store Connect (the check says which).
- `review.sign_in`: `none`, `apple` (Sign in with Apple only) or `account` (needs `appstore/demo-account.json` with `{"username": "...", "password": "..."}`). `review.notes` is optional; Orchard writes clear notes from the description if you leave it out. Add anything a reviewer needs to find features (hidden gestures, hardware, location).
- `age_rating`: answer from the content. Levels are NONE, INFREQUENT_OR_MILD, FREQUENT_OR_INTENSE for violenceCartoonOrFantasy, violenceRealistic, violenceRealisticProlongedGraphicOrSadistic, profanityOrCrudeHumor, matureOrSuggestiveThemes, horrorOrFearThemes, medicalOrTreatmentInformation, alcoholTobaccoOrDrugUseOrReferences, gamblingSimulated, sexualContentOrNudity, sexualContentGraphicAndNudity, contests, gunsOrOtherWeapons. True or false for gambling, unrestrictedWebAccess (an in-app web browser), userGeneratedContent, messagingAndChat, parentalControls, ageAssurance, advertising, healthOrWellnessTopics, lootBox, sharedLocation (people share their real location with others), datingAndRelationships (dating, or a romantic companion: makes the app 18+), socialMedia (a feed that spreads posts to many people) and socialMediaAgeRestricted (social features are off for under-13s). Anything left out means NONE or false.
- `privacy.data`: one entry per kind of data collected (sent off the device, not data that stays on it), with `type` (Apple's names, such as "Email Address", "Name", "Precise Location", "Crash Data", "Product Interaction", "User ID", "Photos or Videos", "Purchase History"), `purposes` ("App Functionality", "Analytics", "Product Personalization", "Third-Party Advertising", "Developer's Advertising or Marketing", "Other Purposes"), `linked_to_user`, `tracking`, and `why` in plain words. List services that receive data in `third_parties` by product name.

## After submitting: what past submissions taught

- A first app from a new developer account usually gets "Information Needed" (Guideline 2.1) first. Apple asks what the app is for, how to use it, which outside and AI services it uses, which regions, and for a screen recording on a real iPhone from launch to the main feature (and the paywall). Help the user prepare the recording; the review notes already answer the questions.
- For subscription apps with a sign-in, Apple may ask for a second demo account whose subscription has expired. Mention both in `review.notes`.
- A high price can get a "please confirm the price" question (Guideline 3). Say in the notes why it is priced that way.
- Apple's rejection message is only in App Store Connect. After fixing: change what is needed, then on the version page press "Update Review" (Resubmit stays greyed out until then), then Resubmit, or run `appstore_submit` again.
- An expedited review request must be made again on every resubmission; it does not carry over. Only the account holder can request one.
- Apps that preview or run other apps inside them are rejected (2.5.2).

## Things to know

- Submitting changes the live App Store listing data for the next version and sends it to Apple. Never call `appstore_submit` without the user's go-ahead in this conversation.
- Re-running submit after a failure is safe: finished steps are reused.
- A version waiting for review cannot be changed. To change it, cancel it (`orchard appstore cancel`), then submit again.
- The Kids category and In-App Purchases are not handled yet.
