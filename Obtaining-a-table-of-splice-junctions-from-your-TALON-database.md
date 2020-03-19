## Obtaining a table of splice junctions from your TALON database

After running TALON, you may want to examine splice junction usage. To do so, we have provided a tool to extract splice junctions from a TALON database.

```bash
talon_get_sjs --h

Usage: talon_get_sjs [options]

Options: 
  -h, --help            show this help message and exit
  --gtf                 TALON GTF file from which to extract exons/introns
  --db                  TALON database from which to extract exons/introns
  --ref                 GTF reference file (ie GENCODE). Will be used to label
                        novelty.
  --mode                Choices are 'intron' or 'exon' (default is 'intron').
                        Determines whether to include introns or exons in the
                        output
  --outprefix           Prefix for output file
```