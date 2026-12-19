# Seeking Leaves · Brew Tea, Draw a Card

Draw a cup of Fujian tea for yourself: brew a pack by hand and see which tea card shows up this time.

[简体中文](README.md) · English

## About

Seeking Leaves (寻叶) is a single-file H5 tea-card collecting game. In the **tea workshop** you pick mountain-leaf material, add flowers and walk through seven steps of tea making; the finished tea turns into a pack of its tea type, and opening that pack draws a tea card. All **51 tea cards** are sorted into six tea families: Wuyi rock tea, Fuding white tea, Anxi Tieguanyin, Fujian black tea, Fujian green tea and Fujian scented tea (including one homemade exclusive, "Chrysanthemum Pu'er").

## Features

- **Tea workshop**: 6 mountains × 5 hidden micro-terroirs, 5 flower materials, 7 interactive steps (withering / shaking / fixation / rolling / fermentation / drying / sorting); each finished tea gets a five-dimension flavour profile, a grade and a matching pack
- **Home draws: single / multi**: pick "Single" or "Multi" (up to ten at once, capped by the packs you own so it becomes an N-draw); a **Multi** switch at the bottom turns multi-draw off and returns to the new-style flow with one big floating pack that you tear open one pack at a time
- **Five-dimension flavour radar**: Aroma / Taste / Aftertaste / Liquor colour / Steeping endurance (a single score may exceed 100)
- **Tea binder**: 51 cards filed by tea family and rarity (N / R / SR / SSR / UR), with favourites; open a card to see its radar ranking, tasting notes, valuation, tasting guide and brewing tips
- **Card art**: tea-specific scene illustrations (Danxia cliffs / Taimu clouds / terraced gardens / gongfu hills / jasmine field / osmanthus field) + a gaiwan of liquor + a cinnabar seal, drawn live with Canvas
- **Achievements and trophies, levels, pack pity, shareable cards, gifts**
- **Save export / import / reset** — carry your collection between browsers and devices
- **17 interface languages**
- **AI tea-master "A-Ya"**: a self-drawn chat bubble in the bottom-right corner, wired to a public Dify app out of the box (edit `CFG` in `index.html` to point at your own Dify site and app code)

## Running

**No build step, no dependencies.** Just open `index.html` in a browser; it works offline.

Apart from the AI assistant "A-Ya" in the bottom-right corner connecting directly to the Dify WebApp API when you open it, there are **no network requests**: fonts, illustrations, card faces and all data are inlined in that single `index.html`.

- Online: `https://teacards.app.workbuddy.host/?sharecode=D4LTDZ4NN7` · `https://astarf1sh.github.io/teacards/`
- Repository: `https://github.com/AStarf1sh/teacards`
- Local: double-click `index.html`

Progress, the binder and the language choice live in the browser's localStorage (key `mincha-blobox-v1`; workshop grades are stored separately under `xunye-*` keys). Clearing browser data resets progress; to move to another device, use Save data below.

## Save data

The bottom bar holds Info, Save data, Language and the Multi switch; export and import live under Save data:

| Button       | What it does                                                                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Export & copy | Packs the whole save (cards, binder, level and experience, packs, workshop grades, trophies, draw pity, language…) into one JSON blob in the text box and copies it to the clipboard |
| Download     | Saves it as `xunye-save-YYYYMMDD-HHMM.json`                                                                                                            |
| Import this data | Paste the text, verify it, write it and reload                                                                                              |
| Choose file  | Pick an exported JSON file instead                                                                                                                     |
| Clear data   | Needs a second tap to confirm, then resets everything                                                                                                  |

No account and no server: carry the text or the file to another device and import it; cards, levels and favourites come back as they were.

## AI tea-master "A-Ya" and the Dify knowledge base

- The page embeds a self-drawn chat window "A-Ya" that connects directly to the Dify WebApp API, configured by default as `var CFG = { base: 'https://udify.app', code: '2p2fjBRKb9oXWOs4' }` (around line 10467; `base` is the Dify site, `code` is the app code) and works out of the box. Replace those two values to point at your own Dify site and app code.
- `dify/` is a **knowledge-base package** for the Dify route. Once imported, A-Ya knows all 51 tea cards and, when you tell it which cards you are still missing, can give you the matching brewing recipe and a high-probability pack plan.

## Implementation

A single `index.html` holds all of the HTML, CSS and JavaScript: fonts are inlined as base64, tea illustrations, packs and card backs are drawn live with Canvas / WebGL, and the 51 tea cards and brewing rules are baked into the script. No external libraries, no CDN, no API calls.

## Notes

- This is a personal, non-commercial project. It is rebuilt on the MIT-licensed interaction framework of the open-source draw engine [eric-thy/100bcards](https://github.com/eric-thy/100bcards) as a Fujian tea theme: all legacy characters, history, wishes and other old game content and artwork have been removed and replaced with tea-card data, the tea workshop and tea-themed art.
- The legacy companion pages `privacy.html`, `contact.html`, `terms.html`, `site.css` and the two old edition folders `original/` and `multi/` have been taken down and deleted; this repository keeps only the single tea-card edition `index.html`, and contains no legacy character profiles, copy or images.
- `design/` holds the card-back design draft and notes (not needed at runtime, safe to delete). The repository ships no build scripts: `index.html` itself is the final, runnable, editable artefact.

## License

- The code is released under the [MIT License](LICENSE) — free to use, modify and redistribute.
- The tea-card copy, pack / card-face / card-back artwork and knowledge-base documents are original content of this project and are provided with the code for learning and non-commercial display only; they contain no legacy character profiles or images.

## Disclaimer

- This is an independent personal project, not affiliated with any organisation, tea company or brand.
- Mountains, craft steps, flavours, valuations and grades in the game are playful game settings; they do not describe or promise the quality, price or effect of real tea.
- Card values, rarities and probabilities are game settings and do not constitute any promise or warranty.
- The project is provided "as is", without warranty of any kind; the author is not liable for any direct or indirect loss arising from its use.
- Please do not use this project for commercial purposes.
