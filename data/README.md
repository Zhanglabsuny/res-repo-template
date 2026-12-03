# Data

Raw and large data files stay on lab storage, not in git.
`.raw`, `.mzML`, `.sqlite` and the `data/raw/` and `data/large/` folders are blocked by `.gitignore`.

Fill this in for each dataset:

| Dataset | Where it lives (path, server or DOI) | Size | Notes |
|---|---|---|---|
| example | `/lab-storage/project/raw/` | 120 GB | Orbitrap runs, batch 1 |

Small files (under a few MB) that the code needs to run, like a test sample or a config table,
can go in this folder.
