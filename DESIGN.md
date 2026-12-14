# Profile design

The profile uses a single rainy Seoul illustration. The name, role and location are part of the new artwork. The inline WebP inside `assets/folio/seoul.svg` is a redrawing of the previous cover based on the owner's reference. A clipped SVG layer adds rain over the window, with separate glints on the lights. The motion respects reduced-motion preferences. The three navigation images are local SVGs.

## Screens and art

The project cards are 1920 × 816 WebP compositions. Each combines the project's own screens with a title and a link label. Preserve the aspect ratio of each screen when replacing it. Keep the text equivalent and the destination in README.md up to date.

| Card | Public source | Artwork |
| --- | --- | --- |
| Korean with Madie | [krwm](https://github.com/Shakhzodmir/krwm/tree/24b736c/.github/readme) | Home, Hangul Lab and the Komdori character from assets/bear2.webp |
| GLOW | [game](https://github.com/Shakhzodmir/game/tree/eb4f051/docs/media) | Board cascade, concert, original game logo and pieces |
| AION | [smartcity](https://github.com/Shakhzodmir/smartcity/tree/8aa8fec/docs/screens) | Weather, transit and culture screenshots |
| Odim | [Public product page](https://posetrack.pages.dev/) | Public exercise and progress examples from /home/ekran-segodnya.webp and /home/ekran-progress.webp, plus the site favicon |
| Gapimiz | [g](https://github.com/Shakhzodmir/g/tree/76ae723/docs/screens) | Home, My Day and public/icons/icon-512.png |
| Design archive | [PROJECT](https://github.com/Shakhzodmir/PROJECT/tree/f00bba2/assets/hub) | Daladan, Kitchen and Huquq maktabi |

The first three cards link to small, standalone previews under [profile-lab](https://github.com/Shakhzodmir/PROJECT/tree/main/profile-lab). Each full product is linked separately. The preview page uses the URL fragment to select madie, glow or aion.

## Maintenance

The existing activity workflow updates only assets/dashboard.svg and assets/activity.json. Run `python scripts/build.py --offline` to render the last snapshot. Run `python scripts/snake.py assets` to rebuild the DESIGNER word animation. The older artwork and its renderer remain available for reference. They do not overwrite files under assets/folio.
