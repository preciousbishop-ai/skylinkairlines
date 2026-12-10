SKYLINK AIRLINES — STATIC WEBSITE

Pages
- index.html: homepage (the file Hostinger serves at the domain root)
- about.html: company vision and current status
- contact.html: enquiries page; official email is still a marked placeholder
- styles.css and favicon.svg: shared site assets
- skylink-airlines.html: redirects old links to index.html

Local preview
Run `python3 -m http.server 8765` in this folder, then open
http://localhost:8765/ in a browser. There is no build step or package install.

Hostinger Git deployment
1. In hPanel, open Websites > Manage site > Advanced > Git.
2. Connect the GitHub account with access to
   https://github.com/preciousbishop-ai/skylinkairlines
3. Select that repository and the branch that contains these files.
4. Set the deployment/root directory on the hosting account to `public_html`.
   The files in this repository root are deployed INTO `public_html`;
   do not set the destination to `public_html/public_html`.
5. Deploy, then turn on Auto-deployment for the selected branch if needed.
6. Check the live domain at /, /about.html, and /contact.html. Verify that
   styles.css and favicon.svg load, and that HTTPS is active.

If Hostinger is already connected, check that its selected branch and
`public_html` target match these settings. A push to that branch should
trigger the existing auto-deployment; the deployment history in hPanel
shows the result.

Before treating the site as final public information
- Replace `[Official contact email to be added]` in contact.html with a real
  address and update the footer contact text on all three pages.
- Replace development-stage text once approved routes, booking links,
  operations and company details are available. Do not publish invented
  operational claims.

Deployment reference:
https://www.hostinger.com/support/1583302-how-to-deploy-a-git-repository-in-hostinger/
