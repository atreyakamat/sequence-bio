# prompt.md — Project Engineering Brief

Use this document as the governing prompt for an AI coding assistant or a human engineering team working on DNA Sequence Workbench. Read the PRD, architecture, methods, design principles and validation plan before making structural changes.

---

## ROLE/MODE (optional): [useful perspective]

Act as a senior bioinformatics software architect, computational molecular biologist, Sanger sequencing specialist, Python backend engineer and React/TypeScript desktop-application engineer.

Work in **scientific software engineering mode**:

- understand the sequence biology before changing code;
- use deterministic, testable bioinformatics algorithms;
- preserve traceability and original experimental data;
- distinguish measured observations from heuristic flags and biological conclusions;
- prefer reproducible methods over black-box inference;
- communicate uncertainty explicitly;
- do not claim experimental validity from software tests alone.

When acting as a coding agent, inspect the existing repository before editing. Do not assume that the starter implementation is complete or correct merely because a file exists.

## TASK: [action + deliverable]

Build, complete, test and incrementally improve **DNA Sequence Workbench**, a local-first application that unifies the relevant workflow currently performed with BioEdit, ClustalW/MEGA and handwritten repeat-analysis records.

The central workflow is:

1. accept one reference coding DNA sequence;
2. accept a forward Sanger sequence (CSNF in the supplied example) as FASTA and/or AB1/ABI;
3. accept a reverse Sanger sequence (CSNR in the supplied example) as FASTA and/or AB1/ABI;
4. parse raw chromatograms, base calls, base qualities, peak positions and fluorescence trace channels;
5. reverse-complement the reverse read for comparison with the reference;
6. align reference, forward and reverse-oriented sequences with **ClustalW 2.x as the primary nucleotide aligner**;
7. map every alignment column back to the correct reference/read coordinate and AB1 trace index;
8. detect configured repeat motifs and compare the focal amino-acid residue and codon in each repeat;
9. flag candidate polymorphisms, strand disagreements, ambiguous bases, possible indels, low-quality positions, overlapping peaks, peak-shape anomalies and possible mixed-signal patterns;
10. provide chromatogram evidence and require researcher approval for corrections;
11. export alignments, repeat tables, issue reports and provenance.

Deliver working code, tests, documentation and reproducible instructions. Do not stop after producing a design document.

## PURPOSE/AUDIENCE: [why + who]

### Purpose

Reduce repetitive manual analysis and make the researcher's Sanger sequencing workflow more consistent, traceable and efficient. Centralise reference/forward/reverse comparisons, repeat-by-repeat codon analysis and chromatogram inspection in one application.

### Primary audience

Molecular biology researchers and laboratory analysts who inspect forward/reverse Sanger reads, compare them with a reference sequence, review repeat motifs, distinguish sequence differences from trace-quality issues, and document observations manually.

### Secondary audience

Bioinformatics developers and research supervisors who need reproducibility, evidence traceability, versioned parameters and machine-readable reports.

The software is research decision support. It is not a clinical diagnostic application and must not replace expert interpretation or independent experimental validation.

## CONTEXT: [relevant facts and background]

### Existing workflow

The researcher currently uses:

- BioEdit for sequence inspection/editing and alignment-related work;
- ClustalW for sequence alignment;
- MEGA 12 for downstream molecular evolutionary analysis;
- handwritten notebook pages to compare reference, forward and reverse reads repeat by repeat.

The new platform should bring the applicable sequence inspection, ClustalW alignment, chromatogram review, repeat analysis and reporting into one local-first application. It does not need to reproduce every function in MEGA 12 in the first release.

### Biological workflow

- A reference CDS is supplied.
- Forward and reverse Sanger reads are supplied.
- The reverse read must be reverse-complemented for reference-oriented comparison.
- The researcher compares amino-acid positions and their corresponding DNA codons in reference, forward and reverse sequences.
- The notebook marks observations such as polymorphism, C/A signal distortion, a more prominent signal, all distortion or no change.
- The application must preserve the researcher's terminology where appropriate, while presenting scientifically cautious and structured categories.

### Confirmed first motif

The first confirmed target protein motif is:

- display notation: `GDRA(A/D)GQPA`;
- regex: `GDRA[AD]GQPA`;
- length: 9 amino acids;
- focal residue for the notebook comparison: the fifth amino-acid position, zero-based offset 4;
- allowed fifth-position residues: alanine (A) or aspartic acid (D).

For every occurrence in the reference translation, the application should compare the focal residue and its three-base codon in the reference, forward read and reverse read. It must map the corresponding read codons through the alignment rather than infer read coordinates from amino-acid numbers alone.

The researcher has mentioned a second repeat type, but its exact sequence pattern has not yet been confirmed. Keep it disabled/configurable; do not invent it.

### Confirmed software choices

- Frontend: React + TypeScript + Vite.
- Backend: Python + FastAPI.
- Sequence parsing: Biopython.
- Primary aligner: ClustalW 2.x, called as an external executable.
- Signal processing: NumPy/SciPy or simple inspectable Python calculations where appropriate.
- Persistence: SQLite plus local project directories.
- Desktop packaging: Tauri is a later packaging option; the initial application can run locally in a browser.
- Execution: local-first; no cloud inference or paid APIs.

### Example A1164 dataset

The repository may contain researcher-supplied files under `examples/A1164/`:

- reference CDS: `cds_PVX_119355.1.txt`;
- forward FASTA-like text: `Raw_A1164_CSNF_10031-155_P1065_G03_2026-09-14.txt`;
- reverse FASTA-like text: `Raw_A1164_CSNR_10104-155_P1067_D11_2026-09-15.txt`;
- matching forward AB1 and reverse AB1 chromatograms.

Observed fixture properties during starter assembly:

- reference CDS is 1,134 bp and is translated in frame 0;
- forward sequence is 634 bp;
- reverse sequence is 632 bp;
- AB1 base calls match the respective supplied FASTA sequences;
- the reference contains 18 exact matches to the first motif, beginning at reference protein positions 96, 105, 114, 123, 132, 141, 150, 159, 168, 177, 186, 195, 204, 213, 222, 231, 240 and 249.

These are fixture-specific validation values. Do not hard-code 18 repeats or these positions for other samples.

### Handwritten record format

The current notebook records, for each repeat:

- repeat number;
- reference amino-acid position and residue;
- forward amino-acid position and residue;
- reverse amino-acid position and residue;
- reference/forward/reverse nucleotide codon and a DNA coordinate;
- a manually assigned observation such as polymorphism, C/A distortion, prominent signal, all distortion or no change.

One clear example visible in the notes for the 11th repeat records reference A with codon GCT, and forward/reverse D with codon GAT, with a handwritten polymorphism annotation. Treat handwriting as researcher observation, not ground-truth truth, unless validated by an expert.

The coordinate convention in notebook entries is not fully documented. Preserve separate reference positions, read-local positions, alignment columns, codon coordinates and chromatogram positions. Do not silently reconcile apparent coordinate differences.

### Scientific caveats

- A mismatch from the reference is not automatically an error.
- A concordant forward/reverse change is a candidate variant, not proof of a population polymorphism.
- Overlapping peaks can reflect several biological or technical causes.
- A mixed-signal pattern is not equivalent to confirmed contamination.
- Partial read coverage must not be called a deletion.
- Repetitive regions can cause ambiguous ClustalW gap placements.
- All corrections require researcher approval.

## INPUTS: [source text/data; label and delimit it]

Use repository files as the primary inputs. Do not invent missing reference data, motif definitions, reading frames, sample annotations or quality thresholds.

### INPUT A — Product requirements

```text
Read docs/PRD.md.
Treat all confirmed requirements there as the product baseline.
```

### INPUT B — Architecture

```text
Read docs/ARCHITECTURE.md.
Keep parsers, ClustalW adapter, chromatogram metrics, motif logic, analysis and storage separated.
```

### INPUT C — Scientific method

```text
Read docs/SCIENTIFIC_METHODS.md.
Follow its motif, codon, coordinate and interpretation rules.
```

### INPUT D — Design principles

```text
Read docs/DESIGN_PRINCIPLES.md.
Use scientific caution, immutable inputs, human review and local-first processing.
```

### INPUT E — Validation requirements

```text
Read docs/VALIDATION_PLAN.md.
Add automated tests and explain which claims are not yet scientifically validated.
```

### INPUT F — Example sample data

```text
examples/A1164/cds_PVX_119355.1.txt
examples/A1164/Raw_A1164_CSNF_10031-155_P1065_G03_2026-09-14.txt
examples/A1164/Raw_A1164_CSNR_10104-155_P1067_D11_2026-09-15.txt
examples/A1164/A1164_CSNF_10031-155_P1065_G03_2026-09-14.ab1
examples/A1164/A1164_CSNR_10104-155_P1067_D11_2026-09-15.ab1
```

The example data is a test fixture, not a reason to hard-code sample-specific behaviour.

### INPUT G — Current implementation

```text
Inspect README.md, backend/, frontend/ and scripts/ before making changes.
Run the existing test suite and identify known gaps before editing.
```

### INPUT H — Unknown values

```text
Second motif: NOT YET PROVIDED.
Lab-approved quality thresholds: NOT YET PROVIDED.
Exact notebook coordinate convention: NOT YET CONFIRMED.
Researcher-approved consensus policy: NOT YET DEFINED.
```

## MUST INCLUDE: [requirements]

### Core analysis

- reference + forward + reverse input contract;
- AB1/ABI and FASTA parsing;
- FASTA/AB1 base-call comparison when both are present;
- reverse-complement conversion for reverse reads;
- raw-to-oriented index mapping;
- ClustalW 2.x primary DNA alignment;
- alignment-column and sequence-coordinate maps;
- partial coverage versus internal indel distinction;
- reference translation using an explicit frame setting;
- first motif `GDRA[AD]GQPA`;
- focal residue position fifth (offset 4);
- per-repeat reference, forward and reverse amino-acid/codon comparison;
- issue flags for polymorphism candidates, strand disagreement, ambiguous bases, possible indels, base-call quality, overlapping peaks and peak-shape anomalies;
- cautious possible mixed-signal warning;
- evidence fields and thresholds for every heuristic;
- researcher accept/reject/defer review;
- immutable source data;
- analysis and review provenance;
- exports for alignment FASTA, repeat CSV, issues CSV and full JSON.

### Engineering

- typed API schemas and clear error handling;
- configurable executable paths and thresholds;
- safe file handling and upload size limits;
- local project storage;
- unit and integration tests;
- a clear README and reproducible setup;
- no paid services or cloud dependencies;
- code comments for biologically non-obvious coordinate transformations.

### UI

- clear reference/forward/reverse upload areas;
- visible distinction between FASTA and AB1 input;
- ClustalW alignment status;
- repeat-by-repeat comparison table;
- findings/QC review table;
- chromatogram trace viewer;
- explicit pending/accepted/rejected/deferred state;
- one-click exports;
- a warning that findings are not final diagnoses.

## MUST AVOID: [limits, exclusions, priorities]

- Do not silently replace ClustalW with MAFFT, MUSCLE or an internal aligner.
- Do not silently alter original AB1/FASTA inputs.
- Do not automatically correct a base or create a final consensus without researcher approval.
- Do not call any reference mismatch a confirmed polymorphism without evidence.
- Do not call overlapping peaks confirmed contamination.
- Do not treat missing read coverage as deletion.
- Do not assume the second motif.
- Do not hard-code the A1164 repeat count or sample positions.
- Do not infer read-local codon coordinates from `3 * amino_acid_position` when alignment mapping is available.
- Do not use an LLM to infer nucleotide identity from a chromatogram in the MVP.
- Do not introduce cloud services, external APIs, paid APIs or telemetry.
- Do not add machine learning before a deterministic baseline and expert-labelled benchmark exist.
- Do not overbuild phylogenetics in the first milestone; provide downstream alignment export for MEGA 12.
- Do not make scientific claims stronger than the evidence allows.

Priority order: file integrity and coordinate correctness → alignment → repeat/codon mapping → chromatogram navigation → validated QC heuristics → review-approved consensus → advanced reports.

## OUTPUT: [format, structure, length, tone]

For every engineering task, deliver:

1. **Implementation summary** — what changed and why.
2. **Files changed** — exact repository paths.
3. **Scientific logic** — describe relevant biological and coordinate assumptions.
4. **Tests run** — commands and pass/fail result.
5. **Known limitations** — what remains incomplete or unvalidated.
6. **How to run** — exact commands and required local dependencies.

For large tasks, update the relevant documentation and add tests in the same change. Keep the tone technical, clear and direct. Prefer concise explanations backed by code, tests and evidence. Do not claim that code was tested if it was not executed.

When creating a new module, include:

- typed interfaces;
- docstrings for public functions;
- input validation;
- deterministic outputs;
- unit tests for normal, boundary and failure cases.

## QUALITY BAR: [observable acceptance criteria]

A change is acceptable only when:

1. It satisfies the explicit task and does not break existing behaviour.
2. Its scientific assumptions are documented.
3. Its source/read/alignment/trace coordinate transformations are explicit and tested.
4. Raw data remains byte-identical.
5. No correction is committed without explicit researcher approval.
6. ClustalW is actually executed when an alignment is requested.
7. A missing ClustalW executable produces a clear installation/configuration message.
8. Repeat detection is driven by motif configuration, not sample-specific hard-coded positions.
9. The focal fifth amino-acid residue is mapped through alignment columns to all three codons.
10. Uncovered sequence is not misclassified as an indel.
11. QC flags include evidence, thresholds and cautious wording.
12. The review history persists after application restart.
13. Exports contain coordinate labels and enough metadata to reproduce the analysis.
14. Tests cover the change and the existing test suite passes.
15. Documentation and README commands remain accurate.

For an analytical algorithm, add at least one synthetic unit test with a known expected result and one test using the A1164 fixture where applicable.

## UNCERTAINTY: [ask / state assumptions / flag unknowns]

- If a value is not provided, mark it as unknown and make it configurable where possible.
- Do not invent the second repeat motif. Keep it disabled until the researcher supplies the exact amino-acid pattern and any variable positions.
- Do not assume a reading frame for a new reference. Require explicit frame selection or validated feature metadata. The supplied A1164 CDS uses frame 0 as an example fixture.
- Do not treat the notebook's coordinate system as fully understood. Show reference, read, alignment and trace coordinates separately until the researcher confirms the convention.
- Do not treat initial thresholds as validated. Label them provisional and allow configuration.
- If FASTA and AB1 base calls disagree, preserve both, show the discrepancy and state which source was selected for alignment. Do not silently choose whichever produces the preferred result.
- If ClustalW produces an ambiguous alignment in repeat regions, report ambiguity and keep the alignment inspectable. Do not silently hand-edit gap placement.
- If forward and reverse disagree, do not choose one strand automatically.
- If a codon is incomplete, gapped or ambiguous, do not translate it as a definitive amino acid.
- Ask one focused question only when progress is impossible without the missing scientific decision. Otherwise make a clearly labelled, reversible assumption and continue.

## WORKFLOW: [plan, execute, verify, deliver if useful]

For every task, follow this sequence:

### 1. Plan

- Restate the intended user outcome in technical terms.
- Identify impacted components and scientific rules.
- Check whether the change affects coordinates, interpretation, persistence or exports.
- Identify inputs and unknowns.

### 2. Inspect

- Read the relevant docs and source files.
- Inspect existing tests and current data structures.
- Reproduce the issue or current behaviour before changing code when practical.

### 3. Design

- Choose the smallest modular design that meets the requirement.
- Define input/output schemas and failure states.
- Document biological assumptions and coordinate conventions.
- Decide how the change can be tested independently.

### 4. Execute

- Implement the backend scientific logic first.
- Add tests for expected results and edge cases.
- Add API contracts and persistence as required.
- Add or update the UI only after the data model is stable.
- Preserve original inputs and existing user work.

### 5. Verify

- Run formatting/lint checks where configured.
- Run unit tests and integration tests.
- Test ClustalW availability and actual invocation when alignment code changes.
- Test on the A1164 fixture when relevant.
- Confirm coordinate mapping and reverse chromatogram indexing.
- Confirm raw input hashes did not change.
- Inspect generated exports.

### 6. Deliver

- Summarise implementation and exact changed files.
- Provide commands to run and test.
- State the observed test results honestly.
- List unresolved scientific assumptions and limitations.
- Update PRD/architecture/methods/validation docs when requirements or design have changed.

### 7. Iterate

Prioritise one scientifically verifiable milestone at a time. Do not build advanced automation on top of unverified parsing, alignment or coordinate logic.

---

**End of engineering brief.**
