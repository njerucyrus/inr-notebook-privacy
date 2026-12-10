# INR Notebook — privacy policy and terms of use

The privacy policy and terms of use for the INR Notebook app, for Android and iPhone, published with GitHub Pages so Google Play has public URLs to link to.

**Privacy policy:** https://njerucyrus.github.io/inr-notebook-privacy/
**Terms of use:** https://njerucyrus.github.io/inr-notebook-privacy/terms.html
**Delete your Smart Scan account:** https://njerucyrus.github.io/inr-notebook-privacy/delete-account.html
**App website:** https://njerucyrus.github.io/inr-notebook-privacy/app/

The app itself lives in a private repository. This one holds these pages and nothing else, so they can be public without the source being public.

The pages are generated. Their text is kept beside the app in `play-store/privacy-policy.md`, `play-store/terms.md` and `play-store/delete-account.md`: edit those, run `python3 play-store/legal_pages.py <path to this repository>`, then commit and push here. Pages redeploys within a minute. Move the "last updated" date whenever the wording changes.

The app website in `app/` is copied from `play-store/website/` in the app repository; its images are made by `play-store/newui_assets.py` from screenshots of the demo build, which holds only made-up records. The privacy policy stays at the root because Google Play links to that address.
