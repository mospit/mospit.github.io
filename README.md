# mospit.github.io

My portfolio and capstone journal, published with GitHub Pages at
<https://mospit.github.io/>. The site is built by Jekyll on every push to
`main`. Nothing needs to be installed on your machine.

## Add a journal entry

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`.
2. Start it with this header:

   ```yaml
   ---
   layout: post
   title: "The title of the entry"
   author: Marcus Clark
   date: 2027-01-08
   tags: [DynaMind, Unity]
   read_time: 6 min read
   summary: >-
     One or two sentences shown on the home page.
   ---
   ```

3. Write the entry in Markdown below it. Put images in `assets/img/` and
   include them with a `<figure>` block so they get a caption.
4. Commit and push to `main`. The entry appears on the home page under
   Journal within a minute or two.

Each entry should cover one feature or one problem: how it was built, what
broke, and what to do differently.

## Layout

| Path | Purpose |
|---|---|
| `index.md` | Home page: introduction, featured project, journal list |
| `projects/dynamind.md` | The DynaMind project page |
| `_posts/` | Journal entries |
| `_layouts/` | Page templates (site shell, home, post, project page) |
| `_data/feature.yml` | Summary and status shown on the featured-project card |
| `assets/css/main.css` | Styling |
| `assets/img/` | Images |
| `_config.yml` | Site title, contact details and other settings |

## Check a change before it goes live

After pushing, open the **Actions** tab on GitHub and wait for
**pages-build-deployment** to finish. If it fails, the build log names the
file with the problem. The previous version of the site stays online until a
build succeeds.
