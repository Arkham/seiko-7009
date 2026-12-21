# Credits and references

This is an independent educational reconstruction, not an official Seiko product. The [MIT License](LICENSE) covers the project’s original code and documentation. It does not grant rights to Seiko trademarks or third-party materials, which remain subject to their own terms.

## Design references

- [Mechanical Watch by Bartosz Ciechanowski](https://ciechanow.ski/mechanical-watch/) inspired the interactive studies and exploded views.
- [Seiko 7009A technical guide](https://myretrowatches.co.uk/wp-content/uploads/2021/11/SEIKO-7009A-SERVICE-MANUAL.pdf): bundled as `public/7009A.pdf`. The manual is not covered by the MIT license.
- [17jewels: Seiko 7009A](https://17jewels.info/movements/s/seiko/seiko-7009a/): movement photographs used to estimate part profiles and register the comparison cameras. The assembled back, rotor-off movement, main plate, and calendar photos are from this collection. The Magic Lever and pallet bridge close-ups were supplied separately. The photographs in `public/overlays/` are not covered by the MIT license.
- [Seiko Museum: Magic Lever](https://museum.seiko.co.jp/en/knowledge/trivia04/), [My Retro Watches: 7009-8081 restoration](https://myretrowatches.co.uk/seiko-7009-8081-blog/), and [Wycombe Watchsmiths: 7009 restoration](https://www.wycombewatchsmiths.co.uk/covid-19-lock-down-project-1981-seiko-7009-8210-restoration-part-6) informed the winding mechanism, dial, and keyless works.
- [Seiko Design](https://by.seiko-design.com/en/stories-en/typeface-2/) documents the typography. `src/Wordmark.elm` uses the [Seiko wordmark outline](https://www.seikowatches.com/us-en/-/media/Images/GlobalEn/Seiko/Home/common/SeikoLogo/SeikoLogo-white.svg).
- Engraving artwork in `src/marks/` uses outlines from Kim’s [f.k Kikai Chokoku](https://font.kim/) v0.320. The typeface is an approximation, not an authenticated factory font.

## Software and fonts

Third-party software retains its own licenses. See `elm.json` and `package-lock.json` for the exact dependency versions.

- [Elm](https://elm-lang.org/) and [Three.js](https://threejs.org/) provide the application runtime and rendering.
- [Replicad](https://replicad.xyz/) supplies the WebAssembly bindings for [Open CASCADE](https://dev.opencascade.org/). The `replicad-opencascadejs` package is licensed under LGPL-2.1-only.
- [PDF.js](https://mozilla.github.io/pdf.js/) renders the bundled service manual.
- [Lucide](https://lucide.dev/) supplies the interface icons. [Fontsource](https://fontsource.org/) provides Jost, Noto Sans Display, and IBM Plex Mono under the SIL Open Font License.
