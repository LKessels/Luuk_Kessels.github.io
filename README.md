# Portfolio site (GitHub Pages)

Plain HTML and CSS, no build step. Everything is already in the right place.

## Put it online

1. On GitHub, create a repository. For a personal site at `https://<username>.github.io/`, name it exactly `<username>.github.io`. Any other name also works and is served at `https://<username>.github.io/<repo-name>/`.
2. Upload the contents of this folder to the repository root (keep the folder structure, and keep the `.nojekyll` file).
3. In the repository go to Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at the address shown on that page.

## Before you share the link

Search every file for `todo`. Each yellow highlight on the site is something you still have to fill in or confirm, and the highlights disappear once you delete the `<mark class="todo">` tags.

## Add another project

1. Copy `projects/bomberman.html` to `projects/<name>.html` and rewrite the text.
2. Add a screenshot to `assets/img/` and a video to `assets/video/` (muted mp4, H.264, 1280x720 keeps files small).
3. Copy the `<li class="work-item">` block in `index.html` and point it at the new page. Put the project most relevant to the internship first.

## File sizes

GitHub accepts files up to 100 MB and recommends a site under 1 GB. The Bomberman video is about 1 MB, so there is plenty of room.
