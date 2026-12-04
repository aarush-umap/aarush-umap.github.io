# Personal site: aarush-umap.github.io

Personal academic homepage for Aarush Umap, served by GitHub Pages at https://aarush-umap.github.io from repo `aarush-umap/aarush-umap.github.io`, branch `main`, folder root.

## Git identity (important)
- Remote: `git@github.com-personal:aarush-umap/aarush-umap.github.io.git`. Always use the `github.com-personal` SSH alias (key `~/.ssh/id_ed25519_personal`), never plain `github.com`. The plain host maps to a different account.
- Author identity is set in the **repo-local** config: `Aarush Umap <aarush.umap@gmail.com>`. The global git config uses the Cornell email; don't use it here.
- `gh` CLI is not installed. Do GitHub web tasks (repo settings, Pages) by hand.

## Stack
- Plain HTML/CSS with no build step and no JS. `.nojekyll` stops GitHub from running Jekyll.
- `index.html` holds the whole page. `css/style.css` holds all styles.

## Layout conventions
- Fixed left sidebar (`aside.sidebar`): photo, name, subtitle, links. The right column (`main.content`) scrolls with the window.
- **Font: Menlo only** (`Menlo, monospace`), headings included. Headings differ only in size. The user asked to keep this "for now".
- Sidebar, gap and content are centered as one block in the viewport via `--left` in `:root`, never closer than 40px to the left edge. Sidebar text has no indent, so it lines up with the photo's left edge.
- Section header: `<h2>` with a gray bottom border.
- Mobile breakpoint is `768px`. Below it the sidebar becomes static and stacks above the content.

## Images
- `assets/img/` holds black placeholder PNGs. Replace one by overwriting it with the **same filename**. CSS crops to a square with `object-fit: cover`.
- New publication thumbnails are named `pub-<slug>.png`. Keep `assets/img/README.md` up to date.
- `assets/files/` is for PDFs (e.g. CV).

## Adding content (newest first)
- News row: `<tr><td class="date">[MM/YYYY]</td><td>Text</td></tr>` in `table.news`.
- Work: copy the commented `<article class="work">` pattern in `#works`. Wrap the user's name in `<strong>` in author lists and the venue in `<em>`.
- Experience / Teaching: copy the commented `.entry` pattern in each section.

## TODO
- LinkedIn and Google Scholar URLs are `#` placeholders in the sidebar.
- About Me text is placeholder.

## Local preview
`python3 -m http.server 8000` from the repo root, then open http://localhost:8000.
