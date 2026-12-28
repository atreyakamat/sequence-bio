# DNA Sequence Workbench

Plans for a local tool that compares Sanger DNA sequences, checks the quality of the traces and looks at repeats codon by codon.

> **Status: planning only.** This repo holds the specification. There is no code to run yet.

## What the tool should do

1. Take one reference coding DNA sequence.
2. Take a forward and a reverse read, as FASTA, AB1 or both.
3. Align them with ClustalW and keep the original traces as separate evidence.
4. Find a set protein motif in the translated reference and compare each repeat across the three sequences.
5. List possible problems for a researcher to accept, reject or leave for later. It never edits the original sequences.

It is meant to help a researcher review data. It is not diagnostic software.

## Planned stack

Python, FastAPI, Biopython and ClustalW for the API, with a React interface.

## The documents

| File | What it covers |
|---|---|
| [PRD.md](PRD.md) | What to build and for whom |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the parts fit together |
| [SCIENTIFIC_METHODS.md](SCIENTIFIC_METHODS.md) | Alignment, codons and coordinates |
| [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md) | Interface and code rules |
| [VALIDATION_PLAN.md](VALIDATION_PLAN.md) | How the results will be checked |
| [prompt.md](prompt.md) | The full brief for building it |
