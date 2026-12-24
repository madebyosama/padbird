# What remains

As of 24 December 2026. The site is live at https://padbird.vercel.app.

## 1. Test before promoting

- [ ] **DNS method:** run it with `?staging` on a domain you own, including a wildcard (two TXT records with the same name). Never tested, and the wildcard post depends on it.
- [ ] **File method:** get one real certificate. The full flow has only passed against a mock certificate authority. Let's Encrypt staging was only tested up to requesting a certificate.
- [ ] **cPanel guide:** follow it on a real cPanel account and correct any menu names that differ.
- [ ] **acme-challenge post:** try the `.htaccess` rule on a real Apache host.
- [ ] **Deploy button:** use the README's Vercel button once from start to finish.

## 2. Domain (decide before Search Console and promotion)

- [ ] Buy a domain and add it to the Vercel project, or decide to stay on `padbird.vercel.app`.
- [ ] If it changes, replace `padbird.vercel.app` in `index.html`, the blog page, all four posts, `sitemap.xml` and `README.md`. Redirect the old address to the new one.

## 3. Google Search Console

- [ ] Add the site as a **URL prefix** property and choose **HTML tag**.
- [ ] Add the verification tag to the `<head>` of `index.html`, push, then press **Verify**.
- [ ] Submit `sitemap.xml`.
- [ ] Request indexing for the homepage, the blog and each post.

## 4. Content

- [ ] Add three cPanel screenshots to the guide: File Manager with `acme-challenge` open, the Manage SSL sites form, and Force HTTPS Redirect. Hide the username, domain and private key.
- [ ] Retake the README screenshots in `assets/`. They were taken before "Blog" joined the menu.

## 5. Promotion (after sections 1 and 2)

- [ ] AlternativeTo, Product Hunt, Show HN and the Let's Encrypt community. Follow each site's self-promotion rules.
- [ ] Add a description and topics to the GitHub repo.

## 6. Dates to remember

- [ ] **10 February 2027:** Let's Encrypt moves from 90-day to 64-day certificates. Update the homepage FAQ, the renewal date picker's 90-day default in `index.html`, and the cPanel and wildcard posts.
- [ ] **16 February 2028:** it moves again, to 45 days. Update the same places.
- [ ] **Every few months:** recheck the ZeroSSL post's limits, and its "checked in December 2026" note.

## Every new post

Add it to `blog/index.html`, `sitemap.xml` and the "More guides" lists. Use Search Console's search data to choose the topic.
