# Validation and Verification Plan

## 1. Validation philosophy

The application must be validated at three levels:

1. **Software correctness:** parsing, transforms, coordinate maps, API contracts and persistence behave as specified.
2. **Analytical correctness:** alignments, motif coordinates, codons and chromatogram metrics match independently reviewed results.
3. **Scientific usefulness:** flags help the researcher identify relevant issues without creating unacceptable false positives or false negatives.

Passing unit tests is not proof that the biological interpretation is correct.

## 2. Supplied A1164 fixture checks

The starter includes the researcher-provided A1164 files. Current static checks during project assembly established:

- forward FASTA-like sequence length: 634 bp;
- reverse FASTA-like sequence length: 632 bp;
- reference CDS length: 1,134 bp;
- reference length is divisible by three;
- first motif pattern `GDRA[AD]GQPA` matches 18 times in reference frame 0;
- reference motif start protein positions: 96, 105, 114, 123, 132, 141, 150, 159, 168, 177, 186, 195, 204, 213, 222, 231, 240, 249;
- forward AB1 base calls match the supplied forward FASTA sequence;
- reverse AB1 base calls match the supplied reverse FASTA sequence.

These fixture checks should be rerun in CI from the checked-in example files. If the fixture is removed, tests may be configured to skip sample-specific checks.

## 3. Unit tests

### Parsing

- parse FASTA with a header;
- parse sequence-only text;
- reject multiple records until multi-record mode is explicitly supported;
- reject invalid characters;
- normalise U to T with a warning;
- parse AB1 base calls, quality values, PLOC2 and four channels;
- handle missing trace tags safely.

### Orientation and coordinate maps

- reverse-complement a known test sequence;
- reverse quality scores in matching order;
- map oriented reverse indexes to raw AB1 indexes;
- confirm AB1 trace remains in raw orientation;
- map alignment columns to source indexes;
- distinguish partial read coverage from an internal gap.

### Alignment

- verify ClustalW is used when available;
- fail with an actionable error when absent;
- handle non-zero exit and timeout;
- confirm input identifiers and alignment lengths;
- retain alignment provenance.

### Motifs and codons

- test `GDRAAGQPA` and `GDRADGQPA` matches;
- reject near-matches;
- test overlapping motif scanning;
- test focal offset 4;
- map reference codon bases through alignment columns;
- ensure incomplete/gapped codons are not translated;
- confirm a synonymous codon difference is not reported as an amino-acid change.

### QC and review

- detect a known low-Q base;
- flag a synthetic secondary peak ratio above threshold;
- flag synthetic width outliers;
- keep threshold boundaries configurable;
- store accept/reject/defer decision;
- prove that reviews do not modify raw files or alignments.

## 4. Integration testing

- run API with a test ClustalW executable or a controlled alignment fixture;
- upload reference + forward + reverse FASTA;
- upload reference + forward/reverse AB1;
- upload both formats for each read;
- intentionally mismatch FASTA and AB1 and confirm warning;
- retrieve trace endpoints;
- save and retrieve researcher review;
- download alignment, repeat CSV, issue CSV and JSON;
- restart API and verify project persistence.

## 5. Expert-reviewed benchmark dataset

Build a benchmark set containing multiple sequencing runs, not only A1164. For each read pair, have an expert label:

- high-confidence correct base;
- low-quality base;
- ambiguous base;
- overlapping peak;
- peak shape anomaly;
- candidate SNP/polymorphism;
- insertion/deletion;
- mixed-template pattern;
- contamination confirmed by independent evidence (if available);
- unresolved/uncertain.

Include clean negative examples and representative difficult regions, especially tandem repeats, homopolymers and sequence ends.

## 6. Metrics

Measure by issue type:

- sensitivity / recall;
- specificity;
- precision / positive predictive value;
- false-positive flags per 100 bases;
- false-negative rate;
- agreement with expert reviewers;
- coordinate-mapping accuracy;
- chromatogram-to-alignment navigation accuracy;
- time to complete the manual review.

Thresholds must be chosen using a development set and confirmed on a separate holdout set. Do not tune and report performance on the same samples.

## 7. Release gates

### Gate A: engineering prototype

- test suite passes;
- A1164 files load;
- ClustalW alignment executes;
- coordinates and motif list are inspectable;
- no raw data is modified.

### Gate B: laboratory evaluation

- multiple independent sample pairs reviewed;
- expert-reviewed benchmark exists;
- thresholds calibrated;
- repeat coordinate mapping confirmed;
- false-positive behaviour documented.

### Gate C: controlled research use

- reproducible tool versions and parameters;
- complete project audit trail;
- documented SOP for researcher review;
- validated exports;
- backup and data retention process;
- appropriate local institutional approvals for the dataset.
