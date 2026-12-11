# Portfolio site

A plain HTML/CSS site, ready for GitHub Pages. No build step.

## Files
- `index.html`: home page (headshot, intro, project grid)
- `about.html`, `resume.html`, `projects.html`, `contact.html`: the tabs
- `project-*.html`: one page per project
- `assets/style.css`: all styling (colors and font are at the top)
- `assets/images/`: put your photos here
- `assets/resume.pdf`: add your resume with this exact name

## Before publishing
Placeholders show up in red with a dashed underline, and grey boxes mark where images go. Search the files for `TODO` to find every one.
1. Add your last name to the `<title>` in each page.
2. Add `headshot.jpg`, `portrait.jpg` and `hydration-tracker.jpg` to `assets/images/`, plus `assets/resume.pdf`.
3. Put your LinkedIn URL in `index.html` and `contact.html`, and your email in `contact.html`.

## Publish on GitHub Pages
1. Create a repository named `<your-username>.github.io`.
2. Upload everything in this folder (Add file, then Upload files), keeping the `assets` folder structure.
3. Go to Settings, then Pages. Set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
4. The site goes live at `https://<your-username>.github.io` in a minute or two.

## Add a project
1. Copy `project-hydration-tracker.html` to a new name, such as `project-robot-arm.html`, and edit it.
2. In `index.html` and `projects.html`, copy one `<a class="card">` block and point it at the new page.
