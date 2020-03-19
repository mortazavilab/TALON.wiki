## Formatting a GTF annotation to work with TALON

GTFs are notoriously difficult to work with as they are so variable, and TALON was developed to work with GENCODE GTF annotations. But we know that there are many other flavors of GTF out there, and thus have tried to accommodate them through various means. Listed here are several varieties of GTF we've encountered, and how we can format them to work with TALON.

1. GTF has only exon entries (no gene or transcript entries)

The script reformat_GTF.py will fix this type of GTF. It infers the transcript and gene entries from the last column of each exon entry. You can run it as follows: 

```
talon_reformat_gtf --h
```
