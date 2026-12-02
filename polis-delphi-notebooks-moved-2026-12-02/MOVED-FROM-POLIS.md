# Polis Delphi notebooks, moved here on 2026-12-02

These files were moved out of the main Polis repository,
[compdemocracy/polis](https://github.com/compdemocracy/polis), where they lived in
`delphi/notebooks/`. They are copied exactly as they were on the `edge` branch at commit
[`e03bca5150eb071b091718767850510ae78194d0`](https://github.com/compdemocracy/polis/tree/e03bca5150eb071b091718767850510ae78194d0/delphi/notebooks),
on 2026-12-02, and removed from the main repository after that.

- `biodiversity_analysis.ipynb`: analysis of the biodiversity conversation dataset
- `vw_analysis.ipynb`: analysis of the VW conversation dataset
- `run_analysis.py`: the same analysis as a script, without Jupyter
- `launch_notebook.sh`: launches Jupyter Lab
- `README.md`: the folder's original README, unchanged

They import the `polismath` package from the Polis repository's `delphi/` directory and read
data from `delphi/real_data/` there, so the paths in them assume a Polis checkout. They are kept
as a record and have not been updated since the move; some imports were already out of date
before it (for example, `participant_stats()` was removed from `polismath`).
