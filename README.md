# Woodle Support

The download, support, and privacy site for **Woodle**, a word ladder puzzle game for iOS —
change one letter at a time to reach the target word.

- Privacy Policy: https://johnpreed.github.io/woodle-support/privacy.html
- Support & FAQ: https://johnpreed.github.io/woodle-support/support.html
- Download: https://johnpreed.github.io/woodle-support/download.html

## Download landing page

`download.html` is a mobile-friendly campaign destination with a direct link to
Woodle's App Store listing (`https://apps.apple.com/app/id6779087533`). Once these
files are published through GitHub Pages, the landing-page URL is:

```text
https://johnpreed.github.io/woodle-support/download.html
```

The page uses plain HTML and CSS, with no JavaScript, cookies, analytics, redirects,
or external asset requests. Campaign query parameters do not change the page or
the App Store destination. No Google Ads conversion tracking is configured; an
outbound App Store click is not proof of an install.

Keep the App Store ID in both download links and the Smart App Banner metadata
in sync if the listing changes. The canonical and Open Graph URLs must also be
updated if the site moves. The homepage links to the download page; the existing
support, privacy, and app-ads.txt URLs are unchanged.

The assets in `assets/` are hosted locally:

- `woodle-icon.png`: resized from the app's icon.
- `woodle-gameplay.jpg`: resized from `Media/Woodle-gameplay-poster-15s.jpg` in
  the game repository.
- `download-on-the-app-store.svg`: Apple's official, unmodified English badge
  from https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg.
  Follow Apple's [marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/)
  when changing its presentation.

No build step is required. To preview from this directory, run
`python3 -m http.server 8000 --bind 127.0.0.1` and open
`http://127.0.0.1:8000/download.html`.

## AdMob app-ads.txt

The canonical file is https://johnpreed.github.io/app-ads.txt. It is maintained
in the root of the separate
[johnpreed/johnpreed.github.io repository](https://github.com/johnpreed/johnpreed.github.io),
with GitHub Pages publishing from `main` and `/`.

This repository also publishes an identical copy from `app-ads.txt` at
https://johnpreed.github.io/woodle-support/app-ads.txt. Keep both files in sync
when updating authorized sellers.

```text
google.com, pub-9864706200027545, DIRECT, f08c47fec0942fa0
```

AdMob discovers the developer website from the App Store's **Marketing URL**
field, displayed as the **Developer Website** link, not the Privacy Policy URL.
Set the Marketing URL to https://johnpreed.github.io/woodle-support/ in App Store
Connect and confirm it appears in the published listing. Google notes that this
field can be edited when launching an app or releasing a new iOS version.
The existing privacy and support URLs can stay unchanged.

AdMob ignores the URL's path and looks for `/app-ads.txt` at the hostname root.
This repository is a GitHub Pages project site under `/woodle-support/`, so its
copy is supplementary and does not replace the canonical root file required
for discovery. No game-source change is needed to publish these files.

After the file and developer website link are public, open AdMob's **Apps >
View all apps > app-ads.txt**, expand the app, and select **Check for updates**
if available. Allow at least 24 hours for the verification status to update;
recent App Store listing changes can take longer.

References: [Google's app-ads.txt setup guide](https://support.google.com/admob/answer/9363762)
and [GitHub Pages site types](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

## Contact

- Email: **woodle.support@gmail.com**
- Or open an issue in this repository.
