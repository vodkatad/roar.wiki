![](./img/logo_small.png)

Roar package is downloadable and installable via [Bioconductor](http://www.bioconductor.org/packages/release/bioc/html/roar.html)

**Basic usage examples**

`$ roarWrapper.R -r condition1.bam -l condition2_rep1.bam,condition2_rep2.bam -a roar.gtf > roar_results`

Alternative polyadenylation sites annotation files in gtf format based on PolyADB version 2 are available for human (hg19) and mouse (mm9):

*   [mouse annotation file](./mm.gtf)
*   [human annotation file](./hs.gtf)

We also have gtf based on [APASdb](http://mosas.sysu.edu.cn/utr/) for human (hg19):

*   [human annotation file](./hs_apasdb.gtf)

If you need gtf files for other species you can produce them following the vignette istructions or ask [me](mailto:elena.grassi@unito.it)!

In Bioconductor 3.3 we added to roar the support to work efficiently with multiple APA sites for each gene.
Annotation files for multiple analyses: human [gtf](./hs_multiple.gtf) based on PolyADB or [the one](./hs_multiple_apas.gtf) based on APASdb. There is also a [mouse gtf](./mm_multiple.gtf) based on PolyADB.

<span class="big">hg38 annotation files, refseq version 79</span>
Note that the APAS coordinates obtained from PolyADB and APASdb where converted to hg38 via liftover.
*   [APASdb single APA annotation file](./hg38_apas.gtf)
*   [PolyADB single APA annotation file](./hg38_polya.gtf)
*   [APASdb multiple APA annotation file](./hg38_apas_multiple.gtf)
*   [PolyADB multiple APA annotation file](./hg38_polya_multiple.gtf)

<span class="big">...need help?</span>  
For any question about Roar feel free to write [me](mailto:elena.grassi@unito.it) (Elena Grassi).

</div>
