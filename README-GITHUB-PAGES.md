# Temporary GitHub Pages version of Teaching about Grenfell: Education and Social Justice after Disasters

This folder is a quick static conversion of the Canvas Common Cartridge export.

## What is included

- Static HTML pages generated from the Canvas wiki pages.
- Local images, PDFs and audio files copied from `web_resources/`.
- Canvas file links rewritten to local static links.
- Canvas quiz/survey items converted into self-check/reflection pages where possible.
- Simple course navigation and previous/next links.

## What is not included

- Canvas login/enrolment.
- Discussion forums.
- Submission of reflections or quiz answers.
- Gradebook, certificates, completion records or named learner analytics.

## Quick deployment on GitHub Pages

1. Create a new GitHub repository, for example `grenfell-cpd-temp`.
2. Upload everything in this folder to the root of the repository.
3. Commit the files to the `main` branch.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/root`, then save.
7. GitHub will publish the site at a URL like `https://YOUR-USERNAME.github.io/grenfell-cpd-temp/`.

## Existing website option

If your existing website is already on GitHub Pages, you can place this whole folder inside a `cpd/` folder in that repository. The site should then be available at something like `/cpd/`. The links are relative, so it should work from a subfolder.

## Analytics

For temporary use, this package includes no external analytics by default. You can later add Plausible, Matomo or Google Analytics by inserting their script in `index.html` and the page template, but ensure you provide an appropriate privacy/cookie notice.
