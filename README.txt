tasks.ashiqur.in (static site)
  index.html                  page shown for https://tasks.ashiqur.in/add/<packed task>
  _redirects                  Cloudflare Pages / Netlify: every /add/* path serves index.html (other hosts: same rewrite rule)
  .well-known/assetlinks.json must be served at https://tasks.ashiqur.in/.well-known/assetlinks.json (content-type application/json,
                              no redirect). Replace the fingerprint with the SHA-256 of the key that signs the installed app:
                              Play Console > Your app > Test and release > App signing > "App signing key certificate" (SHA-256).
                              Add the upload key / debug key too (comma-separated) if you want the link to open debug builds.

GitHub Pages: upload this whole folder's contents to a repository and turn on Pages (Settings > Pages > Deploy from a branch).
  404.html     copy of index.html: GitHub Pages serves it for every unknown path, so /add/<packed task> shows the page
  .nojekyll    makes GitHub publish the .well-known folder (it hides folders that start with a dot otherwise)
  CNAME        the custom domain (tasks.ashiqur.in)
