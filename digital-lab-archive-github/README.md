# The Digital Lab Archive (static site for GitHub Pages)

A plain HTML/CSS/JavaScript site. No PHP, MySQL or build step, so it runs on GitHub Pages.

## Deploy
1. On GitHub, create a **new public repository** for the site (for example `digital-lab-archive`, or `YOURNAME.github.io` for a root URL).
2. Upload everything in this folder (keep the `assets`, `data`, `images` folders and the hidden `.nojekyll` file).
3. Repo **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**.
4. After a minute the site is live at `https://YOURNAME.github.io/REPO/`.

## Edit your content
Everything you see is in **`data/content.js`**: your profile, Weeks 1-18 and their activities, the five case studies, and TechXP.
- Replace each `[Placeholder]` / `pending` value. Add activities to a week by copying the example activity.
- Screenshots and evidence: put image files in **`images/`** and write only the file name (e.g. `"week03.png"`).
- URLs must start with `https://`. Dates use `YYYY-MM-DD`.
- Commit the change on GitHub and the site updates itself.

## Important
- This site and its screenshots are **public**. Do not put passwords, phone numbers or anything private in `content.js` or `images/`.
- The five case study repositories are **separate private repos**. Do not copy their source code into this site's repo.
- Give your instructor access to each private repo: Repo → Settings → Collaborators → Add people → their GitHub username → they accept the invite.
- There is no admin login: GitHub Pages cannot run PHP or a database, so content is edited in `data/content.js`.
