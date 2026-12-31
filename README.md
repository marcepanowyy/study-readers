# Study Readers

Sentence-by-sentence study editions of books, with translation, grammar notes, and vocabulary.

The public site serves only the HTML in `public/`. Language pairs use ISO 639-1 codes:

```text
/{source}/{target}/{book}/
```

Example: `/fr/pl/le-fantome-de-lopera/`

## Current editions

| Path | Book | Pair |
|---|---|---|
| `/fr/pl/le-fantome-de-lopera/` | *Le Fantôme de l'Opéra* by Gaston Leroux | French → Polish |
| `/fr/pl/l-avare/` | *L'Avare* by Molière | French → Polish |
| `/fr/pl/les-aventures-de-pinocchio/` | *Les aventures de Pinocchio* by Carlo Collodi | French → Polish |
| `/es/pl/el-principito/` | *El Principito* by Antoine de Saint-Exupéry | Spanish → Polish |
| `/it/pl/le-avventure-di-pinocchio/` | *Le avventure di Pinocchio* by Carlo Collodi | Italian → Polish |

## Local preview

```bash
python3 -m http.server 4173 --directory public
```

Then open [http://127.0.0.1:4173/](http://127.0.0.1:4173/).

## Cloudflare Workers static assets

```bash
npx wrangler deploy
```

`wrangler.jsonc` publishes the `public/` directory.

## Rights

Edition texts, notes, layout, and reader code: © 2026 Paweł Konop. All rights reserved.

Public-domain source texts remain in the public domain.

Translations and study notes were prepared with the assistance of artificial intelligence and reviewed for this edition.
