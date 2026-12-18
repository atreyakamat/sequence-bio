# Design Principles

These principles apply to scientific logic, code, UI and project operations.

## 1. Scientific correctness before automation

- Prefer a clearly labelled unknown to an unsupported conclusion.
- Separate observations, heuristics, interpretations and researcher decisions.
- Show the evidence behind every flag.
- Never describe a candidate variant as a confirmed polymorphism solely because it differs from the reference.
- Never infer contamination solely from overlapping peaks.
- Preserve ambiguity when evidence is insufficient.

## 2. Human-in-the-loop by default

- Software identifies candidates and proposes review actions.
- A researcher approves or rejects findings.
- Review decisions are append-only audit events.
- Do not automatically overwrite raw reads, AB1 calls, alignments or consensus outputs.
- Keep accepted/rejected status visually distinct from scientific certainty.

## 3. Immutability and reproducibility

- Original inputs are immutable.
- Derived sequences are saved separately.
- Record tool versions, aligner parameters, frame, motif configuration and thresholds.
- Analysis should be reproducible from saved files and settings.
- Every export should identify sample, reference and software version.

## 4. Coordinate transparency

- Name each coordinate system explicitly.
- Do not collapse reference positions, read positions, alignment columns, codon positions and AB1 trace sample indexes into one generic `position` field.
- Keep raw reverse orientation and reference-oriented reverse-complement orientation separately.
- Make coordinate transforms unit-testable.
- Display both reference and read-local codon coordinates in repeat reports.

## 5. Evidence before status colour

Every warning must show at least one evidence item, such as:

- called bases in reference, forward and reverse;
- quality scores;
- secondary-channel ratio;
- peak shape metric;
- alignment context;
- coverage state;
- codon and amino-acid comparison.

Use neutral status styling for ordinary observations. Reserve warning colours for actionable review states, not for every difference.

## 6. Modular and testable code

- Keep parsers, aligners, signal calculations, biological interpretation and APIs in separate modules.
- Scientific functions should accept explicit inputs and return structured data.
- Keep external-process execution behind a ClustalW adapter.
- Inject thresholds and tool paths through configuration.
- Add tests for each coordinate transform and each biological rule.

## 7. Conservative defaults

- No automatic base correction.
- No silent aligner fallback.
- No inferred reading frame unless a project setting explicitly says so.
- No default second motif until provided.
- No automatic deletion of low-quality ends.
- No consensus base if the evidence is conflicting; preserve `N` or an ambiguity code in a future consensus workflow.

## 8. Privacy and local ownership

- Run analysis locally by default.
- Do not transmit sequences to third-party services.
- Make data location visible and configurable.
- Provide explicit backup, export and project deletion operations in a later release.
- Keep sample identifiers and sequences out of routine logs.

## 9. UI design principles

- Use a clear workflow: Inputs → Alignment → Repeat analysis → QC → Review → Export.
- Put the reference/forward/reverse comparison in one table.
- Make the focal fifth residue and its codon easy to compare.
- Selecting a finding should eventually synchronise the alignment and both chromatograms.
- Display coverage and missing data distinctly from a deletion.
- Use plain-language explanations alongside technical labels.
- Keep the original raw trace one click away.
- Ensure key tables are exportable and readable at common desktop widths.

## 10. Product design guardrails

- Do not optimise for the fewest clicks at the expense of scientific context.
- Do not use AI language models to decide nucleotide identity in the MVP.
- Do not claim that the application replaces expert review, wet-lab validation or MEGA's full evolutionary analysis suite.
- Do not overfit rules to one sample (A1164).
- Do not hard-code the current 18-repeat count into the general algorithm.
