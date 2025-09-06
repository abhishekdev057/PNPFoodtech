Slides-PNP
===========

Static slides collection with an index to preview and run a slideshow.

Local preview
-------------

- Open `index.html` in your browser.

Deploy to Netlify
-----------------

Option A — Drag & drop:
- Build not required. Drag the project root folder into Netlify Drop.
- Publish directory: `.` (project root)

Option B — Connect to Git:
- Push this folder to a Git repository (GitHub/GitLab/Bitbucket).
- In Netlify:
  - New site from Git → pick your repo
  - Build command: `none`
  - Publish directory: `.`

We include a minimal `netlify.toml`:

```
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    Cache-Control = "public, max-age=600"
```

After deploy, your site will be available at the assigned Netlify URL. Open `/index.html` to view the slides list or start the slideshow.

