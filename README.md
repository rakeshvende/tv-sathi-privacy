# TV Sathi — Privacy Policy site

This folder is a **standalone**, single-page static site for the TV Sathi app's
privacy policy, ready to deploy to GitHub Pages or any static host.

The canonical, human-readable copy lives at `index.html`. Markdown source for
edits is at `../privacy-policy.md` — keep them in sync if you edit either file.

## Why a separate site?

Google Play requires a **publicly reachable HTTPS URL** for the privacy policy
(see Play Console &rarr; *Policy &rarr; App content &rarr; Privacy policy*). The main
`RakeshPro` repository contains internal product specs that should not all be
published. The cleanest solution is a small, public, single-purpose repo that
hosts only this folder.

## One-time publish (≈5 minutes)

1. Create a new **public** repo on GitHub named `tv-sathi-privacy`
   (or any name; the URL will reflect it).
2. From this folder, push the contents to the new repo:

   ```powershell
   cd D:\RakeshPro\docs\legal\tv-sathi-privacy
   git init
   git checkout -b main
   git add index.html README.md
   git commit -m "Initial TV Sathi privacy policy"
   git remote add origin https://github.com/rakeshvende/tv-sathi-privacy.git
   git push -u origin main
   ```

3. On GitHub: open the new repo &rarr; **Settings &rarr; Pages** &rarr;
   *Source* = **Deploy from a branch**, *Branch* = **main**, *Folder* = **/ (root)**.
   Save. After ~30 seconds, the site is live at:

   ```
   https://rakeshvende.github.io/tv-sathi-privacy/
   ```

4. Open the URL in a browser to confirm it renders. Paste the same URL into Play
   Console &rarr; *Policy &rarr; App content &rarr; Privacy policy*.

## Updating the policy later

Edit `index.html` (and the markdown source if you maintain one), bump the
"Last updated" date in the header, then:

```powershell
git add index.html
git commit -m "Update TV Sathi privacy policy: <what changed>"
git push
```

GitHub Pages redeploys within a minute. The Play Console URL never changes.
