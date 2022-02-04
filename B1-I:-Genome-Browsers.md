_Course: VT22 Bioinformatics 1 (SC00037)_
<hr>

**The aim of these exercises is to introduce you to:**

1. The frequently used **NCBI** system for accessing molecular biology information

2. The **UCSC Genome Browser**, a web-based system for accessing genome information and other molecular biology data

3. **Ensembl** and their retrieval engine BioMart

<hr>
<p align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ncbi.jpg" width="20%">&nbsp;&nbsp;
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ucsc.PNG" width="40%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ensembl.PNG" width="20%">
<\p>
<hr>

   
Here we will examine the **blood coagulation Factor IX**, which is associated with the bleeding disease: _Hemophilia B_.

# NCBI

## Global search

Go to  [NCBI](http://www.ncbi.nlm.nih.gov/) . You will see all the different databases listed on your left.

Enter ``Factor IX`` and see how many hits you get in the different datasets.

>Q1. What would happen if instead of searching for Factor IX you search F9, which is the name of the gene for this coagulation factor?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q1_1.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q1_2.png" width="100%">

</details><br>-->


Locate the gene that codes for the human ``Factor IX`` from the ``Gene`` section and display the record. Scroll down and see what information you can find about this gene. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_info.png" width="80%">


>Q2. In what tissue is this gene the most expressed? (Look at total ``RNA from 20 human tissues``)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q2.png" width="80%">

```
Liver
```

</details><br>-->


>Q3. How many orthologues genes can you find?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q3.png" width="100%">
<hr>
<img src="NCBI_imgs/taxon.png" width="70%">

```
290 within vertebrates
```

</details><br>-->

>Q4. How many different names (aliases) do you find for this gene?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q4.png" width="100%">

```
6 (FIX; P19; PTC; HEMB; THPH8; F9 p22)
```

</details><br>-->

>Q5. What medical conditions have been associated with this gene? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q5.png" width="100%">

```
3 conditions so far
```

</details><br>-->

Look under the header ``NCBI Reference Sequences (RefSeq)``

>Q6. How many different isoforms are there of this gene?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q6.png" width="100%">

```
Two, one is shorter than the other
```

</details><br>-->

Let's have a look at isoform 1. Click on ``NP_000124.1``

>Q7. How many amino acids are there in this isoform 1?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q7.png" width="100%">

```
461
```

</details><br>-->

Click on ``Graphics``. Now you will see the features of the protein and not the gene!

>Q8. Why do you think one part of the protein is called ``heavy chain`` and the other ``light chain``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q8_1.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q8_2.png" width="100%">

```
Due to the size of each part respectively, the heavy chain is 235aa and the light chain is 145aa.
```

</details><br>-->

## 3D structure database

Go back to the ``Gene`` report.
Under the ``NCBI Reference Sequences (RefSeq)`` section follow the link to UniProtKB/Swiss-Prot ID ``P00740``. 
Scroll down and scan what information you can get here. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/uniprot_info.png" width="100%">

</details><br>-->


>Q9. According to the ``GO - Cellular component``, under the ``Subcellular location`` section, where can F9 be found?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/subcellular_location.png" width="100%">

</details><br>-->

Posttranslational modifications (PTMs) are covalent processing events that change the properties of a protein by proteolytic cleavage and adding a modifying group, such as acetyl, phosphoryl, glycosyl and methyl, to one or more amino acids. 

>Q10. What kind of such PTMs does F9 can go through?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ptms.png" width="100%">

</details><br>-->



Go to the ``Cross-references`` section. Look for the 3D structure with the entry ID ``1RFN`` and follow the link. This will open the ``PDB`` database. Remember that this database is hosted at different sites, so depending on which site you choose (PDBe - Europe, PDBj - Japan, RCSB PDB - US), the layout will be slightly different but the data will be the same. 

This structure was elucidated via X-ray diffraction using a solution that besides containing ``F9``, contained three ligands.


>Q11. What are those ligands?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q9_1.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_pdb.png" width="100%">

```
Calcium Ion, P-Amino Benzamidine, Tertiary-Butyl Alcohol
```

</details><br>-->

>Q12. What are the weights of the two different chains?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q10.png" width="60%">

```
Heavy Chain A is 26.19 KDa
Light Chain B is 6.26 KDa
```

</details><br>-->

## OMIM database

Information about diseases associated with this gene can be found at the OMIM (Mendelian Inheritance in Man (OMIM) database. 

Go back to the the Gene report and click ``OMIM`` under ``Related information``. 

Click on the entry ``300746 - Coagulation factor IX; F9``.

There is a lot of information related to this specific gene.

>Q13. Can you find the mode of inheritance for Hemophilia B?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q11_1.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q11_2.png" width="100%">

```
X linked recessive
```

</details><br>-->


Under ``Allelic Variants`` there is a list of mutations that are linked to disease. 
One of the allelic variants is called ``SEATTLE-2`` and causes severe hemophilia B.

>Q14. What is the difference between this variant and the normal gene? What is the effect on the protein with this change in the gene?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q12.png" width="100%">

```
In the variant SEATTLE-2 there is a deletion of a single adenine nucleotide in exon 5.

The result is a frameshift that converts an aspartic acid at 
position 85 in the protein to a valine and the formation of a 
stop signal at position 86.
```

</details><br>-->

## Query retrieval

In this section you will try some queries with the NCBI search tool to understand the 
difference in the syntax as well as learn how to perform advanced searches to retrieve 
specific data. 

To begin with, we will use the ``human MLH1 gene``, implicated in colon cancer, to illustrate some principles.

### Boolean operators

Go to the ``Nucleotide Database``, perform a search for the following terms and make note of the number of hits you get. 

| Term                      |  Counts   |
| ------------------------- | ---------:|
| MLH1 AND cancer AND human |           |
| MLH1 AND cancer OR human  |           |
| MLH1 AND (cancer OR human)|           |
| MLH1 AND cancer NOT human |           |

>Q15. Why do you get different number of hits? Draw a Venn diagram for each term that illustrate what is included in the different searches

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

|            Term                   |  Counts   |
|-----------------------------------|----------:|
| MLH1 AND cancer AND human         |  637      |
| MLH1 AND cancer OR human          |  51832378 |
| MLH1 AND (cancer OR human)        |   2006    |
| MLH1 AND cancer NOT human         |   1131    |

<img src="NCBI_imgs/venn.png" width="100%">


</details><br>-->

Go back and search ``"MLH1 cancer human"``. Did you get any hits? Can you figure out why? Try without the ``“ ”``. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
<img src="NCBI_imgs/quotes.png" width="100%">
<hr>
<img src="NCBI_imgs/without_quotes.png" width="100%">
</details><br>-->


To the right you can see the ``Search details`` (i.e how the search engine interpreted your question 
in the form of a boolean expression). 
You can change the settings in this box and see how the counts change. 
For instance, remove: ``OR human[All Fields]``, and then add ``AND colon[Title]``

>Q16. How does the count change with these two settings?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q14_10.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q14_11.png" width="100%">

```
We are now limiting "Human" to only organism, 
if the word "Human" is in the title or somewhere else it won't be counted. 
And we are only retrieving sequences that have "colon" in the title
```

</details><br>-->

### Advanced Search Builder

As you saw above you can be more specific and specify in what fields to search for a term.

Click on ``Advanced`` under the search box.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_advanced_search.png" width="100%">


</details><br>-->



>Q17. How many records do you retrieve when searching for sequences where MLH1 is found in the title of the 
record and where the sequence is from human.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q15.png" width="100%">

```
236 with MLH1[Title] AND human[Organism]
```

</details><br>-->

Click on ``Advanced`` under the search box.

>Q18. How many chimpanzee sequences that have the word ``mRNA`` in their titles are available?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q16.png" width="100%">

```
mRNA[Title] AND chimpanzee[Organism] 

220602
```

</details><br>-->

>Q19. How many of the previous sequences are less than 100 nucleotides? _Hint: Enter a range of ``Sequence length`` where you specify a range in the format 1:100_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q17.png" width="100%">

```
mRNA[Title] AND chimpanzee[Organism] AND 1:100[Sequence Length]

191
```

</details><br>-->

>Q20. How many of the previous sequences are left if you filter away sequences described as ``partial``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q18.png" width="100%">
<hr>

```
mRNA[Title] AND chimpanzee[Organism] AND 1:100[Sequence Length] NOT partial

190
```

</details><br>-->

You might also be interested to filter out a list of genes that have been reported with a certain condition. Go to ``Gene database`` and try to identify genes involved in ``Mitochondrial biogenesis`` in humans.

>Q21. What is your search query?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q19.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q20.png" width="100%">

```
Mitochondrial biogenesis AND human [organism] 

"Mitochondrial biogenesis" AND human [organism] 
```

</details><br>-->

>Q22. How many genes did you find?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


```
375 vs 137
```
</details><br>-->


**As a note of caution:** Always browse your results, for instance, check if they are curated or predicted entries, if there are alternative spliced transcripts, if they are non-coding, etc.

# UCSC Genome Browser

## The Browser

Go to the [UCSC](https://genome.ucsc.edu) Genome browser.  At the top of the page you see several links, choose ``Genome Browser``. Under ``Genomes`` choose ``Human hg19`` (otherwise you may have different results).

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/genome_version.png" width="100%">
</details><br>-->

Type ``Factor IX`` in the search box. You will get a list of matching sequences. Follow the link  ``F9 (u004fas.1)``.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/f9_search.png" width="100%">
</details><br>-->


Click the ``default tracks`` button, between the browser and the tracks list. In the track section, you can configure the page according to your interest, displaying or hiding genomic information. For now set the following tracks (all other tracks that may be set the to **hide**):

 * Base Position -> ``dense``
 * NCBI RefSeq -> ``full``
 * UCSC Genes -> ``full``
 * OMIM Alleles -> ``full``
 * Conservaton -> ``full``
 * Encode Regulation -> ``show``

Click on ``refresh`` 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/track_ucsc.png" width="100%">
</details><br>-->

The first thing you should notice is that there are two F9 records both for RefSeq and UCSC genes.

>Q23. Why is that? What is the difference?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/ucsc_q1-10.png" width="100%">

```
One record appears to have a Coding Exon Count of 7 compared to 
the other record which has 8.
Exon 4 is missing in one of the variants
```
</details><br>-->



Zoom in on the smallest exon until you see the aminoacid sequence:

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/zoom_ucsc.png" width="100%">

</details><br>-->


>Q24. What is the amino acid sequence of this exon?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/second_ucsc.png" width="100%">

```
TEFWKQYVD
```
</details><br>-->

A nice feature of this browser is that we can inspect the genomic environment. Zoom out to see other genes in the screen (you may zoom out 100x).

>Q25. What human gene is located "to the right" of Factor IX, and what strand is it on (plus or minus)? Is it the same strand as F9?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/downstream_ucsc.png" width="100%">
<hr>
<img src="UCSC_imgs/region_ucsc.png" width="100%">

```
MCF2. They are on different strand, 
MCF2 is on the minus strand and F9 is on the plus strand.
```
</details><br>-->

The ``OMIM Alleles`` track shows all variants in the OMIM database that have been associated with dbSNP identifiers (single nucleotide polymorphisms that are common in the population).

>Q26. Why are they mostly distributed over the exons? You can click on ``OMIM Allelic Variant Phenotypes`` to display all the individual variants. Click again and you will condense the information.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/omim_ucsc.png" width="100%">

```
The variants in exons are more likely to affect the protein sequence
and therfore a possible change in the phenotype
```
</details><br>-->


Now, zoom in on the sixth exon of the first transcript (the one with 8 exons). Right-click on ``Omim Alleles`` and select ``full``.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/omim_zoom.png" width="100%">
<hr>
<img src="UCSC_imgs/omim_full.png" width="100%">
<hr>
<img src="UCSC_imgs/omim_pheno.png" width="100%">

</details><br>-->




>Q27. What other diseases/phenotypes besides Hemophilia B are related to the variants in this exon? Click on them to learn why are they different fom Hemophilia B

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/omim_hemoBM.png" width="60%">
<hr>
<img src="UCSC_imgs/omim_venous.png" width="70%">

```
 .0031 HEMOPHILIA B(M)  and  
 .0028 DEEP VENOUS THROMBOSIS, PROTECTION AGAINST
```
</details><br>-->


The ``ENCODE Regulation`` section shows information relevant to the regulation of transcription at different levels. By default three tracks are shown:

* **H3K27Ac Mark**: show where enhancer regions may be due to the modification of histone proteins
* **DNaseI Clusters**: show regions that are likely to be regulatory in nature
* **Transcription Factor ChIP**: show DNA regions where transcription factors, proteins responsible for modulating gene transcription, bind


>Q28. Can you see any putative transcription factor binding site annotations from ENCODE? Mention some transcription factors.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/txn_ucsc.png" width="100%">

```
CTCF, RUNX3, BATF, etc
```
</details><br>-->



Looking at the ``Conservation`` section, by default you will see:

* the **100 Vert. Cons** track: that shows the conservation across 100 vertebrates Base-wise obtained by PhyloP
* the **Multiz Align** track: that shows the alignment of 100 Vertebrates in pack mode obtained by Multiz

>Q29. According to the ``100 Ver. Cons`` track, what are the most conserved regions? Why are these regions strongly conserved across different organisms?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/phylo_ucsc.png" width="100%">


```
The most conserved regions are the protein coding regions. 
The strongly conserved regions are likely important for housekeeping
functions in different organisms.
```

</details><br>-->

## Tools

You can also use the browser to identify a specific sequence.
Below is a primer pair designed to amplify one exon from a human gene: 

    1) TCTCTCCAACTTTGCACTTTTC  Forward
    2) AAGGCTAAGGTCAGCCATGA    Reverse

Try ``BLAT`` under ``Tools`` to find the location of the sequences. (Still use the Human assembly hg19) 

>Q30. Are the primers unique? For both primers what is the start and end position in bps? To what strand do they bind? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/blat_ucsc_both.png" width="100%">
<hr>
<img src="UCSC_imgs/blat_results.png" width="100%">


```
Yes each primer only has one match.

1. Forward: start 33036075, end 33036096 (span: start 1, end 22)
            binds the plus strand
 
2. Reverse: start 33036355, end 33036374 (span: start 1,  end 20)
            binds the minus strand
```
</details><br>-->

Now run ``In-Silico PCR`` with default parameters


>Q31.What is the name of the gene and the exon number that is supposed to be amplified?  _Hint: Click on the link to get to the browser_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/insilico_ucsc.png" width="100%">
<hr>
<img src="UCSC_imgs/insilico_res_ucsc.png" width="60%">
<hr>
<img src="UCSC_imgs/sod1.png" width="100%">

```
Exon 2 of 5 of the SOD1 gene
```
</details><br>-->



## The Table Browser

UCSC also provides text-based access to the genome assemblies and annotation data stored in the Genome Browser.

Let's suppose we would like to **_get the sequences of all genes in chrX that are transcribed from the positive strand and that overlap with expression data._**

Go to the ``Table Browser`` under ``Tools`` and make sure the following is selected, since we want human sequences from RefSeq:

 * clade: ``mammal``
 * genome: ``human``
 * assembly: ``GRch37/hg19``
 * group: ``Genes and predictions``
 * track: ``NCBI RefSeq`` 
 * table: ``RefSeq Curated``
 
Now we need to filter the data, set the following:
 
 * position: ``chrX``
 * filter: ``create``, set strand to ``+``
 * intersection: ``create``, then
    * group: ``expression``
    * track: ``GTEx Gene V8``
    
<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/table_ucsc.png" width="100%">
<hr>
<img src="UCSC_imgs/filter_ucsc.png" width="80%">
<hr>
<img src="UCSC_imgs/intersect_ucsc.png" width="100%">

</details><br>-->
    
 
This will select genes only on the positive strand from the chrX and that has an overlap with some kind of expression data from GTEx
 
Finally set the output format as ``sequence``. Click on ``summary/statistics``. Here you can see how many records matched your criteria. 

>Q32. How many sequence items are you counting?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/download_ucsc.png" width="50%">

```
1,362
```

</details><br>-->

Go back to the Table Browser. You can now download the data by clicking ``get output`` for further studies/processing. But we will skip this for the time being.


## Visualization of your own data

If you have information obtained from your own experimental work you may upload it to the UCSC browser. If for instance, you have located novel variants, or novel expressed transcripts it could be interesting to view their location in context of several information resources. Here is a very simple toy example of how to add a custom track to the browser.  

Go to the ``Genome Browser``. Click on ``add custom tracks`` and make sure to select assembly hg19. Then paste the text below in the ``Paste URLs or data`` box and ``submit``:

    browser position chr22:20100000-20100900
    track name=coords description="Chromosome coordinates list" visibility=2, color=255,0,0,  
    chr22 20100000 20100100  
    chr22 20100500 20100600

In the resulting page all your custom tracks will be displayed. In this case, only the one we have created is shown. Check that ``Genome Browser`` is selected as **view in**. Click ``go``. You should now see a new track with lines corresponding to the regions listed above in red.

>Q33. In this case what is the name of the gene overlapping with your custom tracks?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/ucsc_q14-1.png" width="100%">
<hr>
<img src="UCSC_imgs/custom_ucsc.png" width="100%">
<hr>
<img src="UCSC_imgs/custom_red_ucsc.png" width="100%">

```
TRMT2A, tRNA methyltransferase 2 homolog A
```

</details><br>-->

# Ensembl

## The Browser

Go to the [Ensembl](http://www.ensembl.org/index.html) genome browser and choose the human assembly ``GRCh38``.

Search for F9 or directly use its ensemblID: ``ENSG00000101981``


>Q34. How many hits did you find? what kind of hits?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/ensembl_q1.png" width="100%">

```
4, one points to the gene, two are transcripts and one 
lead us to the gene tree of F9

```

</details><br>-->

Select the gene record. 

>Q35. How many orthologues does this gene have in Ensembl? Was it the same in NCBI?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/homologues_ensembl.png" width="100%">

```
215, there are less orthologues found here than in NCBI (290)
This was different last year!
```
</details><br>-->


>Q36. How many transcripts/splice variants does this gene have? How reliable are they? _Hint: Click on ``Show transcript table`` and explore the ``Flags`` colum_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/variants_ensembl.png" width="100%">
<hr>
<img src="Ensembl_imgs/variants_flags_ensembl.png" width="80%">

```
2 protein coding F9-201 and F9-202, both with TSL:1 
2 processed transcripts F9-204 and F9-203, TSL:5 or non (transcript support level)
```

</details><br>-->

>Q37. What is the length in bps of the protein coding transcripts?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
F9-201 => 2800 bp
F9-202 => 1272 bp
```

</details><br>-->


In the viewer, besides the ``Genes`` track, the ``Regulatory Build`` is depicted. One of the annotated regulators is ``CTCF``

>Q38. Is this annotation consistent to the UCSC annotation on Transcription factors?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/regulation_ensembl.png" width="100%">


</details><br>-->





Ensembl has some nice features to highlight functional elements in the nucleotide or amino- acid sequence. 

Click on ``Sequence`` in the left menu and scroll down.

>Q39. What is the nucleotide sequence for exon no 2 (copy/paste)?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/ensembl_q7.png" width="100%">

```
TTTTTCTTGATCATGAAAACGCCAACAAAATTCTGAATCGGCCAAAGAGGTATAATTCAG
GTAAATTGGAAGAGTTTGTTCAAGGGAACCTTGAGAGAGAATGTATGGAAGAAAAGTGTA
GTTTTGAAGAAGCACGAGAAGTTTTTGAAAACACTGAAAGAACA
```

</details><br>-->

Now click on the transcript ``F9-201`` in the **transcript table**, and then ``Exons`` in the left menu. Scroll down and check how the sequence has now been annotated. 

>Q40. How many known stop gained variants can you find in exon 2?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/annotation2_ensembl.png" width="100%">

```
3
```
</details><br>-->

Click on ``Protein`` in the left menu and scroll down.

>Q41. Locate the same amino acid sequence as we previously identified in UCSC for the smallest exon. Is it the same? (copy/paste)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/protein_ensembl.png" width="100%">

```
TEFWKQYVD
```
</details><br>-->

## BioMart

Now let's do some data mining. We will identify **sheep genes that are orthologues to human coding genes related to coagulation**.

Go to ``BioMart`` through the Ensembl webpage.

First, let's identify the human coding genes that are related to coagulation.

Select the human database:

 * Database: ``Ensembl Genes 105``
 * Dataset: ``Human genes (GRCh38.p13)``
 
Select protein coding genes that are involved in the coagulation process:

 * On your left click on ``Filters`` 
 * ``Gene -> Gene type -> protein_coding``
 * ``Gene Ontology -> GO Term Name``
      * Type: ``coagulation``

Select the information we would like to display: 

 * On the left menu click on ``Attributes``
 * ``Features -> External -> GO -> Go Term Definition``

By clicking on ``Results`` you will see the list of genes, and we can corroborate that they are involved in coagulation
by reading the GO term definition.

>Q42. How many coding genes are involved in coagulation? _Hint: Click on ``Count``_


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/results_ensembl.png" width="100%">

```
247/68005
```

</details><br>-->


Now, let's extract the sheep ortologues of these genes:

 * Under ``Filters``
 * ``MULTI SPECIES COMPARISONS -> Homologue filters -> Orthologous Sheep Genes``
 * Under ``Attributes``
 * ``Homologues -> ORTHOLOGUES [P-T] -> Sheep Orthologues``
 * Select the following:
   * ``Sheep gene name``
   * ``Sheep chromosome/scaffold name``
   * ``Sheep chromosome/scaffold start (bp)``
   * ``Sheep chromosome/scaffold end (bp)``
   * ``Sheep orthology confidence [0 low, 1 high]``
 
Count and get the results.

>Q43. How many genes did you find that were orthologues?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/sheep_one_ensembl.png" width="100%">

```
207
```
</details><br>-->

***
### Home: [Bioinformatics 1 (SC00037)](https://github.com/bcfgothenburg/VT22/wiki/Bioinformatics-I)
***

_NCBI: Developed by Tore Samuelsson, Marcela Dávila, 2010. Modified by Marcela Dávila and Katarina Truvé, 2017. Modified by Marcela Dávila, 2022_
_UCSC: Developed by Tore Samuelsson and Marcela Dávila, 2010. Modified by Marcela Dávila, 2022_
_Ensembl: Developed by Katarina Truvé, 2017. Modified by Marcela Dávila, 2022_

