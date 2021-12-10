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

   
Here we will examine the blood coagulation Factor IX, which is associated with the bleeding disease: Hemophilia B.

# NCBI

## Global search

Go to  [NCBI](http://www.ncbi.nlm.nih.gov/) . You will see all the different databases listed on your left.

Enter ``Factor IX`` and see how many hits you get in the different datasets.

>Q1. What would happen if instead of searching for Factor IX you search F9, which is the name of the gene for this coagulation factor?

Select ``Gene`` and locate the gene that codes for the human ``Factor IX``. Choose and scroll down and see what information you can find about this gene. 

>Q2. In what tissue is this gene the most expressed? (Look at total ``RNA from 20 human tissues``)

>Q3. How many orthologues genes can you find?

>Q4. How many different names (aliases) do you find for this gene?

>Q5. What conditions have been associated with this gene? 

Look under the header ``NCBI Reference Sequences (RefSeq)``

>Q6. How many different isoforms are there of this gene?

Choose isoform 1 and click on thus click the link ``NP_000124.1``

>Q7. How many amino acids are there in this isoform 1?

Click on ``Graphics``. Now you will see the features of the protein and not the gene!

>Q8. Why do you think one part of the protein is called ``heavy chain`` and the other ``light chain``?

## 3D structure database

Go back to the Gene report header ``NCBI Reference Sequences (RefSeq)``.
Follow the link to UniProtKB/Swiss-Prot ID ``P00740``. 
Scroll down and scan what information you can get here. 

Go to the header ``Structure``. 
You can see here for what parts of the protein that there are known 3D structures.

Look for the 3D structure with the entry ID ``1RFN``. Click on the image of the protein and view the slide show. 
You can also chose the ``3D Visualisation`` link to the right and play around with different views of the structure.

>Q9. For this structure you can find three bound ligands, which are they and to what chain do they bind?

>Q10. What are the weights of the two different chains?

## OMIM database

Information about diseases associated with this gene can be found at the OMIM (Mendelian Inheritance in Man (OMIM) database. 

Go back to the the Gene report and click ``OMIM`` under ``Related information``. 

Click on the entry ``300746 - Coagulation factor IX; F9``.

There is a lot of information related to this specific gene.

>Q11. Can you find the mode of inheritance for Hemophilia B?

Under ``Allelic Variants`` there is a list of mutations that are linked to disease. 
One of the allelic variants is called ``SEATTLE-2`` and causes severe hemophilia B.

>Q12. What is the difference between this variant and the normal gene? What is the effect on the protein with this change in the gene?

## Query retrieval

In this section you will try some queries with the NCBI search tool to understand the 
difference in the syntax as well as learn how to perform advanced searches to retrieve 
specific data. 

To begin with we will use the ``human MLH1 gene``, implicated in colon cancer, to illustrate some principles.

### Boolean operators

Go to the ``Nucleotide Database``, perform a search for the following terms and make note of the number of hits you get. 

| Term                      |  Counts   |
| ------------------------- | ---------:|
| MLH1 AND cancer AND human |           |
| MLH1 AND cancer OR human  |           |
| MLH1 AND (cancer OR human)|           |
| MLH1 AND cancer NOT human |           |

>Q13. Why do you get different number of hits? Draw a Venn diagram for each term that illustrate what is included in the different searches

Go back and search “MLH1 cancer human”. Did you get any hits? Can you figure out why? Try without the ``“ ”``. 

To the right you can see the ``Search details`` (i.e how the search engine interpreted your question 
in the form of a boolean expression). 
You can change the settings in this box and see how the counts change. 
Try to remove: ``OR human[All Fields]``, and add ``AND colon[All Fields]``

>Q14. How does the count change with these two settings?

### Advanced Search Builder

As you saw above you can be more specific and specify in what fields to search for a term.

Click on ``Advanced`` under the search box.

>Q15. How many records do you retrieve when searching for sequences where MLH1 is found in the title of the 
record and where the sequence is from the human organism.

>Q16. How many chimpanzee sequences that have the word ``mRNA`` in their titles are available?

>Q17. How many of the previous sequences are less than 100 nucleotides? Hint: Enter a range of 
``Sequence length`` where you specify a range in the format 1:100

>Q18. How many of the previous sequences are left if you filter away sequences described as ``partial``?

You might also be interested to filter out a list of genes that have been reported with a certain condition.

Go to ``Gene database`` and try to identify genes involved in ``Mitochondrial biogenesis`` in humans.

>Q19. How did you formulate the search question? Did you use ``“ ”``?

>Q20. How many genes did you find? 

Download the list of genes

>Q21. What caution should be made? What would you need to do to manually curate the list?

# UCSC Genome Browser

## The Browser

Go to the [UCSC](https://genome.ucsc.edu) Genome browser.  At the top of the page you see several links, choose ``Genome Browser``. Then make sure to set the genome assembly you want to use. Under Genomes choose Human hg19.
Type ``Factor IX`` in the search box. You will get a list of matching sequences. Follow the link  ``F9 (u004fas.1)``.

Click the box “default tracks”. Then check how you can configure the page according to your interest, scroll down and for now chose to set the following tracks:

 * Base Position -> dense
 * RefSeq_Genes -> full
 * OMIM Alleles -> full
 * Conservaton -> full
 * Encode Regulation -> show

Click on ``refresh`` 

The first thing you should notice is that there are 2 F9 records both for RefSeq and UCSC genes.
>Q22. Why is that? What is the difference?

If we look at the conservation track.
>Q23. What are the most conserved regions? What can you predict for regions that are strongly conserved across different organisms?

>Q24. Can you see any putative transcription factor binding site annotations from ENCODE?

You can click on the tracks to get more detailed information.

As you may remember OMIM provides us with variants that are involved in disease. Zoom in on the second exon.

>Q25. How many variants are annotated to be involved in disease in the second exon?

Zoom in on the smallest exon.

>Q26. What is the amino acid sequence of this exon?

A nice feature of this browser is that we can inspect the genomic environment. Zoom out to see other genes in the screen (you may zoom out 100x).

>Q27. What human gene is located "to the right" of Factor IX, and what strand is it on (plus or minus)? Is it the same strand as F9?

You can also use the browser to identify a specific sequence.
Below is a primer pair designed to amplify one exon from a human gene; 

 1) TCTCTCCAACTTTGCACTTTTC  Forward
 2) AAGGCTAAGGTCAGCCATGA Reverse

Try BLAT and In-Silico PCR under Tools in UCSC to find the location of the sequence. (Still use the Human assembly hg19) and answer the following questions:

>Q28. For both primers what is the start and end position in bps? (BLAT)

>Q29. Are the primers unique? and what strand do they bind? (BLAT)

>Q30. What is the number of the exon that is supposed to be amplified? (In-Silico PCR, click on link to get to browser)

>Q31. How many exons does the gene in question have?

>Q32. What is the name of the gene?

>Q33. On what chromosome is the gene situated?


## The Table Browser

UCSC also provides text-based access to the genome assemblies and annotation data stored in the Genome Browser.

Let's suppose we would like to get the sequences of all genes in chrX that are transcribed from the positive strand and that overlap with expression data.

Go to the Table Browser and make sure the following is selected, since we want human sequences from RefSeq:

 * clade: mammal
 * genome: human
 * assembly: Dec 2013
 * group: Genes and predictions
 * track: NCBI RefSeq 
 * table: RefSeq Curated
 
Now we need to filter the data, set the following:
 
 * positon: chrX
 * filter: create, set strand to +
 * intersection: create, then
    * group: expression
    * track: choose GTEx Gene
 
This will select genes only on the positive strand from the chrX and that has an overlap with some kind of expression data from GTEx
 
Finally set the output format as ``sequence``. Click on ``summary/statistics``. Here you can see how many records matched your criteria. 

>Q34. How many sequence items are you counting?

You can now download the data by clicking get output, for further studies/processing. But we will skip this.


## Visualization of your own data

If you have information obtained from your own experimental work you may upload it to the UCSC browser. If you for instance have located novel variants, or novel expressed transcripts it could be interesting to view their location in context of several information resources. Here is a very simple toy example of how to add a custom track to the browser.  

Go to the Genome Browser. Click on ``add custom tracks`` Make sure to select assembly hg19. Then paste the text below in the ``Paste URLs or data`` box and ``submit``::

browser position chr22:20100000-20100900
track name=coords description="Chromosome coordinates list" visibility=2, color=255,0,0,  
chr22 20100000 20100100  
chr22 20100500 20100600

In the resulting page all your custom tracks will be displayed. In this case, only the one we have created is shown. Click on ``go to genome browser`` to see you data. You should now see a new track with lines corresponding to the regions listed above in red.

>Q35. In this case what is the name of the gene overlapping with your custom tracks?

# Ensembl

## The Browser

Go to the [Ensembl](http://www.ensembl.org/index.html) genome browser and chose the human assembly ``GRCh38``.

For comparison we will look at the same gene as we have done previously F9 (``ENSG00000101981``)

Answer the following questions:

>Q36. How many transcripts were found for this gene?

>Q37. One of the transcripts is not protein coding. How many exons were found for this transcript?

>Q38. What is the length in bps of the protein coding transcripts?

Click on the link for the transcript ID in question.

>Q39. What is the location? (chromosome? bps? and strand?)

>Q40. How many residues do the translated proteins have?

Click at the ``Gene`` tab.

>Q41. How many orthologues does this gene have in Ensembl?  Was it the same in NCBI?

Ensembl has some nice features to highlight functional elements in the nucleotide or amino- acid sequence. 

Click on the ``Gene`` tab at the top of the page then on ``Sequence`` to the left and scroll down.

>Q42. What is the nucleotide sequence for exon no 2 (copy, paste)?

Now choose the transcript ``F9-001``, click on it and then ``Exons`` to the left. Scroll down and check how the sequence has now been annotated for instance known variants. 

>Q43. How many known stop gained variants can you find in exon 2?

Then click on ``Protein`` to the left. Scroll down.

>Q44. Can you locate the same amino acid sequence as we previously identified in UCSC for the smallest exon? (copy, paste)

## BioMart

Now let's do some data mining. We will identify what genes are found in the sheep, ``Ovis aries``, 
that are orthologues to human coding genes related to coagulation.

Go to [BioMart](http://www.ensembl.org/biomart/martview/5ac9b47cf3ebe667be370e92839a6277)

First, let's identify the human coding genes that are related to coagulation. Select the following:

 * Database : Ensembl Genes 102
 * Dataset : Human genes (GRCh38)
 
On your left click on ``Filters``. Select only protein coding genes: ``Gene -> Gene type -> protein_coding``. **Find the text by scrolling through the window**. 
And then under ``Gene Ontology`` select ``GO Term Name`` and type ``coagulation``, this will restrict
our genes to those that are somehow involved in the coagulation process.

Then we need to select what information we would like to display. On the left menu click on ``Attributes``, then select 
``Features -> External -> GO -> Go Term Definition``.

Click on ``Count``  at the top of the page.

>Q45. How many coding genes are involved in coagulation?

By clicking on the results you will see the list of genes, and we can corroborate that they are involved in coagulation
by reading the GO term definition.

Now, let's extract the sheep ortologues of these genes. Click on ``Filters -> MULTI SPECIES COMPARISONS -> Homologue filters -> Orthologous Sheep Genes``. **Find the text by scrolling through the window**. Then click ``Attributes -> Homologues -> ORTHOLOGUES [P-T]`` and select ``Sheep gene name, Sheep chromosome/scaffold name, Sheep chromosome/scaffold start (bp), Sheep chromosome/scaffold end (bp)`` and ``Sheep orthology confidence [0 low, 1 high]``. Count and Get the results.

>Q46. How many genes did you find that were orthologues?

***
### Home: [Bioinformatics 1 (SC00037)](https://github.com/bcfgothenburg/VT22/wiki/Bioinformatics-I)
***

_NCBI: Developed by Tore Samuelsson, Marcela Dávila, 2010. Modified by Marcela Dávila and Katarina Truvé, 2017_
_UCSC: Developed by Tore Samuelsson and Marcela Dávila, 2010_
_Ensembl: Developed by Katarina Truvé, 2017_
