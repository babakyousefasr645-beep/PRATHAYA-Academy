# Prathaya Spiritual Academy — website package

A standalone, bilingual (Persian/English), responsive static website for Prathaya Spiritual Academy.

## Files
- `index.html` — complete website
- `assets/babak-yousefasr.jpg` — supplied portrait
- `assets/prathaya-emblem.png` — supplied academy emblem artwork
- `assets/prathaya-banner-reference.png` — supplied academy banner artwork

## Publish with GitHub Pages (recommended)
This package is designed to be published as a separate GitHub Pages project.

1. Create a new public GitHub repository, for example `prathaya-academy`.
2. Upload **the contents of this ZIP** (the `index.html`, `assets` folder and this README) to the repository root. Do not upload the outer ZIP itself.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. GitHub will publish the academy at a URL similar to:
   `https://YOUR-USERNAME.github.io/prathaya-academy/`
   Use the exact URL GitHub shows after deployment.

## Connect it to your existing personal website
Your current personal website is:
https://babakyousefasr645-beep.github.io/Babak-Yousefasr/

After the academy has been published:
1. Open the source of your personal website repository (`Babak-Yousefasr`).
2. Find the Academy link in its navigation and the Academy introduction section.
3. Set that link's destination to the exact new GitHub Pages academy URL.
4. Optionally add a link back to the personal website from the academy (already included).

The academy already includes a link back to your personal website. The final academy URL cannot be hard-coded until GitHub creates the new repository URL.

## Contact form behavior
The enquiry form opens the visitor's default email application and prepares an email to `babakyousefasr645@gmail.com`. It does not store submissions in a database. For online form storage/automation, connect a form backend before launch.

## Before launch
- Confirm the final public academy URL and update the Academy link on the personal site.
- Test the email and WhatsApp links.
- Review course descriptions and add confirmed dates, prices, delivery format and policies when ready.
- If you want actual student accounts, paid courses, video hosting or a learning management system, those require a separate backend/platform; this package is a polished public-facing academy website, not a full LMS.
