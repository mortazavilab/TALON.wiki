## TALON run: 4/22/18
I performed the following analysis on PB48 and PB49:
* **Ran STAR on the full-length read of insert (ROIs) of each library independently**
* **Ran TranscriptClean v1.1 on the STAR results independently**
* **Removed any remaining non-canonical transcripts from the TranscriptClean results independently.**
* **Ran TALON v0.1-alpha on the output together**
* **Ran plot_talon.R on the TALON output in order to assess transcript reproducibility.** The script applied a filter such that transcripts that only appeared once in the data were removed. Transcripts that appeared twice or more (not necessarily in the same library) were kept, and these are the ones shown in the plots.

The exact scripts I used can be found here: [talon_PB48-PB49_scripts_4-22-18.zip](https://github.com/dewyman/TALON/files/1959097/talon_PB48-PB49_scripts_4-22-18.zip)

Run directory: /bio/dwyman/pacbio_f2016/K562/TALON_v0.1-alpha_PB48-PB49_4-22-18

### Results:

#### Table 1: Read Counts 
| Analysis stage                    | PB48          | PB49          | 
| --------------------------------- | ------------- | ------------- |
| Total ROIs                        |        185268 |        187336 |
| Full-length ROIs (input to STAR)  |        115191 |        118004 |
| Uniquely mapped ROIs (input to TC)|        98253 |          102085|
| Canon. ROIs (input to TALON)      |        96557 |         100333 |

#### Figure 1: Gene and transcript reproducibility 
* Left: Genes detected in PB48 and PB49. 87% were shared.  
* Right: Isoforms detected in PB48 and PB49. 80% were shared.   
<img src="https://user-images.githubusercontent.com/8904542/39410248-e956c35e-4ba9-11e8-8cc1-96e9cc95c34e.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39410250-e9870f32-4ba9-11e8-92e8-8a987c156a7c.png" width="50%"/>

#### Figure 2: Gene and transcript abundance correlation
* Left: Gene Expression Correlation
* Right: Isoform Expression Correlation  
<img src="https://user-images.githubusercontent.com/8904542/39410247-e9010694-4ba9-11e8-9b00-b03ae77b7e36.png" width="50%"/><img src="https://user-images.githubusercontent.com/8904542/39410249-e96e70d0-4ba9-11e8-892a-bb51830062a6.png" width="50%"/>