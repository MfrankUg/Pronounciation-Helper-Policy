# Pronunciation Helper — Legal & Policy Site

Official static website hosting the **Privacy Policy** and **Terms & Conditions** for **Pronunciation Helper** (`com.pronunciationhelper.pronunciation_helper`), developed by **Fralix Mobile Technologies**.

## Live URLs

Once GitHub Pages is enabled on the `main` branch, the pages are served at:

- **Privacy Policy:** `https://mfrankug.github.io/Pronounciation-Helper-Policy/`
- **Terms & Conditions:** `https://mfrankug.github.io/Pronounciation-Helper-Policy/terms.html`

Use the Privacy Policy URL in **Google Play Console → App content → Privacy policy**.

## Structure

```text
.
├── index.html          # Privacy Policy
├── terms.html          # Terms & Conditions
├── styles.css          # Editorial responsive stylesheet
├── assets/
│   └── AppLogo.png     # Pronunciation Helper app icon
└── .nojekyll           # Direct static serving on GitHub Pages
```

## Deployment (GitHub Pages)

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.

## Updating Policies

Edit [index.html](index.html) or [terms.html](terms.html), update the **Last Updated** date in the page header, and push to `main`. GitHub Pages automatically rebuilds and publishes the site within 1–2 minutes.

## License

&copy; 2026 Fralix Mobile Technologies. All rights reserved.
