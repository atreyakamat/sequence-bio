# Scientific Methods and Interpretation Rules

## 1. Input and sequence orientation

The reference is treated as the coordinate baseline. The forward sequence is assumed to be in reference orientation. The reverse sequence is reverse-complemented before alignment.

For a reverse read `R`, the analysis sequence is:

`reverse_complement(R)`

Base quality arrays must undergo the same positional reversal. Raw AB1 traces are not physically reversed; analysis indices are mapped back to raw base-call and trace sample positions.

## 2. ClustalW

ClustalW 2.x is the primary nucleotide alignment engine selected for this project because it matches the user's existing workflow. The starter does not silently fall back to another aligner.

Multiple sequence alignment is useful for a common reference/forward/reverse coordinate frame, but repetitive sequence can permit more than one plausible gap placement. Reviewers must inspect ambiguous repeat boundaries and indel regions. For high-stakes repeat analysis, later versions should compare pairwise reference-to-read alignments and/or constrain expected coding-frame boundaries, while preserving ClustalW as the reported primary alignment.

## 3. Target protein repeat

The first confirmed repeat pattern is:

- display notation: `GDRA(A/D)GQPA`
- regex: `GDRA[AD]GQPA`
- length: 9 amino acids
- variable/focal position for the notebook workflow: fifth residue (zero-based offset 4)
- allowed amino acids at the focal position: A (alanine) or D (aspartic acid)

The supplied A1164 reference CDS translates in reading frame 0 and contains 18 exact occurrences of this motif. The application exposes a per-analysis reading-frame selection (0, 1 or 2); users must confirm the correct frame for each reference. In the supplied A1164 reference fixture, their protein starts are 96, 105, 114, 123, 132, 141, 150, 159, 168, 177, 186, 195, 204, 213, 222, 231, 240 and 249. The fifth-residue positions are 100 through 253 in steps of nine. This count is a fixture check, not a hard-coded repeat count.

### Focal codon mapping

For a protein residue at 1-based position `p` in a CDS translated in frame `f`, the 0-based reference nucleotide start is:

`f + 3 * (p - 1)`

The starter uses this expression only for reference-CDS coordinate derivation. The corresponding forward/reverse codons are extracted by mapping the three reference nucleotide positions through the alignment columns. Their read-local nucleotide coordinates are taken from the alignment index map, not inferred from amino-acid coordinates.

## 4. Interpretation categories

| Observation | Safe initial label | Not enough to conclude |
|---|---|---|
| Forward and reverse codons encode same AA as reference | No difference detected at focal residue | That the full read is error-free |
| Forward and reverse encode same alternative AA | Concordant difference candidate | Population polymorphism or biological significance |
| Forward and reverse disagree | Strand disagreement | Which strand is correct |
| One read covers the codon | Single-strand evidence | A confirmed variant |
| No complete codon | Insufficient coverage | Deletion |
| Internal gap in a read alignment | Possible indel | True genomic indel without trace/context review |
| IUPAC ambiguity / secondary peak | Ambiguous or possible overlapping peak | Heterozygosity or contamination |
| Cluster of ambiguous/overlapping calls | Possible mixed-signal pattern | Confirmed mixed template or contamination |

## 5. Chromatogram metrics

AB1 files typically provide four dye-channel signal arrays, base calls, peak locations and per-base quality values. The parser uses ABIF tags exposed by Biopython:

- `FWO_1`: dye channel order;
- `DATA9`–`DATA12`: primary signal arrays;
- `PBAS2`: called bases;
- `PLOC2`: peak sample positions;
- `PCON2`: per-base quality confidence.

Initial metrics include:

- Phred quality at the base call;
- called channel amplitude at the peak location;
- largest non-called channel amplitude and its ratio to the called channel;
- peak width at half-height;
- peak width relative to nearby local median.

### Provisional thresholds

The starter defaults to Q<20 for a low-quality review flag, secondary/called channel ratio >=0.30 for a possible overlapping-peak flag, and peak-width ratio outside 0.50–2.00 for a possible shape outlier. These are software defaults only. They are not laboratory-validated cutoffs and must be configured from reviewed datasets before operational use.

Peak width depends on instrument, chemistry, dye, signal processing and local trace conditions. A ratio flag is a prompt to inspect the trace, not a definitive diagnosis.

## 6. Polymorphism versus sequencing error

A single sample differing from the reference may reflect:

- a true sample/reference sequence difference;
- a base-calling error;
- poor signal or dye cross-talk;
- mixed templates or non-specific amplification;
- a local alignment ambiguity, particularly inside repeats;
- an unrecognised indel or coordinate shift.

Agreement between forward and reverse reads strengthens a candidate call but does not establish a population polymorphism. The final interpretation should consider chromatogram clarity, independent sequencing evidence, sample provenance and study design.

## 7. Mixed-template interpretation

A run of overlapping or ambiguous peaks can be consistent with mixed templates, heterozygosity, a heterozygous indel, contamination, non-specific amplification or another technical issue. The platform must use language such as `possible mixed-signal pattern` and retain the underlying positions. It must not automatically label the sample contaminated.

## 8. Codon consequences

For a complete, unambiguous codon, translate the reference, forward and reverse codons. Report whether observed codons encode the same or different amino acids. The term synonymous/nonsynonymous may be used only when the codon correspondence and reading frame are unambiguous. Do not translate partial codons across a gap or low-confidence region as if they were complete.

## 9. Future validation work

- compare software motif/codon rows with researcher notebook annotations;
- calibrate quality and secondary-peak thresholds against expert labels;
- validate trace-to-read coordinate mapping for forward and reverse AB1 files;
- test sequencing artefacts near homopolymers and tandem repeats;
- benchmark ClustalW gap placement against manually reviewed alignments;
- test positive/negative controls for mixed-template indicators;
- introduce versioned thresholds and store them in project provenance.

## 10. Alignment and package references

- ClustalW 2.x project and downloads: https://www.theclustal.com/clustal2/
- ClustalW command-line parameters: https://sources.debian.org/src/clustalw/2.1%2Blgpl-6/clustalw_help
- Debian package information: https://packages.debian.org/stable/science/clustalw

The adapter uses the documented `-INFILE`, `-ALIGN`, `-TYPE=DNA`, `-OUTPUT=FASTA`, `-OUTFILE` and `-QUIET` command-line options.
