# Checklist for New App Submissions

Use this checklist before submitting your iOS app to the App Store for the first time.

---

## Xcode Project Checks

- [ ] Debug logs and features to test the app are hidden (marked with #if DEBUG/#endif to hide them from prod).
- [ ] Onboarding flows are complete and free of placeholder or demo content.
- [ ] Test/demo/placeholder data are removed.
- [ ] Relevant Custom iOS Target Properies in Info tab are added including encryption (App Uses Non-Exempt Encryption – NO/YES).
- [ ] Custom iOS Target Properies like use of location, camera, etc. have proper value strings (see samples [here](https://github.com/lukylab/ios-permissions-descriptions)).
- [ ] All permission prompts in UI are shown only as needed and include a clear, user-facing rationale (see samples [here](https://github.com/lukylab/ios-permissions-descriptions)).
- [ ] Bundle identifier in Xcode matches the identifier in the App Store Connect.
- [ ] App state restoration, backgrounding/foregrounding, and error handling (including simulating poor network or low storage) works.
- [ ] It is possible to delete User data (e.g., provide a “Delete Account” option).
- [ ] Analytics for key features (if desired) are added.
- [ ] iCloud container (or any cloud service you use) is deployed to production (not in a development or test environment).
- [ ] StoreKitConfiguration is added to the Schema.
- [ ] PrivacyInfo file is included.
- [ ] AppIcon is in Assets.
- [ ] AccentColor is selected in Assets.
- [ ] Display Name and other fields (version, category, etc.) in General tab are set.

---

## App Store Connect Checks

- [ ] Add and configure all required in-app purchases and subscriptions you want to launch with your app’s first version.
- [ ] Set up app pricing and availability for all countries/regions you intend to target (be aware of local restrictions, e.g., AI in China).
- [ ] Write a clear, descriptive Name (max 30 characters) and Subtitle (max 30 characters) – target your main keywords.
- [ ] Make sure that Name includes the Display Name in Xcode.
- [ ] Optimize the Keywords field: no spaces after commas; don’t duplicate words used in the Title or Subtitle.
- [ ] Fill in both the Main Category and Subcategory.
- [ ] Fill out Support URL (this could be just a simple online document, but it is mandatory) and (if available) Marketing URL (not mandatory).
- [ ] Add Copyright (your personal or company name).
- [ ] Add links to your Privacy Policy, Terms of Use, and License in the App Store description (and provide working URLs in the designated fields).
- [ ] Fill in the Age Rating questionnaire carefully (this affects discoverability and review outcome).
- [ ] Select Content Rights and Main License in the App Information section.
- [ ] Choose manual or automatic release—decide if the app goes live immediately after approval or if you want to release it manually.
- [ ] Upload the required set of screenshots for each device family you support (see below for recommended sizes).
- [ ] Make sure screenshots do not include words like FREE, DISCOUNT, etc.
- [ ] Make sure screenshots have actual screenshots of the the app on them.
- [ ] For sensitive features (e.g., delete account/logout button), attach a screenshot showing them to your notes for reviewers. (Tip: Reviewers sometimes miss these if not shown clearly.)
- [ ] Add an accurate, non-generic Description in your app listing.
- [ ] Include links to the Privacy, Terms and License Agreement (see sample [here](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)) in the app's Description.

---

## Recommended Screenshot Sizes

### iPhone
Up to 3 app previews + 10 screenshots per size:
- 6.7"/6.9" displays:  
  - 1290 × 2796 px, 2796 × 1290 px  
  - 1320 × 2868 px, 2868 × 1320 px

### iPad
Up to 3 app previews + 10 screenshots:
- 12.9"/13" displays:  
  - 2048 × 2732 px, 2732 × 2048 px  
  - 2064 × 2752 px, 2752 × 2064 px

### Apple Watch
Up to 10 screenshots:
- Ultra 2: 410 × 502 px  
- Series 10: 416 × 496 px  
- Series 9: 396 × 484 px  
- Series 6: 368 × 448 px  
- Series 3: 312 × 390 px

### iMessage Apps
Up to 10 screenshots for iPhone 6.7"/6.9" displays:
- 1290 × 2796 px, 2796 × 1290 px  
- 1320 × 2868 px, 2868 × 1320 px

### Mac
Up to 3 app previews + 10 screenshots:
- 1280 × 800 px  
- 1440 × 900 px  
- 2560 × 1600 px  
- 2880 × 1800 px

---

## Additional Tips

- [ ] Test with different App Store Connect users/Apple ID accounts if your app uses sign-in or account management.
- [ ] If using features unique to certain countries (e.g., AI, subscriptions, or specific APIs), verify compliance and availability for each.
