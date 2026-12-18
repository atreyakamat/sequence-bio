# DNA Sequence Workbench

A local-first starter project for Sanger DNA sequence comparison, ClustalW alignment, chromatogram quality review, and repeat-by-repeat codon analysis.

> **Scientific status:** This is a development starter, not validated diagnostic or publication software. It flags evidence for researcher review. It does not diagnose contamination, prove a polymorphism, or silently modify sequence data.

## What is included

- **PRD and product scope:** `docs/PRD.md`
- **System architecture:** `docs/ARCHITECTURE.md`
- **Scientific methods and coordinate handling:** `docs/SCIENTIFIC_METHODS.md`
- **UI and code design principles:** `docs/DESIGN_PRINCIPLES.md`
- **Validation plan:** `docs/VALIDATION_PLAN.md`
- **Milestones:** `docs/ROADMAP.md`
- **Detailed coding-agent brief:** `prompt.md`
- **Python API:** FastAPI + Biopython + ClustalW command-line integration
- **React UI:** reference/forward/reverse inputs, repeat report, QC findings, trace display, review actions, exports
- **A1164 example bundle:** user-supplied FASTA-like text files, AB1 files, and PVX CDS reference under `examples/A1164/`

## Core workflow

1. Upload one reference coding DNA sequence.
2. Upload a forward read (CSNF in the supplied example) as FASTA, AB1, or both.
3. Upload a reverse read (CSNR in the supplied example) as FASTA, AB1, or both.
4. If both FASTA and AB1 are supplied for one direction, the FASTA base calls are used for alignment and the AB1 base calls/traces are retained as independent evidence. Differences are flagged in the result warnings.
5. The reverse read is reverse-complemented for alignment. The original AB1 trace remains in instrument orientation and is indexed back to the oriented read.
6. ClustalW performs the primary nucleotide multiple-sequence alignment. The researcher selects reference reading frame 0, 1 or 2 (A1164 uses frame 0).
7. The first configured protein motif, `GDRA[AD]GQPA`, is found in the translated reference CDS. The fifth amino-acid position of each repeat is compared across reference, forward and reverse codons.
8. Candidate issues are displayed for researcher review. Accept/reject/defer decisions are recorded but do not edit the original sequences.

## Quick start: Docker (recommended)

Docker installs ClustalW into the API container, so the host does not need a separate ClustalW installation.

```bash
docker compose up --build
```

Then open:

- Frontend: <http://localhost:5173>
- API health: <http://localhost:8000/api/health>
- API docs: <http://localhost:8000/docs>

The API writes project records and original uploaded files into `./backend/data/` through a mounted volume. Keep this directory backed up and restrict operating-system access when working with private research datasets.

## Quick start: run without Docker

### 1. Install ClustalW

On Debian/Ubuntu, install the packaged executable with `sudo apt install clustalw`. For other systems, install ClustalW 2.1 from the official Clustal download page and ensure `clustalw2` or `clustalw` is on `PATH`. Alternatively, set `CLUSTALW_BIN` to its executable path. The application intentionally does not silently substitute a different aligner.

### 2. Start the API

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'

# Optional: point to an explicit executable
export CLUSTALW_BIN=clustalw
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Start the UI in another terminal

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>.

## Run the tests

```bash
cd backend
pip install -e '.[dev]'
pytest -q
```

The tests cover parsing, reverse-complement handling, the first target motif, and the supplied A1164 input files. The initial automated tests do not prove biological correctness of variant classification.

## Test the supplied A1164 files

In the UI, select:

- Reference: `examples/A1164/cds_PVX_119355.1.txt`
- Forward FASTA: `examples/A1164/Raw_A1164_CSNF_10031-155_P1065_G03_2026-09-14.txt`
- Forward AB1: `examples/A1164/A1164_CSNF_10031-155_P1065_G03_2026-09-14.ab1`
- Reverse FASTA: `examples/A1164/Raw_A1164_CSNR_10104-155_P1067_D11_2026-09-15.txt`
- Reverse AB1: `examples/A1164/A1164_CSNR_10104-155_P1067_D11_2026-09-15.ab1`

The supplied files were inspected during starter creation. Both AB1 base-call strings match their corresponding supplied FASTA sequence strings. The reference is a 1,134 bp sequence that is divisible by three and is translated in frame 0 by the starter. The exact reference contains 18 matches to `GDRA[AD]GQPA` (protein starts 96, 105, ..., 249). This is a fixture-specific observation, not a general assumption for all projects.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API and ClustalW availability |
| POST | `/api/analyze` | Run one reference + forward + reverse analysis |
| GET | `/api/projects` | List locally saved analyses |
| GET | `/api/projects/{id}` | Retrieve one result |
| GET | `/api/projects/{id}/traces/{direction}` | Retrieve downsampled AB1 trace |
| POST | `/api/projects/{id}/reviews` | Save a researcher decision |
| GET | `/api/projects/{id}/exports/alignment` | Export aligned FASTA |
| GET | `/api/projects/{id}/exports/repeats` | Export repeat CSV |
| GET | `/api/projects/{id}/exports/issues` | Export issue CSV |
| GET | `/api/projects/{id}/exports/json` | Export complete result JSON |

## Current limitations to address before laboratory use

1. The second repeat motif has not yet been supplied. It is intentionally disabled in `backend/app/services/motifs.py`.
2. ClustalW's multiple alignment over repetitive regions must be visually reviewed; alternative gap placement can affect repeat coordinate mapping.
3. The current peak-overlap threshold, low-quality threshold and peak-width heuristic are provisional. They must be calibrated on representative chromatograms with expert-reviewed labels.
4. A sequence alignment mismatch is not, by itself, proof of a polymorphism or a sequencing error.
5. Mixed-template and contamination findings are deliberately described as possible signal patterns, not diagnoses.
6. The UI currently shows downsampled traces, not a production-grade chromatogram editor with synchronized zoom, base editing and peak-level navigation.
7. Final consensus generation and publication-ready MEGA export require a later validated milestone. This starter exports the alignment and review data.
8. The reference reading frame is selected per analysis (0, 1 or 2); the A1164 fixture uses frame 0. CDS feature validation is still required before generalising to arbitrary references.

## Data handling and privacy

The app is designed to run locally. No external inference or hosted analysis service is used. The frontend uses system font stacks and does not require hosted font services. Do not commit real patient, clinical, confidential or otherwise restricted sample data to a public repository. The supplied A1164 fixture is included because it was explicitly provided for this project; remove `examples/A1164/` before publishing the repository if redistribution is not authorised.

## Repository layout

```text
dna-sequence-workbench/
├── prompt.md
├── README.md
├── docker-compose.yml
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models.py
│   │   └── services/
│   ├── tests/
│   └── Dockerfile
├── frontend/
│   └── src/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── SCIENTIFIC_METHODS.md
│   ├── DESIGN_PRINCIPLES.md
│   ├── VALIDATION_PLAN.md
│   └── ROADMAP.md
├── examples/A1164/
└── scripts/
```

## Versioning

Starter version: `0.1.0` — initial architecture and review-first analysis prototype.
