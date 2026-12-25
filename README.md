# Koi Pond Pet — prototype documentation

Standalone documentation page and an original visual demonstration of the three modes found in the inspected v0.3.0 Manifest V3 prototype: Corner, Webpage (default) and Zen Pond. It is not the production extension renderer or an installation/download package.

## Preview
Open `docs/index.html` in a web browser. Select modes, try the sample page's text and button controls, pause/resume the simulated fish, and exit Zen Pond using the exit button or Escape. No external libraries, storage or network requests are needed for the demo.

## Source evidence
Inspected Library ZIP: Koi-Pond-Pet-MV3-v0.3.0.zip, SHA-256:
`d4c2ac81fb010354bcb53730c5ec8a5a671164ec1d40960d0d1211b922465fa2`.

Inspected manifest.json, README.md, popup.js, popup.html, koi-presets.js and relevant content.js mode/pointer-event declarations. They document transparent pointer-through Webpage mode, Corner card, Zen's two fish and exit controls, and local pet-state storage. This package contains neither the source ZIP nor source code or private data, and makes no verified runtime or store-publication claim.

## Release gate
The extension manifest declares `<all_urls>` host permission and content-script matches. Before any public extension release, review and minimise host permissions; check dependencies, data handling and licence/asset rights; run isolated Chrome smoke tests on light and dark sites, all three modes, pointer pass-through, persistence, disabled state, exit/Escape and restricted pages. Do not publish the original package until these gates are addressed.

## Publish documentation only
In a new public documentation-only repository commit `README.md` and `docs/index.html`; choose Settings → Pages → Deploy from a branch → main → /docs. Preserve private extension source.

## Homepage and topics

- **Live demo / homepage:** https://lakeclimber.github.io/koi-pond-pet/
- **Suggested repository topics:** `chrome-extension`, `manifest-v3`, `virtual-pet`, `koi`, `browser-extension`, `github-pages`
