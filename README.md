# Mora language packs

Translation data for the **Mora: English for Kids** app: one JSON file per home language, in a folder per set
(`v1/`, `v2/`), each with a `manifest.json` listing its packs and their revisions.

An app version reads the set it was built for (`v<PACKS_VERSION>/<code>.json`), so a newer release never changes what an
older one sees. The app downloads a pack once, when a grown-up chooses that language in Parents → Settings, keeps it on the
phone, and replaces it quietly when the app moves to a newer set or a translation here is corrected. A pack is plain data
(a flat object of English text → translation); the app never runs anything from it.

Served by GitHub Pages: `https://abhaysardhara.github.io/mora-language-packs/v<N>/<code>.json`

These files are generated from the hand-written translation sources in the app's repository; do not edit them here.
