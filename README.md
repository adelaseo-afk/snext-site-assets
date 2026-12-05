# snext-site-assets

Externally hosted custom CSS/JS for samsungnext.com (Webflow). Served through jsDelivr so the code is not counted against Webflow bandwidth and is cached by browsers.

Files
- site-head.css: site-wide head styles (was Site settings > Custom code > Head)
- site-head.js: site-wide head script
- site-footer.css: site-wide footer styles
- site-footer.js: site-wide footer scripts, in original order

How Webflow references them
- Site settings > Custom code > Head:   link to site-head.css + script site-head.js
- Site settings > Custom code > Footer: nav HTML + link to site-footer.css + script site-footer.js
- URLs are pinned to a commit SHA (https://cdn.jsdelivr.net/gh/adelaseo-afk/snext-site-assets@SHA/file). After changing a file here, update the SHA in Webflow and publish.

Data files (data/)
- data/pf-companies-v3.json: the portfolio directory (used by site-footer.js on /portfolio and the home marquee). To update the list: edit this file on GitHub, copy the new commit SHA, and replace the SHA in the URL inside site-footer.js (search for pf-companies-v3). Then commit site-footer.js, and update the SHA in Webflow Site settings (Head and Footer) and publish.
- data/pf-companies.json and data/blog-posts.json: archived copies of the old Webflow asset files. Not used by the site anymore.

Blog
- Blog posts live in the Webflow CMS (collection Blog Posts). Add or edit posts in the Webflow CMS, set the Published Date, and publish. Each post has its own page at /blog-posts/<slug>; the /blog page lists them newest first. No JSON file to maintain.
