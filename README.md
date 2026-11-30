# Aditya Verma — Personal Site

A simple personal site featuring my robotics, software projects, and computing achievements. Project tabs show one panel at a time, with code, photos, and demo videos. The original layout and styling are preserved. There is no framework or build step.

## Updating the page

- Edit `index.html` to update the introduction or project details.
- Keep source links beside the projects and achievements they describe.
- For another project, add a tab button and its matching panel. Match `aria-controls` to the panel ID and `aria-labelledby` to the button ID.
- `script.js` handles selection, keyboard navigation, and direct links to individual panels. With JavaScript disabled, all panels remain readable.

The previous starter site files are preserved under `archive/`. The root page is the active site.

## Preview and hosting

Serve this folder with any static file server, or deploy it to a static host such as Vercel or GitHub Pages. All asset links are relative, including for the GitHub Pages project path `/personal-site/`. No install or build step is needed.
