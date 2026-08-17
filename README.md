# StackFast — DBIS Project Submission

**Team:** Madhav (23B0990), Vivek Vardhan (23B0972), Kishan Teja (23B1061), Nithin (23B0993)
**Public repository:** https://github.com/kvivekvardhan/stack-exchange

## Folder Layout

```
submission/
├── report.pdf              — final project report (4 pages)
├── diffs/                  — unified diffs vs. vanilla PostgreSQL 15.17 (REL_15_STABLE)
│   ├── tuptable.h.diff     — VectorTupleSlot definition
│   ├── execnodes.h.diff    — SeqScanState batch fields
│   ├── nodeSeqscan.c.diff  — vectorized SeqScan loop
│   ├── execScan.c.diff     — batch boundary tracking
│   ├── explain.c.diff      — "Vectorized Seq Scan" plan label
│   └── nodeAgg.c.diff      — Aggregate Passthrough (COUNT/SUM/AVG)
├── new_files/              — files added on top of upstream (all into src/backend/executor/)
│   ├── vecScan.c           → src/backend/executor/vecScan.c
│   ├── vecScan.h           → src/backend/executor/vecScan.h     (private header, included by nodeAgg.c)
│   └── vecPlanner.c        → src/backend/executor/vecPlanner.c
└── test_data/              — schema, loader, benchmark harness, sample data
    ├── DATASET.md              — dataset notes + link to full public dump
    ├── setup_schema.sql        — Posts/Comments/Tags schema + indexes
    ├── load_askubuntu.py       — XML → Postgres loader
    ├── populate_so.sql         — Stack Overflow sample SQL
    ├── run_benchmark.sh        — benchmark driver
    ├── results.md              — recorded benchmark numbers
    └── sample_xml/             — small AskUbuntu sample (Posts/Comments truncated, Tags full)
```

**Note on test data:** A small but real slice of the AskUbuntu dump is included under
`test_data/sample_xml/` (~2.7 MB total) so the loader can be run end-to-end without
downloading the full 5.5 GB archive. The benchmark numbers in `report.pdf` were
measured against the full dump — download the original from the Internet Archive:

> **`askubuntu.com.7z`** &nbsp;—&nbsp; https://archive.org/download/stackexchange/askubuntu.com.7z
> &nbsp;&nbsp;&nbsp;(landing: https://archive.org/details/stackexchange)

**Note on `load_askubuntu.py`:** the loader has hardcoded paths and DB credentials at
the top of the file (it was written for one specific developer machine). Edit the
`EDIT THESE FOR YOUR ENVIRONMENT` block before running, or set
`STACKEX_DATA_DIR=/path/to/xml/dir` to override the data directory without editing.
See `test_data/DATASET.md` for full reproduction steps.

## Reproducing the Diffs

```bash
git clone --branch REL_15_STABLE https://git.postgresql.org/git/postgresql.git
cd postgresql
patch -p1 < ../diffs/tuptable.h.diff
patch -p1 < ../diffs/execnodes.h.diff
patch -p1 < ../diffs/nodeSeqscan.c.diff
patch -p1 < ../diffs/execScan.c.diff
patch -p1 < ../diffs/explain.c.diff
patch -p1 < ../diffs/nodeAgg.c.diff
cp ../new_files/vec*.{c,h} src/backend/executor/
./configure && make -j
```

## Note on `vecScan.c` and `vecPlanner.c` (build integration)

The active vectorization logic lives in the diff'd files (`tuptable.h`, `execnodes.h`,
`nodeSeqscan.c`, `execScan.c`, `explain.c`, `nodeAgg.c`). The standalone files
`vecScan.c`, `vecScan.h`, and `vecPlanner.c` were developed alongside them.

`vecScan.h` is consumed by `nodeAgg.c` (`#include "vecScan.h"`) for shared declarations.

```make
OBJS = \
    ...existing entries...
    vecPlanner.o \
    vecScan.o
```

The full project tree (frontend + backend + setup scripts) lives in the GitHub repo above.
