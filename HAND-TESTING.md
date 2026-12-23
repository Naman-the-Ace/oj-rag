# Hand testing OJ RAG

This checklist is for a quick manual smoke test on a local machine. It uses the sample corpus in `corpus/sources`.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

On Windows, if your console cannot display non-ASCII characters (for example `₹` or non-Latin text), run commands with UTF-8 output enabled:

```powershell
$env:PYTHONIOENCODING="utf-8"
```

## Step 1: List files

```powershell
.\.venv\Scripts\ojrag.exe files --corpus corpus/sources
```

Expected: exit code 0. The output lists supported files that were read. A file that cannot be read is listed as unreadable, never silently dropped.

## Step 2: Search

```powershell
.\.venv\Scripts\ojrag.exe search --corpus corpus/sources "liability limit Thornbury"
```

Expected: exit code 0. Top hit should come from `legal/msa-002.txt` and mention the liability limit.

Try a few searches of your own and confirm each hit points to a real source file and location.

## Step 3: Tables and SQL

```powershell
.\.venv\Scripts\ojrag.exe tables --corpus corpus/sources
```

Expected: exit code 0. The table for `accounts/register.csv` is listed as `t0_register_csv` with source path `accounts/register.csv` (stored paths use forward slashes).

```powershell
.\.venv\Scripts\ojrag.exe sql --corpus corpus/sources "SELECT SUM(\"Owed (USD)\") FROM t0_register_csv"
```

Expected: exit code 0. Result is `5032.5` (one row). This is the sum of all numeric `Owed (USD)` values in `accounts/register.csv` (INV-1001 1250.00, INV-1002 480.00, INV-1003 92.50, INV-1004 210.00, INV-1005 3000.00; INV-1006 is `TBC` and is not numeric).

## Try to break it

1. SQL safety:

```powershell
.\.venv\Scripts\ojrag.exe sql --corpus corpus/sources "DELETE FROM t0_register_csv"
```

Expected: exit code 1 with a not-authorized error. Then rerun the Step 3 SUM query and confirm the result is still `5032.5`.

2. Bad files in a folder (empty file, fake PDF, normal text file): `files` should report the unreadable file and still read the normal file (exit code 0).

## Notes

- Supported file extensions: `.pdf`, `.docx`, `.xlsx`, `.csv`, `.eml`, `.txt`.
- Files with unsupported extensions are currently skipped during ingest.
- Use `--json` for machine-readable output when scripting checks.
- `ask --dry-run` can be used to inspect the planned prompt/trace without making a live model API call.
