# arrashid.github.io

The portfolio of Abdur Rashid Mondal: https://arrashid.github.io/

Plain HTML and CSS. There is nothing to install or build.

## Change something

Open `index.html` and search for `EDIT:`. Each part of the page starts with such a comment.

| You want to | Search for | Then |
|---|---|---|
| Add a project | `EDIT: PROJECTS` | Copy one `<article class="project">` block and change it. Put its picture in `assets/img/` (WebP, about 1280 px wide). For a project without a picture, copy the `project plain` block |
| Add a job | `EDIT: WORK` | Copy one `<article class="job">` block, newest first |
| Add a skill | `EDIT: SKILLS` | Add one `<li>` line to the right group |
| Change the introduction | `EDIT: INTRODUCTION` | Change the text |
| Change what you learn or are open to | `EDIT: LEARNING` | Change the `<li>` lines |
| Add a contact link | `EDIT: CONTACT` | Add one `<li>` line |
| Change the title in search results | `EDIT: TITLE` | Change the title and both descriptions |

Colours are at the top of `assets/style.css`, once for light and once for dark.

## See it before you publish

```sh
python -m http.server 8000
```

Then open http://localhost:8000/. Opening the file directly does not load the styles.

## Publish

Push to `main`. GitHub Pages serves this folder, and the change is live after a minute or two.

```sh
git add -A
git commit -m "Add a project"
git push
```

| Good to know | |
|---|---|
| Do not add folders named `nearfire` or `wifighter` | Those pages come from their own repositories |
| Keep `.nojekyll` | It tells GitHub to serve the files as they are |
| This repository is public | Do not put private details in it |

## Credits

The font is [Archivo](https://github.com/Omnibus-Type/Archivo), under the [SIL Open Font License](assets/fonts/OFL.txt). The game pictures come from [Nearfire](https://github.com/ArRashid/nearfire) and [WiFighter](https://github.com/ArRashid/wifighter).
