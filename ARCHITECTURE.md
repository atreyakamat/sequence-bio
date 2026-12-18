# System Architecture

## 1. Architectural goals

1. Keep the science separate from UI code.
2. Keep original data immutable.
3. Make every coordinate transform explicit.
4. Use ClustalW as the configured primary alignment engine.
5. Make heuristics inspectable and configurable.
6. Keep all processing local.
7. Preserve enough provenance to reproduce each analysis.

## 2. Logical components

```mermaid
flowchart TD
    U[Researcher] --> UI[React UI]
    UI --> API[FastAPI local API]
    API --> ING[File ingestion and validation]
    ING --> ABI[AB1 parser / Biopython]
    ING --> FAS[FASTA parser]
    ABI --> NORM[Sequence orientation and coordinate maps]
    FAS --> NORM
    NORM --> CW[ClustalW adapter]
    CW --> ALN[Alignment model]
    ALN --> REP[Repeat and codon analysis]
    ALN --> VAR[Variant and indel candidates]
    ABI --> CHR[Chromatogram signal metrics]
    CHR --> QC[Evidence aggregation]
    REP --> QC
    VAR --> QC
    QC --> REVIEW[Researcher review service]
    REVIEW --> DB[(SQLite project metadata and reviews)]
    API --> STORE[Immutable raw project files]
    REVIEW --> OUT[Exports and audit data]
```

## 3. Deployment topology

### Local development

- React + Vite: `localhost:5173`
- FastAPI + Uvicorn: `localhost:8000`
- ClustalW 2.x executable: installed on host and exposed through `PATH` or `CLUSTALW_BIN`
- SQLite + raw project directory: local disk

### Docker development

- `api` container installs ClustalW and Python dependencies.
- `web` container runs Vite dev server.
- API project storage is mounted at `backend/data/` on the host.
- No remote inference, hosted database or third-party sequence upload is used.

## 4. Backend package boundaries

| Package | Responsibility | Must not do |
|---|---|---|
| `sequence_io.py` | Parse FASTA and AB1; extract calls, qualities and traces | Decide if a variant is real |
| `clustalw.py` | Execute ClustalW and build coordinate maps | Modify source reads |
| `chromatogram.py` | Compute trace metrics and trace payloads | Label contamination or prove polymorphism |
| `motifs.py` | Translate CDS and scan configured protein motifs | Infer the second motif |
| `analysis.py` | Combine alignment, codon and trace evidence into review flags | Silently correct bases |
| `storage.py` | Store projects, immutable files and review records | Overwrite originals |
| `main.py` | HTTP API, validation and error responses | Contain scientific algorithms |

## 5. Data flow

### 5.1 Ingestion

The API receives:

- reference FASTA-like text;
- forward FASTA and/or AB1;
- reverse FASTA and/or AB1.

AB1 parsing extracts:

- base calls (`PBAS2` where available);
- base quality (`PCON2` / Biopython `phred_quality`);
- peak sample positions (`PLOC2`);
- dye channel order (`FWO_1`);
- signal arrays (`DATA9`–`DATA12`).

If both FASTA and AB1 exist for a read, FASTA is the alignment sequence in v0.1 and AB1 is retained as independent signal evidence. A base-call mismatch is recorded as a warning. A future UI should let a researcher choose which base-call source is primary per project.

### 5.2 Orientation

Forward input is retained in the supplied orientation. Reverse input is transformed into the reference orientation using reverse complement. Reverse quality scores are reversed with the bases. The AB1 trace remains in original instrument orientation. A raw-index ↔ oriented-index mapping is applied whenever the analysis links an aligned base to a chromatogram peak.

### 5.3 Alignment

`clustalw.py` writes three named sequences to a temporary FASTA and calls ClustalW 2.x in DNA mode. The output is parsed into:

- aligned strings;
- reference-position → alignment-column mapping;
- per-alignment-column → source-sequence index mappings;
- first/last aligned read coverage columns.

The first/last coverage spans are essential: a leading or trailing alignment gap is not interpreted as a deletion when the read simply does not cover that part of the reference.

### 5.4 Repeat analysis

1. Translate the reference CDS using the project-selected frame (0, 1 or 2; A1164 uses frame 0).
2. Scan enabled protein regex motifs.
3. Number occurrences in ascending reference protein coordinate order.
4. For `GDRA[AD]GQPA`, select the fifth residue (offset 4).
5. Convert that focal amino-acid coordinate to three reference nucleotide coordinates.
6. Map those three positions into alignment columns.
7. Extract forward and reverse codons and translate complete, unambiguous codons.
8. Classify the relationship as no difference, concordant difference candidate, strand disagreement, single-strand evidence or insufficient coverage.

The coordinate mapping is alignment based. Do not assume that a read-local codon coordinate can be derived from its amino-acid number using `3n` when leading bases, partial CDS coverage or gaps exist.

### 5.5 QC and evidence

For each reference-aligned column, v0.1 may create review flags from:

- mismatch and strand agreement/disagreement;
- internal alignment gaps;
- IUPAC ambiguity;
- Phred quality threshold;
- ratio of strongest secondary channel to called-base channel at the called peak;
- peak width relative to nearby local median width.

The initial signal rules are heuristics. Their outputs must include the observed metric and threshold, and should be calibrated against expert-labeled reads before production use.

### 5.6 Review and persistence

Analysis outputs are stored as JSON beside immutable raw input files. SQLite indexes project ID, sample ID, creation time and status. Researcher decisions are appended to `reviews.json` and reflected on the relevant row. Decisions do not alter FASTA, AB1 or alignment strings.

## 6. Data model

### Project

- `project_id`: UUID
- `sample_id`: researcher-defined identifier
- `created_at`: ISO-8601 timestamp
- `input_files`: original filenames and canonical stored paths
- `tool_versions`: future requirement: Python, Biopython, ClustalW, app version
- `analysis_parameters`: reading frame, motif config, quality thresholds, alignment parameters

### Read

- `direction`: `forward` or `reverse`
- `source_used`: FASTA or AB1 base calls
- `raw_sequence`: original input orientation
- `oriented_sequence`: reference orientation
- `qualities_raw` / `qualities_oriented`
- `trace`: raw channel arrays, peak positions, dye order
- `raw_to_oriented_index_map`

### Alignment

- `engine`: ClustalW
- `parameters`: complete command line and binary version
- `sequences`: aligned reference, forward and reverse
- `reference_position_to_column`
- `sequence_position_by_column`
- `coverage_spans`

### Repeat observation

- `repeat_id`, `repeat_number`, `motif_id`
- `reference_protein_start`, `protein_motif`
- `focal_residue_position`, `focal_residue_offset`
- `reference_codon`, `reference_amino_acid`, `reference_codon_start`
- `forward_codon`, `forward_amino_acid`, `forward_sequence_positions`
- `reverse_codon`, `reverse_amino_acid`, `reverse_sequence_positions`
- `status`, `researcher_decision`, `review_note`

### Issue

- `issue_id`, `category[]`, `severity`
- `reference_position`, `alignment_column`
- `forward_base`, `reverse_base`
- `forward_quality`, `reverse_quality`
- chromatogram evidence metrics and trace raw positions
- `decision`, `reviewer`, `reviewed_at`, `note`

## 7. Coordinate system rules

Every exported position must label its coordinate system. Minimum coordinate types:

- reference nucleotide coordinate (1-based);
- reference protein coordinate (1-based);
- forward read nucleotide coordinate (1-based, raw supplied sequence orientation);
- reverse read nucleotide coordinate (1-based, raw supplied sequence orientation);
- reverse-complemented read coordinate (1-based, analysis orientation);
- alignment column (1-based);
- AB1 trace sample index (0-based instrument sample index);
- AB1 base-call index (1-based).

A future schema should store both zero-based internal indices and explicit one-based display coordinates to avoid off-by-one mistakes.

## 8. API contracts

See README for routes. API payloads are JSON except multipart input and downloadable exports. Review endpoint decisions are append-only audit events. Do not add any endpoint that edits a source file in place.

## 9. Security and privacy

- Bind development services to localhost unless network access is explicitly required.
- Keep uploaded files in a controlled local data directory.
- Validate upload size and parse format; never trust filename paths.
- Restrict project ID inputs to UUIDs before joining filesystem paths.
- Avoid sending sample identifiers or sequence content to logs.
- Provide a clear project purge/export mechanism before production release.
- Do not commit user datasets to public Git.
- Use offline frontend assets if network-isolated environments are required.

## 10. Scaling path

The current synchronous API is sufficient for a single-user local prototype. If long analyses or batch projects are introduced, add a local job queue and job status polling. Do not introduce cloud infrastructure by default. Keep the scientific service APIs deterministic so that a future CLI, desktop shell or batch runner can reuse them.
