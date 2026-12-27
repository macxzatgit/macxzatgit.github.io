# DadOfRecaps Uploader - public pages (for Google OAuth "In production")

This folder holds the three public pages Google requires before it lets you publish the
External OAuth app to **In production** (Option B - no weekly re-auth):

- `index.html`   - homepage (links to Privacy Policy and Terms)
- `privacy.html` - privacy policy (only the `youtube.upload` scope, token stored locally)
- `terms.html`   - terms of service

Publish them with **GitHub Pages** (public repo, free), verify the domain in Google Search
Console, then fill the Branding page and click **Publish app**.

## 1. Push these pages to a public GitHub Pages repo

Create a new **public** repo named exactly `macxzatgit.github.io` on GitHub
(https://github.com/new -> Repository name: `macxzatgit.github.io` -> Public -> Create repository;
do NOT add a README).

Then in PowerShell:

    cd C:\AI\projects\movie-recap-generator-storyline\youtube-uploader-pages
    git init
    git add .
    git commit -m "DadOfRecaps Uploader pages"
    git branch -M main
    git remote add origin https://github.com/macxzatgit/macxzatgit.github.io.git
    git push -u origin main

## 2. Turn on GitHub Pages

GitHub repo `macxzatgit/macxzatgit.github.io` -> **Settings -> Pages** ->
**Source: Deploy from a branch** -> Branch **main**, folder **/ (root)** -> **Save**.

After ~1-2 minutes these public URLs must open (check in an incognito window):

- Homepage:  `https://macxzatgit.github.io/`
- Privacy:   `https://macxzatgit.github.io/privacy.html`
- Terms:     `https://macxzatgit.github.io/terms.html`

## 3. Verify the domain in Google Search Console (same Google account)

1. Open https://search.google.com/search-console -> **Add property**.
2. Choose **URL prefix** -> enter `https://macxzatgit.github.io/` -> **Continue**.
3. Verification method **HTML file** -> download `google<code>.html`.
4. Save that file into `youtube-uploader-pages\` (next to index.html), then commit and push:

       cd C:\AI\projects\movie-recap-generator-storyline\youtube-uploader-pages
       git add google*.html
       git commit -m "Search Console verification"
       git push

5. Wait ~1 minute for Pages to deploy, open `https://macxzatgit.github.io/google<code>.html`
   (must show its content), then click **Verify** in Search Console.

(HTML tag method works too: put the `<meta name="google-site-verification" ...>` tag in
`index.html`'s `<head>`, push, verify.)

## 4. Fill the Google Auth Platform Branding page

https://console.cloud.google.com/auth/branding (same project):

- **Application home page**:        `https://macxzatgit.github.io/`
- **Application privacy policy link**: `https://macxzatgit.github.io/privacy.html`
- **Application terms of service link**: `https://macxzatgit.github.io/terms.html`
- **Authorized domains** -> Add domain: `macxzatgit.github.io` (hostname only, no https/path)
- **Save**

## 5. Publish the app

https://console.cloud.google.com/auth/audience -> **Publish app** -> **Confirm**
(publishing status becomes **In production**). If the button is still greyed for a few
minutes, wait and reload - Google says settings can take minutes to propagate.

## 6. Re-authorize once in the uploader

In the repo root:

    bats\youtube-upload.bat auth
    bats\youtube-upload.bat status

Approve the browser consent (the "Google hasn't verified this app" warning is expected:
Advanced -> Go to Movie Recap Uploader (unsafe) -> Continue). The new refresh token is
long-lived - uploads/scheduling now run unattended.

## If `macxzatgit.github.io` is rejected as an Authorized domain

Some consoles only accept a domain you own directly. Fallback: use a custom domain you
control - add a `CNAME` file with that domain to this Pages repo, set it under
Settings -> Pages -> Custom domain, add a DNS TXT record for Search Console **Domain**
verification, then use `https://<your-domain>/`, `.../privacy.html`, `.../terms.html` and
add `<your-domain>` to Authorized domains.
