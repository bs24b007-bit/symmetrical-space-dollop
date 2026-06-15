# Gene Sequence Analysis Tool

This tool analyzes DNA sequences from direct input or a FASTA file.

## Features

- GC content calculation
- Reverse complement generation
- Open Reading Frame (ORF) detection
- Protein translation (frame 1)
- Molecular weight calculation for DNA and translated protein

## Usage

From a direct sequence:

```bash
python gene_sequence_analysis.py --sequence ATGCGTACGTTAG
```

From a FASTA file:

```bash
python gene_sequence_analysis.py --file sequence.fasta
```

Piped input or file path via stdin:

```bash
echo ">seq1\nATGCGTACGTTAG" | python gene_sequence_analysis.py
```

## Notes

- The tool normalizes input to uppercase A/C/G/T and ignores invalid characters.
- ORF detection uses a default minimum length of 90 bp and reports the top 10 ORFs by length.
