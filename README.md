# Aditya Verma — Personal Site

A simple personal site featuring my robotics, software projects, and computing achievements. Project tabs show one panel at a time, with code, photos, and demo videos. The original layout and styling are preserved. There is no framework or build step.

The introduction and profile links appear first. GitHub accounts are labeled primary and secondary. The first achievement tab is Hack Club, with expandable Forge, Macondo, and Stardance sections and expandable projects inside each event. The Autonomous Garden Rover appears under both Forge and Macondo. Other achievements remain in their original tabs.

LinkedIn and Stardance project details are marked as placeholders until confirmed. The YouTube channel and event submissions were identified from the owner's Slack messages and project review threads. No private messages or contact information are included in the page.

The biography and additional Hack Club content incorporate the owner's supplied personal summary. Project descriptions, images, and available demos were checked against the linked GitHub repositories. Images in `assets/hack-*` come from those repositories. Dated project statuses are snapshots, not live results. The original achievement panels and garden-rover descriptions are preserved.

## Updating the page

- Edit `index.html` to update the introduction or project details.
- Replace the LinkedIn and Stardance TODOs when the exact links and submissions are available.
- Keep source links beside the projects and achievements they describe.
- For another project, add a tab button and its matching panel. Match `aria-controls` to the panel ID and `aria-labelledby` to the button ID.
- `script.js` handles selection, keyboard navigation, and direct links to individual panels. With JavaScript disabled, all panels remain readable.

The previous starter site files are preserved under `archive/`. The root page is the active site.

## Preview and hosting

Serve this folder with any static file server, or deploy it to a static host such as Vercel or GitHub Pages. All asset links are relative, including for the GitHub Pages project path `/personal-site/`. No install or build step is needed.
