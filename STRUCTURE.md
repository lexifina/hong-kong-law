# Structure

Hong Kong law: every Cap. in the Department of Justice's Hong Kong e-Legislation (HKeL) bulk files, each a folder
named after its number in lower case, in a folder for its kind: the Ordinances in `ordinances/`, subsidiary
legislation (the Cap. number followed by a letter, `Cap. 486A`) in `subsidiary-legislation/`, under the Cap. it is
made under. The Basic Law has its own folder.

## Top-level folders

- `ordinances/`: one folder per Ordinance (`ordinances/cap-1/`, `ordinances/cap-486/`, `ordinances/cap-57/`; 838).
- `subsidiary-legislation/<Cap.>/`: one folder per item of subsidiary legislation, in a folder for the Ordinance it
  is made under (`subsidiary-legislation/cap-1/cap-1a/`, `subsidiary-legislation/cap-57/cap-57a/`; 2,250 under 392
  Caps). `caps.csv` gives each Cap.'s kind (`ordinance` or `subsidiary legislation`) and folder.
- `basic-law/`: the Basic Law of the Hong Kong Special Administrative Region.
- `data/`: tables the tools read (`versions.json`, `labelled.tsv`, and `folders.json`, which maps each Cap. folder's
  name before 2026-12-17 to its path now; `paths.json` holds the same map, with the rules for a new Cap.'s folder, in
  the form the shared publisher reads).
- `tools/`: the build, check and reading scripts (`hkhistory.py` reads a Cap. on a given day).
- `vulnerabilities/` and `visualisations/`: each holds only a `README.md`.

Until 2026-12-17 every Cap. folder was at the top of the repository (`cap-486/`, `cap-486a/`). The commit
`Layout: Caps in ordinances/ and subsidiary-legislation/<Cap.>/` moved them, file for file, with no change to any text. Commits and tags before it hold the old paths (`cap-486/2012-10-01`):
`git log --follow ordinances/cap-486/s-002.md` follows a file across the move, and `tools/hkhistory.py` reads either
layout (`python tools/hkhistory.py 2010-01-01 486 33` still works).

## Inside a Cap. folder

- `README.md`: the Cap.'s provisions and their changes.
- `intro.md`: the long title and commencement.
- `s-033.md`, `s-002A.md`, ...: one file per section (rule, regulation, paragraph), named after the official
  identifier; `sch-1.md` and so on for schedules.
- `order.txt`: the order of the official text.

## Top-level files

- `README.md`: what the repository is, the commands, how the dates and credits work.
- `REPRODUCE.md`: the sources, how the history was built and how it is checked.
- `caps.csv`, `laws.csv`: every Cap. with its kind, folder and versions; every law with the day it took effect.
- `corpus.json`: how global-law reads this repository.

## History

Each commit is the day a change took effect, with the `In-force:` trailer giving the day exactly. Read one Cap. with
`git log -- <its folder now> <cap-N>` (both paths, for the commits before the move) or
`python tools/hkhistory.py <date> <Cap.> [section]`.
