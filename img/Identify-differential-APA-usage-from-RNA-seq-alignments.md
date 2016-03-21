![](./img/logo_small.png)

<div id="main">

## Identify differential APA usage from RNA-seq alignments

Roar package is downloadable and installable via [Bioconductor](http://www.bioconductor.org/packages/release/bioc/html/roar.html)

<span class="big">Basic usage examples</span>  

<pre class="code">$ roarWrapper.R -r condition1.bam -l condition2_rep1.bam,condition2_rep2.bam -a roar.gtf > roar_results </pre>

Alternative polyadenylation sites annotation files in gtf format based on PolyADB version 2 are available for human (hg19) and mouse (mm9):

*   [mouse annotation file](./mm.gtf)
*   [human annotation file](./hs.gtf)

We also have gtf based on [APASdb](http://mosas.sysu.edu.cn/utr/) for human (hg19):

*   [human annotation file](./hs_apasdb.gtf)

If you need gtf files for other species you can produce them following the vignette istructions or ask [me](mailto:elena.grassi@unito.it)!

In Bioconductor 3.3 roar will have the support to work efficiently with genes with multiple APA sites. If want to try it now you can use the [devel version](http://www.bioconductor.org/packages/devel/bioc/html/roar.html) of the package from Bioconductor and the human [gtf](./hs_multiple.gtf) based on PolyADB or [the one](./hs_multiple_apas.gtf) based on APASdb. There is also a [mouse gtf](./mm_multiple.gtf) based on PolyADB.

<span class="big">...need help?</span>  
For any question about Roar feel free to write [me](mailto:elena.grassi@unito.it) (Elena Grassi).

</div>
