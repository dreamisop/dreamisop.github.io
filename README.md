# Mohammad Taha Hashmi — Personal Portfolio

A responsive dark personal portfolio built with HTML, CSS and vanilla JavaScript. Designed for GitHub Pages.

## 1. Before publishing

1. Create a GitHub account and choose a username without spaces.
2. Replace every occurrence of `YOUR_GITHUB_USERNAME` in:
   - `index.html`
   - `robots.txt`
   - `sitemap.xml`
3. Replace `YOUR_LINKEDIN_USERNAME` and `YOUR_PUBLIC_EMAIL` in `index.html`, or remove those links if you don't want to publish them.
4. Add your own photograph as `assets/profile.jpg`.
5. Update the project descriptions and statuses so they accurately reflect your real work.

## 2. Add your photo

Put a photo you are comfortable making public at `assets/profile.jpg`.
Then in `index.html`, change:
`src="assets/profile-placeholder.svg"`
to:
`src="assets/profile.jpg"`

Also update the image alt text to describe the image accurately. The social preview image and JSON-LD already point to `assets/profile.jpg`.

## 3. Publish with GitHub Pages

1. Create a **public** repository named exactly `YOUR_GITHUB_USERNAME.github.io`.
2. Upload all files and folders from this project to the repository root (not the ZIP file itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. After deployment, visit `https://YOUR_GITHUB_USERNAME.github.io`.

## 4. Google indexing

1. Open Google Search Console: https://search.google.com/search-console/
2. Add the URL-prefix property `https://YOUR_GITHUB_USERNAME.github.io/`.
3. Complete verification. If using the HTML file method, upload the verification file to the repository root.
4. Submit `https://YOUR_GITHUB_USERNAME.github.io/sitemap.xml`.
5. Inspect the homepage URL and request indexing.

Indexing and ranking are controlled by Google; neither is guaranteed or instant.

## 5. Keep it accurate

- Only list skills you can explain and projects you have actually built.
- Don't claim certifications, employment, or professional security experience unless true.
- Don't publish your home address, personal phone number, school details, date of birth, or private email.
- Use a public contact method only if you are comfortable receiving messages there.

## Files

- `index.html` — content, metadata and structured data
- `styles.css` — responsive design
- `script.js` — mobile navigation and footer year
- `robots.txt` and `sitemap.xml` — crawler guidance
- `assets/` — profile placeholder and favicon
