# Tranquille OAuth production verification

Home: https://aman-astromean.github.io/tranquille/
Privacy: https://aman-astromean.github.io/tranquille/privacy.html
Terms: https://aman-astromean.github.io/tranquille/terms.html
Origin: https://aman-astromean.github.io
Scope: https://www.googleapis.com/auth/youtube.readonly

## Scope justification
Tranquille is a browser-based productivity workspace. Optional YouTube authorization lets users browse their own public and private playlists, select a playlist and inspect track metadata and embedding availability. The read-only scope is necessary to retrieve private playlist data for the signed-in user; public URL imports cannot provide the same functionality. The app does not modify or delete YouTube data. Access tokens and returned metadata are kept in page memory; disconnect clears them and requests revocation. Playback uses the official visible YouTube player and respects provider restrictions. Core features work without OAuth.

## Owner checklist
- Verify the authorized domain with Search Console using the Google Cloud project owner/editor account. Google may require DNS-level domain ownership, which a GitHub Pages subdomain cannot provide independently. If so, configure an owned custom domain and update all URLs and origins.
- Configure Branding, Audience (External), Data Access (youtube.readonly only), support and developer contacts, and the legal URLs.
- Test as an approved tester. Record a real English-language screen demonstration showing homepage and privacy links, consent screen and exact scope, private playlist selection, track metadata and visible playback, and disconnect/revoke. Do not expose tokens or passwords. Upload an accessible demo link.
- Publish and submit for brand and sensitive scope verification in Google Auth Platform Verification Center as directed by the console. Do not advertise unrestricted OAuth access until approved.
- After approval, test with an account outside the test list. Check API quota, provider restrictions, and regional availability.

Official requirements: https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification
