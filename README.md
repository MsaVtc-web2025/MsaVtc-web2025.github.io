# MSA-VTC (Muniseva Ashram Vocational Training Centre)

This site exists only to serve `/.well-known/assetlinks.json`, which proves to
Android that the **Interview Prep** Android app (`org.msavtc.interviewprep`)
belongs with the web app at
<https://msavtc-web2025.github.io/Interview-Prep-App/>. With it, the app
opens without an address bar.

- The fingerprint is the SHA-256 of the MSA-VTC release signing key (public, not a secret).
- `.nojekyll` stops GitHub Pages from hiding the `.well-known` folder.
- Do not delete this repository while the Android app is in use.

How the app is built: `twa/README.md` in the Interview-Prep-App repository.
