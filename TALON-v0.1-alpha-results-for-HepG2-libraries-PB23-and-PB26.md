## TALON run: 4/29/18
I performed the following analysis on PB48 and PB49:
* **Ran STAR on the full-length read of insert (ROIs) of each library independently**
* **Ran TranscriptClean v1.1 on the STAR results independently**
* **Removed any remaining non-canonical transcripts from the TranscriptClean results independently.**
* **Ran TALON v0.1-alpha on the output together**
* **Ran plot_talon.R on the TALON output in order to assess transcript reproducibility.** The script applied a filter such that transcripts that only appeared once in the data were removed. Transcripts that appeared twice or more (not necessarily in the same library) were kept, and these are the ones shown in the plots.

The exact scripts I used can be found here: [talon_PB23-PB26_scripts_4-29-18.zip](https://github.com/dewyman/TALON/files/1959620/talon_PB23-PB26_scripts_4-29-18.zip)

Run directory: /bio/dwyman/pacbio_f2016/HepG2/TALON_v0.1-alpha_PB23-PB26_4-29-18

### Results:

#### Table 1: Read Counts 
| Analysis stage                    | PB23          | PB26          | 
| --------------------------------- | ------------- | ------------- |
| Total ROIs                        |        153435 |         163441|
| Full-length ROIs (input to STAR)  |          87287|         107156|
| Uniquely mapped ROIs (input to TC)|          73239|          89579|
| Canon. ROIs (input to TALON)      |          71526|          87851|

#### Figure 1: Gene and transcript reproducibility
* Left: Genes detected in PB23 and PB26. 77% were shared.  
* Right: Isoforms detected in PB23 and PB26. 69% were shared.   
<img src="https://user-images.githubusercontent.com/8904542/39416103-133cee50-4bff-11e8-8a62-937117535497.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39416105-139a6562-4bff-11e8-8515-361b7785c1e0.png" width="50%"/>

#### Figure 2: Gene and transcript abundance correlation
* Left: Gene Expression Correlation
* Right: Isoform Expression Correlation  
<img src="https://user-images.githubusercontent.com/8904542/39416102-130e5cca-4bff-11e8-90f6-da528de8d89c.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39416104-1354753e-4bff-11e8-9831-b0d38fa29b29.png" width="50%"/>