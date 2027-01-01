# OHADA (Organisation pour l’Harmonisation en Afrique du Droit des Affaires)

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds the law of OHADA, the organisation that harmonises business law in seventeen African states: its treaty, the uniform acts, which apply directly in every member state, and rules of its Council of Ministers and its Court.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `decision/` | decisions of the Council of Ministers and of the Court | 18 |
| `acte-uniforme/` | uniform acts in French, by subject and year of adoption | 10 |
| `traduction-anglaise/` | English editions of uniform acts and rules, published by OHADA | 7 |
| `reglement/` | regulations of the Council of Ministers and procedural rules of the Court | 6 |
| `traite/` | the treaty of 1993, its revision of 2008 and two seat agreements | 4 |

Each act is one commit, credited to the act and dated by the day it took effect. 1 of the acts have ended: a second commit marks the day after the last day in force and leaves a short note in the folder. To read an act on a day: `python tools/on.py 2011-05-16 acte-uniforme/suretes/1997`.

Language: French (38), English (7).

## Limits of this record

- Each act is given as adopted. Where an act was replaced, both versions are held under their own years; amendments are not worked into earlier texts.
- The French texts in force of the uniform acts on general commercial law (2010), commercial companies (2014) and insolvency (2015) are not held. The English editions published under those names print the texts of 1997 and 1998.
- The accounting act of 2017 is given without the accounting system annexed to it, some 1,190 pages of tables.
- The English edition of the accounting act of 2000 is left out because the published file breaks off at article 34.
- Appointments and staff decisions are left out.
- 28 known acts are left out, each with the reason, in `data/pending.json`.
- 20 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.
