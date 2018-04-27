## TALON run: ENCODE UCI-Caltech spring retreat 4/20/18

To prepare for the ENCODE UCI-Caltech spring retreat on 4/20/18, I performed the following analysis of the GM12878 libraries PB36 and PB38:
* **Ran STAR on each library independently**
* **RAN TALON on the output of the STAR runs together**
* **Ran plot_talon.R on the TALON output in order to assess transcript reproducibility.** The script applied a filter such that transcripts that only appeared once in the data were removed. Transcripts that appeared twice or more (not necessarily in the same library) were kept, and these are the ones shown in the plots. I may want to change this in the future to require two occurrences in the same library (it is worth testing how this would affect the results). 

Slides from this meeting can be found here:
[ENCODE Spring Retreat, April 20, 2018 (TALON).pdf](https://github.com/dewyman/TALON/files/1956289/ENCODE.Spring.Retreat.April.20.2018.TALON.pdf)

Note that the steps above do not include TranscriptClean. This is because TranscriptClean had a micro-exon bug at the time that I hadn't gotten around to fixing. Now that TranscriptClean release v1.1 includes the bug fix, it will be incorporated into the TALON pipeline.