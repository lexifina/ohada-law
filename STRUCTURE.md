# Structure

- `acte-uniforme/<subject>/<year>/`: `acte-uniforme/suretes/2010/` is the act on security interests adopted in 2010, and `acte-uniforme/suretes/1997/` the one it replaced.
- `traduction-anglaise/<subject>/<year>/` holds English editions in the same pattern.
- `reglement/` and `decision/` follow issuing body, year and number.

- In an act's folder: `preamble.md`, `art-001.md` and so on, and `annexes.md`, where the act runs in numbered articles without a gap; otherwise the whole text is `text.md`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.
