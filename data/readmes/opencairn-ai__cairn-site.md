[![Codename: OpenCairn. The sovereign, open source AI stack. A Mozilla × Mila research collaboration.](.github/banner.png)](https://opencairn.ai)

# OpenCairn website

The website of OpenCairn, the sovereign, open source AI stack from [Mozilla](https://www.mozilla.org/en-US/) and [Mila](https://mila.quebec/en): [opencairn.ai](https://opencairn.ai).

## Layout

```
public/
  index.html                              Page structure and the architecture schema (no copy)
  copy/en.js, copy/fr.js                  All the text on the page, one file per language
  css/styles.css                          Styles; light and dark color tokens at the top
  js/app.js                               Fills in the copy; pop-ups, theme switch
  fonts/SpaceGrotesk-Variable.woff2       Brand typeface, from the design system (OFL)
  assets/opencairn-logo*.svg              Wordmark, light and dark, from the design system
  assets/cairn-logo*.svg                  Previous wordmark, not used by the site
  assets/og-card.png                      Share card for link previews (the image a link shows)
  site.webmanifest, robots.txt, sitemap.xml
reference/og-card/og-card.html            An earlier HTML version of the share card; kept for reference
TEMPLATES.md                              The shared templates (intro, table, filters, card…) for any new page
.github/workflows/pages.yml               Publishes public/ to GitHub Pages on every push to main
.github/banner.png                        Banner at the top of this README (not published)
```

## Contributing, security and conduct

See [CONTRIBUTING.md](CONTRIBUTING.md). To report a vulnerability, see [SECURITY.md](SECURITY.md). Do not open a public issue for it. Everyone follows the [code of conduct](CODE_OF_CONDUCT.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). One part has its own license:

- Space Grotesk (`public/fonts/`): SIL Open Font License, see `public/fonts/OFL.txt`.

The license gives no right to use the OpenCairn name and logos (section 6 of the license).
