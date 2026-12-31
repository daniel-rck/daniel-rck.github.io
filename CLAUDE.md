# daniel-rck.github.io

Landing page for all public projects: plain HTML, CSS and JavaScript, no build, no dependencies. `README.md` explains the files, how a repository gets its shelf, and the data files. The skills `projekt` (one project) and `beschreibungen` (all of them) hold the steps for changing project data.

- **A push to `main` is live.** GitHub Pages serves the branch as it is; there is no CI that would catch a broken page.
- **`data/projects.js` is generated and committed to `main` by the *Sync projects* workflow**, daily and after a change to the data files. Don't edit it or commit a local run; pull before you push.
- **`data/overrides.json` and `data/about.json` are keyed by repository name.** When a repository is renamed, rename its keys too. Otherwise its card silently loses its text and category and lands under "Other"; the only hint is a `? … matches no repository` line in the workflow log.
- `amigo-labs/index.html` is a copy of `index.html` with its own title, links and `data-page`. A change to the markup goes into both.
- Every text on the page exists in German and English: `T` in `assets/app.js`, otherwise the data files.
- The code is ES5 style and runs from `file://` too, so no modules and no `fetch`.

There are no tests. After a change, serve the folder (`python3 -m http.server 8899`) and look at `/` and `/amigo-labs/` in both languages, light and dark. For a change to the data or the sync, run `python3 scripts/sync-projects.py`, read the reason it prints for each repository, then `git checkout data/projects.js`.
