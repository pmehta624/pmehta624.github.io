# Portfolio site

A plain HTML/CSS site, ready for GitHub Pages. No build step.

## Files
- `index.html`: home page (headshot, intro, project grid)
- `index.html` (home, with all projects), `resume.html`, `contact.html` (about + contact): the tabs
- `project-*.html`: one page per project
- `assets/style.css`: all styling (colors and font are at the top)
- `assets/images/`: put your photos here
- `assets/favicon.svg`: browser tab icon
- `404.html`: page shown for broken links
- `sitemap.xml`, `robots.txt`: help search engines find every page

## Optional additions
The site has no visible placeholders. These are ready to switch on when you have the files; each spot has a comment that shows the exact markup.
1. Project photos: save `assets/images/hydration-tracker.jpg` to replace the drawn cover on the HydrateRx card, and add a hero image and gallery on `project-hydration-tracker.html`.
2. Resume PDF: replace `assets/resume.pdf` with a new version, keeping that exact name.
3. If you add a page, add it to `sitemap.xml` too.

## Publish on GitHub Pages
1. Create a repository named `<your-username>.github.io`.
2. Upload everything in this folder (Add file, then Upload files), keeping the `assets` folder structure.
3. Go to Settings, then Pages. Set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
4. The site goes live at `https://<your-username>.github.io` in a minute or two.

## Add a project
1. Copy `project-hydration-tracker.html` to a new name, such as `project-robot-arm.html`, and edit it.
2. In `index.html`, copy one `<a class="card">` block and point it at the new page.
