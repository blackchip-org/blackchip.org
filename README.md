# blackchip.org

This is a static site — no build step required. The published site lives
entirely under [site/](site/); everything else in the repo (specs, this
README) is project material that isn't served.

## Development server

To preview the site locally, serve the `site` directory over HTTP (opening
`site/index.html` directly as a `file://` URL will work for basic viewing,
but a server is more reliable for testing links and asset paths).

Using Python (no install required if you have Python 3):

```bash
python3 -m http.server 8000 --directory site
```

Then open http://localhost:8000 in your browser.

Alternatively, using Node:

```bash
npx serve site
```

Stop the server with `Ctrl+C`.
