# Dataset

The benchmarks in `report.pdf` were run on the **AskUbuntu Stack Exchange public XML dump**
— roughly 900,000 posts, 1.3 million comments, and a total of ~5 million rows across all
tables (5.5 GB on disk after loading). The full dump is too large to ship inside this
submission archive, so what is included is a small slice plus pointers to the official
source for full reproduction.

## What is included in `sample_xml/`

A representative slice that runs end-to-end through `load_askubuntu.py` in seconds:

| File          | Rows  | Notes                                            |
|---------------|-------|--------------------------------------------------|
| `Posts.xml`   | 2,000 | First 2,000 `<row>` entries from the full dump   |
| `Comments.xml`| 2,000 | First 2,000 `<row>` entries from the full dump   |
| `Tags.xml`    | 3,162 | Full file (small enough to include unmodified)   |

These are valid Stack Exchange XML — same schema as the upstream dump, just truncated.
They are sufficient to verify the schema, loader, and patched executor end-to-end, but
**not large enough to reproduce the timing numbers in the report** — the vectorization
gain only becomes measurable on tables with hundreds of thousands of rows.

## Reproducing the benchmark numbers — full AskUbuntu dump

To reproduce the full 1.05×–1.40× speedup reported in `report.pdf`, download the official
AskUbuntu Stack Exchange data dump from the Internet Archive:

- **Landing page (all Stack Exchange dumps):**
  https://archive.org/details/stackexchange
- **Direct download — `askubuntu.com.7z`** (~1022 MB compressed, ~5.5 GB extracted):
  https://archive.org/download/stackexchange/askubuntu.com.7z

After extracting the 7z archive you will get `Posts.xml`, `Comments.xml`, `Tags.xml`,
`Users.xml`, `Votes.xml`, `Badges.xml`, `PostHistory.xml`, and `PostLinks.xml`.
Only the first three are required by the loader.

## Important: the loader has hardcoded paths

`load_askubuntu.py` was written for one specific developer machine and contains hardcoded
paths and database credentials. **Before running it on any other machine, open the file
and edit the constants in the `EDIT THESE FOR YOUR ENVIRONMENT` block near the top:**

```python
DATA_DIR       = '/home/kishan/Desktop/dbis_project/askubuntu'   # <-- point at your XML dir
DB_NAME        = 'stackfast'
PG_USER_5433   = 'kishan'      # OS user owning the patched cluster on 5433
PG_USER_5434   = 'postgres'    # OS user owning the vanilla cluster
```

Alternatively, set the `STACKEX_DATA_DIR` environment variable to override `DATA_DIR`
without editing the file:

```bash
export STACKEX_DATA_DIR=/path/to/askubuntu/xml
python3 load_askubuntu.py
```

To run against the small sample shipped in this submission, point `STACKEX_DATA_DIR`
at `./sample_xml/`.

## Loading

```bash
psql -h localhost -p 5433 -U postgres -f setup_schema.sql
python3 load_askubuntu.py
```

Run the same against the vanilla instance on port 5434 to populate both engines
identically (the Lockstep Loader described in the report ensures both receive identical
writes in the same order).

## Schema

`setup_schema.sql` creates three tables (`posts`, `comments`, `tags`) plus seven indexes
chosen from the application's query workload. See §2 of `report.pdf` for the full
schema discussion.
