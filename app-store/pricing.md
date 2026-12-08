# Launch pricing decision

## Recommendation

Launch CaptionPeel at **US $3.99**, as a one-time Mac App Store purchase, with no In-App Purchases, subscriptions, feature gates, or launch discount. Use the United States as the base storefront and let App Store Connect calculate the comparable prices elsewhere.

This is the right opening position for a focused, offline utility: it is inexpensive enough to be an easy purchase for a task-specific need, while acknowledging that the paid edition delivers convenient installation and automatic updates. The complete GPLv3 source and direct-download edition remain free, so the price must stand on convenience and support—not on withholding functionality.

## Market check

The closest recent public comparables we could verify are intentionally broad rather than exact matches:

- Formattery offers on-device OCR and SRT generation as part of a universal file-conversion app at a $2.99 lifetime price.
- Caption Comet, a more expansive captioning and rendered-video product, publicized a $14.99 lifetime launch price.
- Subtitle Forge is a broader subtitle toolbox with conversion, transcription, translation, and multiple formats.

CaptionPeel is narrower than those products but has a clear, privacy-preserving burned-in-caption workflow. $3.99 positions it above the lowest universal-utility anchor without pretending to be a full transcription or subtitle-authoring suite.

## Why not a different launch price?

- **$2.99:** attractive, but leaves little room for a later promotional discount and understates the specialized, offline workflow.
- **$4.99–$5.99:** reasonable after proven demand, but adds friction to an unknown first release whose source is freely available.
- **$9.99+:** better suited to apps that add audio transcription, translation, multi-format workflows, or advanced authoring.
- **Free with paid unlocks or a subscription:** conflicts with the simple product promise and introduces StoreKit, entitlement, privacy, and review complexity without a recurring service cost.

## Revisit after launch

Keep $3.99 for the initial 60–90 days. Then review App Store Connect sales, proceeds, conversion, and ratings together with qualitative support feedback. Test a scheduled price promotion only after the baseline is established; Apple permits price changes and schedules them in App Store Connect. Do not change the GitHub/direct-download edition’s GPLv3 availability as part of this experiment.

## Sources

- Apple’s [pricing and availability reference](https://developer.apple.com/help/app-store-connect/reference/pricing-and-availability/app-pricing-and-availability) confirms that price, storefront availability, scheduled changes, and educational availability are App Store Connect settings.
- Apple’s [set a price guide](https://developer.apple.com/help/app-store-connect/manage-app-pricing/set-a-price) documents the U.S.-base-price approach and automatic comparable prices across storefronts.
- Public developer listings used as directional—not exhaustive—comparables: [Formattery](https://www.reddit.com/r/iosapps/comments/1sw30x9/iosmac_free_w_iap_299_lifetime_50_off_formattery/) and [Caption Comet](https://www.reddit.com/r/SideProject/comments/1us13uj/i_built_a_mac_app_for_local_ai_captions_because_i/).
