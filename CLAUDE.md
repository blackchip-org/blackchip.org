This is the website for blackchip.org.

Directories contain the following:

- site: The website itself — everything served over HTTP
  - site/fonts: Fonts that are used for rendering the pages
  - site/images: Icons and other images used by the pages
- specs: Specifications on how to build the site

Everything outside of `site/` (this file, README.md, specs/) is project
material, not part of the published site.

## Local development server

This is a static site with no build step. To test changes, serve the
`site` directory over HTTP rather than opening files directly:

```bash
python3 -m http.server 8000 --directory site
```

Then open http://localhost:8000 in a browser. Alternatively, `npx serve
site` works if Node is available. See [README.md](README.md) for details.
