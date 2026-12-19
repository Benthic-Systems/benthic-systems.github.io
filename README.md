# Benthic Systems

Organization landing page for Benthic Systems, an independent research
organization. Home of ZEROSAIL, a fan research project to run FGO on a PC.

Live site: https://benthic-systems.github.io/

This repository contains the static HTML, CSS, images, and fonts for that
page. There is no build step and no JavaScript. The page makes no external
resource requests; fonts and images are served from this repository.
Outbound links are plain anchors to the Benthic Systems organization on
GitHub and to the ZEROSAIL, EIGETSU, and MOON ANCHOR live sites and
repositories.

## Status

Static site with no build step or JavaScript. Use the local preview instructions below to view it.

<a name="local-preview"></a>

## Getting started

Serve the repository root with any static file server, for example:

```powershell
python -m http.server
```

Then open the local address printed by the server in a browser. Opening
`index.html` directly as a file also works, because all paths are relative.

## Documentation

- [File map](#files)
- [Asset provenance](#asset-provenance)
- [Font provenance](#font-provenance)
- [License and trademark note](#license-and-trademark-note)

## Files

- `index.html` - the page
- `styles.css` - page styles and bundled font declarations
- `assets/` - hero lockup image and favicons
- `fonts/` - bundled woff2 fonts and their license texts
- `LICENSE` - MIT license for the page code and text
- `.nojekyll` - tells GitHub Pages to serve the files as-is
- `.gitattributes` - keeps the OFL license texts byte-identical (CRLF preserved)

## Asset provenance

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `assets/benthic-systems-horizontal-two-line-on-ink.png` | 51363 | `c2f4d932503b101feaf3073e054a079f8265610bf903e56f0c22c5b5a446a281` |
| `assets/favicon-32.png` | 1020 | `54fcc709d81deafe11bbbf92310daba18915a1f1412b6239692191ea77261c7b` |
| `assets/favicon-16.png` | 508 | `b940d4385ac35152bdcb4c6416c824c0e0af3e025c103efbb6eee0d1b76d638d` |

The lockup PNG is 1280x600 on the ink `#091C20` ground, matching the page
background. It is the only image on the page; the favicon PNGs are browser
chrome only.

## Font provenance

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `fonts/chakra-petch-latin-600.woff2` | 9968 | `a5888696e9eb1b4bbbecc8eb3922b8369f49d4bddb72263e033cbd17f399be76` |
| `fonts/ibm-plex-sans-latin-var.woff2` | 45712 | `e2291e842cf5af167122a22881a740c7f2dda7716f1e8cd76680264f4a859470` |
| `fonts/ibm-plex-mono-latin-400.woff2` | 14648 | `7ced53420784c93cecccb7c27237594f0e41e5a7990581565f0aef8eda9e9d2f` |
| `fonts/ibm-plex-mono-latin-500.woff2` | 14904 | `6e618344335cc436ffd25deba4f4cb5a60ca6c3a4832e67f236ca43922f74eea` |
| `fonts/OFL-ChakraPetch.txt` | 4489 | `af39909c36b215eef56267c54843b6ffa9d2a81a8850fdeffde82bd9e4c58238` |
| `fonts/OFL-IBMPlex.txt` | 4456 | `7e6b2818edbd8f6a01ae80641cc8f16a51080d08fb4e532be3a0b6f74adb07da` |

Fonts are used under the SIL Open Font License 1.1; see the `OFL-*.txt`
files in `fonts/`.

## License and trademark note

Page code and text: MIT, see `LICENSE`. Fonts: SIL Open Font License 1.1,
see `fonts/OFL-*.txt`. The Benthic Systems mark and lockup images are
organization brand assets.

ZEROSAIL is a fan research project and is not affiliated with or endorsed
by TYPE-MOON, Lasengle, Aniplex, or the FGO Project. Fate series and
related names are trademarks of their respective owners.
