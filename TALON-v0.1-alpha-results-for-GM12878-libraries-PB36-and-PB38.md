## TALON run: ENCODE UCI-Caltech spring retreat 4/20/18

To prepare for the ENCODE UCI-Caltech spring retreat on 4/20/18, I performed the following analysis of the GM12878 libraries PB36 and PB38:
* **Ran STAR on the full-length read of insert (ROIs) of each library independently**
* **Ran TALON v0.1-alpha on the output of the STAR runs together**
* **Ran plot_talon.R on the TALON output in order to assess transcript reproducibility.** The script applied a filter such that transcripts that only appeared once in the data were removed. Transcripts that appeared twice or more (not necessarily in the same library) were kept, and these are the ones shown in the plots. I may want to change this in the future to require two occurrences in the same library (it is worth testing how this would affect the results). 

Slides from this meeting can be found here:
[ENCODE Spring Retreat, April 20, 2018 (TALON).pdf](https://github.com/dewyman/TALON/files/1956289/ENCODE.Spring.Retreat.April.20.2018.TALON.pdf)

Note that the steps above do not include TranscriptClean. This is because TranscriptClean had a micro-exon bug at the time that I hadn't gotten around to fixing. Now that TranscriptClean release v1.1 includes the bug fix, it will be incorporated into the TALON pipeline.

## TALON run: 4/22/18
After fixing the TranscriptClean bug, I performed the following analysis on PB36 and PB38:
* **Ran STAR on the full-length read of insert (ROIs) of each library independently**
* **Ran TranscriptClean v1.1 on the STAR results independently**
* **Removed any remaining non-canonical transcripts from the TranscriptClean results independently.**
* **Ran TALON v0.1-alpha on the output together**
* **Ran plot_talon.R on the TALON output in order to assess transcript reproducibility.** The script applied a filter such that transcripts that only appeared once in the data were removed. Transcripts that appeared twice or more (not necessarily in the same library) were kept, and these are the ones shown in the plots.

The exact scripts I used can be found here: [talon_4-22-18_scripts.zip](https://github.com/dewyman/TALON/files/1956717/talon_4-22-18_scripts.zip) 

Run directory: /bio/dwyman/pacbio_f2016/GM12878/TALON_v0.1-alpha_PB36-PB38_4-22-18

### Results:

#### Table 1: Read Counts 
| Analysis stage                    | PB36          | PB38          | 
| --------------------------------- | ------------- | ------------- |
| Total ROIs                        |        220797 |        241109 |
| Full-length ROIs (input to STAR)  |        146924 |        146754 |
| Uniquely mapped ROIs (input to TC)|        125073 |        126600 |
| Canon. ROIs (input to TALON)      |               |               |

#### Figure 1: Gene and transcript reproducibility 
* Left: Genes detected in PB36 and PB38. 87% were shared.  
* Right: Isoforms detected in PB36 and PB38. 76% were shared.   
<img src="https://user-images.githubusercontent.com/8904542/39388566-e97a385e-4a35-11e8-9dae-513b2e3e20f7.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39388570-ec4ad958-4a35-11e8-91f5-d2c81ce13af0.png" width="50%"/>

#### Figure 2: Gene and transcript abundance correlation
* Left: Gene Expression Correlation
* Right: Isoform Expression Correlation  
<img src="https://user-images.githubusercontent.com/8904542/39390504-3c64f1a8-4a4a-11e8-8271-97db85e74157.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39390506-3e059b70-4a4a-11e8-833d-bdd1786a591c.png" width="50%"/>