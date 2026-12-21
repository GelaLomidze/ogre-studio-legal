# Ogre Studio legal information

This repository serves the public directory and approved legal documents for
Ogre Studio games and applications. The site uses static HTML, local CSS and
system fonts. It has no client-side scripts, analytics or site-set cookies.
GitHub Pages handles hosting and any operational logging separately.

## Site layout

- `index.html` lists applications at [the site root](https://gelalomidze.github.io/ogre-studio-legal/).
- `puzzle-game-hub/index.html` is the [Puzzle Game Hub directory](https://gelalomidze.github.io/ogre-studio-legal/puzzle-game-hub/).
- `assets/css/styles.css` provides screen, document and print styles.
- `404.html` uses the project base path so navigation works at any depth.
- `.nojekyll` allows the static files to be served directly.

## Add an application

Choose a permanent lowercase, hyphenated slug. Copy the application directory
page to `<slug>/index.html`, update its metadata, content and contact details,
and add a relative link from the root directory. Keep drafts and review
materials outside this repository. Everything committed here is public.

## Publish approved documents

The following paths are reserved until publication.

| Document | File to add |
| --- | --- |
| Privacy Policy | `puzzle-game-hub/privacy/index.html` |
| Terms of Service | `puzzle-game-hub/terms/index.html` |

Use the same pattern for each app. For each approved document, reuse the page
header and footer, link to `../../assets/css/styles.css`, and link back to
the app with `../`. Inside `main`, use an `article` with the application name,
one document title (`h1`), a `dl` for effective date, last updated date and
version, and a labelled `nav` linking to stable section IDs. Use `time` with
ISO dates, ordered heading levels, readable paragraphs and a contact section.

Publish and check the approved page first. Then link it from the application
page using `privacy/` or `terms/`. Use a `.related` section for links to other
published documents or approved previous versions.

Update the same file in place for each approved revision. Update the dates
and version as approved and preserve all public directory URLs. If required,
retain an approved earlier edition in a versioned subdirectory and adjust its
relative paths. Keep the current edition at the original URL.

## Deploy and verify

GitHub Pages publishes the root of `main` using **Deploy from a branch**.
No build step is required. Review the staged files before pushing. Check
**Settings → Pages** and the Pages deployment for the pushed commit. Open
the reported HTTPS site while signed out. Verify HTTP 200 for the directory,
application, published documents and stylesheet. Follow every active link,
check narrow and wide layouts and print preview, and confirm that an unknown
path returns HTTP 404 with a working link back to the directory.
