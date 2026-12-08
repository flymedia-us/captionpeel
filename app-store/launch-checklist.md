# macOS App Store launch checklist

This checklist distinguishes reproducible repository work from private Apple-account
actions. Do not commit signing certificates, provisioning profiles, API keys,
banking or tax data, personal contact details, or the eventual Apple ID.

## Ready in the repository

- [x] Bundle ID is `com.FlyMedia.CaptionPeel`.
- [x] Initial marketing version and build are `1.0.0 (1)`.
- [x] macOS category is Utilities.
- [x] App Sandbox and user-selected read/write file access are enabled.
- [x] Privacy manifest declares no collected data and no tracking.
- [x] Export-compliance setting declares no nonexempt encryption.
- [x] Product-page copy, release notes, privacy response, TestFlight notes, and review notes are prepared in this directory.
- [x] Launch price is documented as a US $3.99 one-time purchase in [`pricing.md`](pricing.md).
- [x] The GPLv3 public/direct channel and App Store licensing policy are documented in [`licensing.md`](licensing.md).
- [x] The GPLv3 license is supplied in the direct-download DMG, not bundled into the separately licensed App Store binary.
- [x] Legacy raster app icons have been removed in favor of the origin-provided Icon Composer package.

## Complete in App Store Connect and the Apple Developer account

- [ ] The Account Holder accepts the active Paid Apps Agreement and completes banking and tax setup. Paid apps cannot be submitted until this is active.
- [ ] Create the macOS app record: CaptionPeel, primary language English (U.S.), bundle ID `com.FlyMedia.CaptionPeel`, and SKU `captionpeel-macos-001`.
- [ ] Confirm the app name is available.
- [ ] Set public distribution, US $3.99 as the base price, all eligible storefronts, and Apple-managed comparable local prices. Do not select pre-order or create an In-App Purchase.
- [ ] Leave the Apple Standard EULA in place; do not upload a custom EULA.
- [ ] Enter the privacy policy URL and publish the **No data collected** App Privacy response from [`privacy.md`](privacy.md).
- [ ] Complete the age-rating questionnaire truthfully. This utility has no user-generated content, in-app controls that restrict content, age-gated content, gambling, advertising, medical information, or parental controls. Select **Not Applicable** under Age Categories and Override unless the final questionnaire says otherwise.
- [ ] Complete the EU Digital Services Act trader declaration. A paid app offered by Fly Media LLC will likely be a trader; confirm with the company’s legal decision and provide the required displayed contact details and verification documents. This data belongs only in App Store Connect.
- [ ] Complete content-rights, advertising, and all territory-specific declarations from the final distribution plan.
- [ ] Add the manual screenshots (one to ten opaque PNG or JPEG images) for the macOS `en-US` product page. Each must be 16:10 at one accepted Mac size: 1280×800, 1440×900, 2560×1600, or 2880×1800.
- [ ] Enter the App Review contact details and the notes from [`review-notes.md`](review-notes.md).

## Build, upload, and submit

- [ ] Confirm an **Apple Distribution** certificate and an App Store provisioning profile are available for team `BJZSH247Q9`. The local Developer ID identity is only for the direct-download DMG and cannot sign an App Store upload.
- [ ] Archive the Release target with App Store distribution signing (not the Developer ID signing/notarization path used for the direct-download DMG).
- [ ] Increment `CURRENT_PROJECT_VERSION` before each subsequent upload; App Store Connect uses the bundle ID, marketing version, and build string to identify a build.
- [ ] Upload the archive with Xcode or Transporter, then wait for processing to finish.
- [ ] If using TestFlight externally, paste [`testflight-notes.md`](testflight-notes.md) into Beta App Review Information and test the complete open → select region → extract → edit → export flow.
- [ ] Select the processed build for macOS version 1.0.0 and resolve all processing warnings.
- [ ] Add the version to a submission and submit it for review.

## Final release gate

- [ ] Build and test with the Xcode version that successfully compiles the Icon Composer `.icon` asset.
- [ ] Verify the app icon in Finder, Launchpad, and both light and dark appearances.
- [ ] Verify opening, scanning, editing, exporting, cancellation, and sandbox file access on a clean Mac user account.
- [ ] Review the final privacy policy, product-page metadata, screenshots, price, and territories against the shipped build.
- [ ] After approval, update the separate `flymedia-us/apps` website repository with the actual App Store URL and set `CAPTIONPEEL.APP_STORE_LIVE` to `true`, then deploy it. Keep the product, support, and privacy URLs in [`metadata/en-US.md`](metadata/en-US.md) live before the App Store page is public.

## Current Apple documentation

- [App pricing and availability](https://developer.apple.com/help/app-store-connect/reference/pricing-and-availability/app-pricing-and-availability)
- [Upload builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds)
- [App information](https://developer.apple.com/help/app-store-connect/reference/app-information/app-information)
- [Set an app age rating](https://developer.apple.com/help/app-store-connect/manage-app-information/set-an-app-age-rating)
- [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications)
- [EU Digital Services Act trader requirements](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements)
