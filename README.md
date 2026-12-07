# tadhkiruk.app — public website

Plain static HTML/CSS. No build step, no dependencies, independent of the Flutter app.

- Arabic (default, RTL) at the root; English under `/en/`.
- Pages: home, privacy, terms, support, delete-data.
- Contact address used everywhere: `support@tadhkiruk.app`.

## Deploy (Cloudflare Pages, free)

1. Register `tadhkiruk.app` at Cloudflare Registrar (sold at cost).
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Upload assets,
   drag in this `website/` folder (or connect the git repo and set the build
   output directory to `website`, with no build command).
3. Pages project → Custom domains → add `tadhkiruk.app`.
4. Email → Email Routing → create `support@tadhkiruk.app` forwarding to your
   real inbox, and confirm the verification email.

## URLs to give the stores

- Privacy policy: https://tadhkiruk.app/privacy.html
- Account/data deletion: https://tadhkiruk.app/delete-data.html
- Support: https://tadhkiruk.app/support.html

When the policy text changes, update `privacy.html`, `en/privacy.html`, and
`lib/features/settings/presentation/screens/privacy_policy_screen.dart`
together, plus the "last updated" date in each.

## Keep the site in step with the app

Whenever a release changes something a visitor can see, update the site in the
same pass and push it:

1. `index.html` and `en/index.html` together (features, what is free, Plus wording).
2. `version.json` (latest Android and iOS versions, release notes).
3. Store links and social links: hero buttons on both home pages, the footer
   line on all ten pages, and `installUrl` / `sameAs` in the JSON-LD block.
4. Never claim Sharia board review until written approval exists.

Current links:

- App Store: https://apps.apple.com/app/id6823691235
- Google Play: https://play.google.com/store/apps/details?id=com.tadhkiruk.app
- YouTube: https://www.youtube.com/@tadhkiruk_app
- TikTok: https://www.tiktok.com/@tadhkiruk.app
- Instagram: https://www.instagram.com/tadhkiruk.app/
