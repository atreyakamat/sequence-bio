# Product Requirements Document (PRD)

**Product:** DNA Sequence Workbench  
**Document version:** 1.0  
**Starter version:** 0.1.0  
**Status:** Initial requirements baseline; scientific parameters require laboratory validation.

## 1. Product summary

DNA Sequence Workbench is a local-first desktop-oriented application for Sanger DNA sequence review. It brings together functions commonly split between BioEdit, ClustalW/MEGA, and manual laboratory records:

- import a reference coding sequence, forward read and reverse read;
- read Sanger AB1/ABI chromatograms and FASTA sequences;
- reverse-complement the reverse read before comparison;
- align the three nucleotide sequences with ClustalW;
- map sequence and codon coordinates across the alignment;
- inspect chromatogram quality at suspicious positions;
- detect and report candidate sequence differences, indels, ambiguous calls and signal anomalies;
- identify configured protein repeat motifs and compare a selected residue/codon within each repeat;
- record researcher decisions without silently changing the original data;
- export alignments, repeat tables, issues and analysis provenance.

The product is decision support for a trained researcher. It is not an automated diagnostic system and must not label an observation as a confirmed biological polymorphism or contamination without appropriate evidence and human interpretation.

## 2. Users and audience

### Primary user

A molecular biology researcher or laboratory analyst who currently:

1. receives forward and reverse Sanger reads;
2. inspects chromatograms and sequence alignments manually;
3. compares reads with a reference sequence;
4. inspects a series of repeated protein motifs;
5. records amino-acid positions, codons, polymorphisms and chromatogram observations in a notebook;
6. uses BioEdit, ClustalW and/or MEGA as separate tools.

### Secondary user

A bioinformatics developer or research supervisor who needs a reproducible workflow, traceable review decisions and machine-readable exports.

## 3. Problem statement

The current process is fragmented. Sequence files, chromatograms, alignment outputs and manual repeat notes are handled in different places. This makes it harder to:

- map a suspicious nucleotide back to the original chromatogram;
- distinguish a genuine sequence difference from a base-calling or signal issue;
- keep forward and reverse evidence synchronised;
- compare the same residue in every repeat copy;
- record why a correction was suggested and who approved it;
- reproduce a previous analysis.

The platform should centralise this workflow and make every reported observation traceable to source evidence.

## 4. Confirmed input requirements

| Input | Required? | Formats | Notes |
|---|---|---|---|
| Reference sequence | Yes | FASTA-like text; GenBank is future scope | Reference coding sequence for the current workflow |
| Forward read | Yes, one source | FASTA and/or AB1/ABI | Identified as CSNF in the supplied A1164 example |
| Reverse read | Yes, one source | FASTA and/or AB1/ABI | Identified as CSNR in the supplied A1164 example |
| Forward AB1 | Optional if forward FASTA exists | AB1/ABI | Raw trace and quality evidence |
| Reverse AB1 | Optional if reverse FASTA exists | AB1/ABI | Raw trace and quality evidence |
| Handwritten notes | Optional | Images / structured transcription | Used as review/reference material, not as sequence truth |

When FASTA and AB1 are both supplied for one direction, the starter uses the supplied FASTA base calls for alignment and retains AB1 base calls and signal traces as independent evidence. Any disagreement must be reported. This selection rule must remain visible and configurable in future versions.

## 5. Main user workflow

1. Create or open a sample project.
2. Upload the reference CDS.
3. Upload forward FASTA and/or AB1.
4. Upload reverse FASTA and/or AB1.
5. Confirm sample identifier and input-source selection.
6. Validate sequence characters, lengths, AB1 parsing and FASTA/AB1 agreement.
7. Reverse-complement the reverse read for reference-oriented alignment.
8. Run ClustalW nucleotide alignment.
9. inspect alignment columns while retaining source sequence coordinates.
10. Translate the reference in the project-selected reading frame.
11. Find configured repeat motifs.
12. Compare the focal residue and its codon in reference, forward and reverse reads.
13. Run QC heuristics and inspect chromatogram evidence at flagged positions.
14. Accept, reject or defer each finding.
15. Export aligned FASTA, repeat analysis CSV, issue report CSV and JSON provenance.

## 6. Functional requirements

### FR-01: Project and sample management

- Each analysis has a sample identifier and unique project ID.
- Original files are stored unchanged in a project-specific directory.
- Project metadata includes creation time, input names and analysis version.
- A project can be reopened from local storage.

### FR-02: File parsing

- Parse one-record FASTA files and plain nucleotide text with or without a FASTA header.
- Parse AB1/ABI with Biopython.
- Extract base calls, quality values, peak locations and four fluorescence trace channels when present.
- Validate DNA IUPAC characters and report malformed data.
- Preserve original raw reads and instrument orientation.

### FR-03: Forward/reverse orientation

- Treat the forward read as supplied in reference orientation unless the user explicitly configures otherwise.
- Reverse-complement the reverse sequence before alignment.
- Reverse the reverse-read quality array to remain aligned with the oriented read.
- Maintain a mapping from oriented sequence index back to raw AB1 base-call index and trace peak sample.

### FR-04: ClustalW alignment

- Use ClustalW 2.x as the primary alignment engine.
- Align reference, forward and reverse-oriented sequences together.
- Record aligner executable/version and parameters in project provenance in a later hardening iteration.
- If ClustalW is missing, stop with an actionable error; do not silently switch to MAFFT or another tool.
- Preserve aligned columns and source sequence coordinate maps.
- Treat partial read coverage at reference ends as uncovered sequence, not automatically as a deletion.

### FR-05: Repeat motif identification

- The first configured motif is `GDRA[AD]GQPA`, displayed as `GDRA(A/D)GQPA`.
- This is a protein-level motif of nine amino acids.
- The focal residue is the fifth amino-acid position (zero-based offset 4) for this motif, based on the user's notebook comparison pattern.
- For each reference motif occurrence, report reference protein position, reference codon coordinate, reference codon and amino acid.
- Map the corresponding three aligned nucleotide columns into forward and reverse reads and report each read's codon, amino acid and read-coordinate positions where complete.
- Preserve separate reference and read coordinate systems. Never calculate read codon coordinates solely by multiplying an amino-acid index by three if an alignment map is available.
- Keep the second repeat motif disabled until the exact pattern and its variable positions are confirmed by the researcher.

### FR-06: Variant and issue flagging

The platform should flag, where evidence exists:

- reference/read base differences;
- forward/reverse disagreement;
- candidate concordant variants;
- ambiguous IUPAC base calls;
- candidate insertions/deletions;
- low Phred quality;
- possible overlapping peaks;
- possible peak-shape outliers;
- clusters of ambiguous/overlapping calls that could be consistent with mixed-template signal.

A flag is not a final biological classification. In particular, overlapping peaks do not uniquely identify heterozygosity or contamination.

### FR-07: Chromatogram inspection

- Show raw trace channels for A, C, G and T when available.
- Display peak locations, base calls and quality scores.
- Map a finding to the correct read and raw trace coordinate.
- Support synchronized alignment-to-trace selection and zoom/pan in a future release.
- Report the channel-height ratio and peak-shape metrics used by the initial heuristics.

### FR-08: Researcher review

- Each issue and repeat row has a persistent identifier.
- The researcher can accept, reject or defer a finding.
- A review record stores decision, reviewer note, selected value if supplied, timestamp and target identifier.
- The original sequence and trace are immutable.
- Review acceptance does not silently edit the FASTA. Final consensus editing is a separate future workflow.

### FR-09: Exports

Initial starter exports:

- ClustalW aligned FASTA;
- repeat-by-repeat CSV;
- issue CSV;
- complete analysis JSON.

Future exports:

- review-approved consensus FASTA;
- MEGA-compatible `.meg`;
- report PDF;
- GenBank annotation output;
- full audit bundle.

## 7. Non-functional requirements

### NFR-01: Local-first execution

All sequence parsing, alignment and analysis run locally. No cloud inference or external sequence-upload service is required.

### NFR-02: Data integrity

- Original input files are immutable.
- Every analysis is reproducible from saved inputs and parameters.
- Corrections and review decisions are stored as separate records.

### NFR-03: Traceability

Every finding should be traceable to a reference coordinate, read coordinate, alignment column, chromatogram base index and quality evidence where available.

### NFR-04: Performance

The starter should comfortably handle several-kilobase sequences and typical Sanger chromatograms on a modern desktop. Benchmark targets must be defined with representative laboratory datasets before release.

### NFR-05: Usability

A researcher should be able to load one sample and understand which positions need review without needing to interpret raw JSON.

### NFR-06: Robustness

Invalid files, missing aligner, alignment failures, mismatched FASTA/AB1 inputs and incomplete coverage must produce clear, non-destructive errors.

## 8. Scientific safety and interpretation rules

- A reference mismatch is not automatically an error.
- A forward/reverse disagreement is not automatically a mutation.
- A concordant forward/reverse substitution is a candidate variant, not proof of a population polymorphism.
- A secondary peak can have several explanations; report the observed signal ratio and use cautious language.
- Possible mixed-template patterns must not be presented as confirmed contamination.
- Insertions/deletions can affect downstream chromatogram interpretation and reading frame; show the supporting alignment and trace.
- No correction is committed without researcher approval.
- Any proposed consensus must preserve ambiguity where evidence is insufficient.

## 9. Out of scope for the first starter

- automated clinical interpretation;
- automatic contamination diagnosis;
- automatic sequence editing without user approval;
- population-level polymorphism claims from a single isolate;
- primer design or wet-lab recommendations;
- automated variant pathogenicity interpretation;
- unsupported second motif configuration;
- full production chromatogram editor;
- phylogenetic tree construction (can be added after validated sequence curation);
- replacing MEGA 12 for all statistical evolutionary analyses.

## 10. Acceptance criteria for v0.1

1. User can provide one reference, a forward read and a reverse read.
2. FASTA and AB1 files can be supplied independently or together per read.
3. FASTA/AB1 discrepancies are visible.
4. Reverse sequence is reverse-complemented before alignment.
5. ClustalW is called as the primary aligner; missing ClustalW causes a clear error.
6. The alignment retains source index maps for each sequence.
7. The reference is translated in the configured frame and the first motif is found.
8. The fifth residue/codon is compared for each reference motif.
9. QC findings are displayed with evidence fields and cautious labels.
10. Researcher decisions persist after reopening the project.
11. Original uploaded files are still byte-identical after analysis.
12. Alignment FASTA, repeat CSV, issue CSV and JSON can be exported.

## 11. Open decisions

- Exact second repeat motif and whether it has variable positions.
- Whether all samples use the same reference CDS and frame.
- Whether the notebook's read-coordinate convention is raw read index, aligned coordinate, or a lab-specific coordinate scheme. The starter reports raw sequence positions and reference positions separately so this can be reconciled without losing data.
- Whether forward/reverse consensus is generated from all high-quality positions or only after manual review.
- Lab-approved thresholds for Q scores, secondary peak ratios and peak-shape anomalies.
- Whether a repeat polymorphism should be compared only within the reference-defined repeat or also across sample-specific repeat boundaries.
