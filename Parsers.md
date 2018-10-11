Contains scripts which can be used to format and extract data from standard file formats.
# File Formats Supported
* BAM
* BLAT
* [FASTA](#fasta)
* FASTQ
* GFF
* SAM
* VCF

## Fasta
### Dividing a multi-fasta file into separate fasta files where each fasta contains one molecule sequence
```
cd separate_fasta_seqs               # open the directory
make                                 # compile
./fasta_separator input.fasta        # run
```
