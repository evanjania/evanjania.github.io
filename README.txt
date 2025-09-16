PUBLIC FILES FOR PORTFOLIO (robots.txt, sitemap.xml, opensearch.xml)

DOMAIN
------
Currently set to: evanjania.github.io
If you're using a custom domain (e.g., evan.dev), open each file and replace every 'evanjania.github.io' with your domain.

FILES
-----
1) robots.txt
   Allows crawlers and points them to your sitemap.

2) sitemap.xml
   Lists your site URLs for faster discovery. Update <lastmod> when you make big changes.

3) opensearch.xml
   Lets browsers add your site as a search engine. Keep the <link rel="search" ... href="/opensearch.xml"> in your <head>.

HOW TO USE (GITHUB PAGES)
-------------------------
- Put these three files at the ROOT of your site (same folder as index.html).
- Repo name for a user site should be: evanjania.github.io
- Commands:
    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin git@github.com:evanjania/evanjania.github.io.git
    git push -u origin main

HOW TO USE (NETLIFY)
--------------------
- Make sure index.html and these three files are all in the same folder.
- Drag-and-drop that folder into Netlify (or use the CLI: netlify deploy --prod --dir .)

TEST
----
After deploy:
- https://YOUR-DOMAIN.com/robots.txt  -> should return 200 and show the sitemap line
- https://YOUR-DOMAIN.com/sitemap.xml -> should return 200 and valid XML
- Browser should auto-detect site search via opensearch.xml (may appear in Settings > Search).
