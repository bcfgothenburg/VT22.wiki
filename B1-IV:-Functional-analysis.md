_Course: VT21 Bioinformatics 1 (SC00037)_
<hr>

**The aim of this practical it to introduce you to databases and their corresponding web tools to perform functional analysis on a set of genes**

**1. String.*** A database of known and predicted protein-protein interactions

**2. The Gene ontology resource.*** The world’s largest source of information on the functions of genes

**3. DAVID Bioinformatics Resources.*** A knowledgebase with a set of functional annotation tools

**4. reactome.** An open-source, open access, manually curated and peer-reviewed pathway database

**5. Enrichr.** A suite of gene set enrichment analysis tools
***
<p align="center">

<img src="https://github.com/bcfgothenburg/VT22/blob/main/string.png" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/gorilla.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/panther.PNG" width="20%"><br>
<img src="https://github.com/bcfgothenburg/VT18/blob/master/reactome.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/david.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT22/blob/main/enrichr.png" width="20%">
</p>

***



Whenever we end up with lists of proteins or genes, we would like to investigate 
what are their functions and/or to which pathways they belong to, in other words do a functional analysis.

<!--The data set used in the proteomics analysis was from HeLa cell. The control group was grown in normal conditions, and a treatment group was grown in hypoxic conditions, that is with a limited amount of oxygen. Your task is to try different tools for analysis of functional consequences using the DE proteins you obtained in the excelsheet results2.xlsx from previous exercise <br><br>Write a report where you shortly describe your results. Incorporate relevant graphical representations and describe what tools you used to get the results. In your report you can choose to focus on the biological question. For instance try to answer why the experiment could be important. Does the result fit with what is expected? Any results that you think are especially interesting? If you want, you are welcome to use article references, that could give support to your ideas. If you prefer you can instead focus more on method than biology and write a report that describes some of the tools and make a comparison highlighting your view of advantages and disadvantages with respective tool.

>>Answers to marked questions with a 'Q', are for you to explore different tools, you do not need to include them in the report, but we encourage you to try all tools listed. For your report you are welcome to try other options.

## Investigate Protein Interaction
Sort your list in some different ways to answer the questions below:
> Q1. What is the accession ID of the most significant differentially expressed protein?

> Q2. What are the accession IDs of the most up- and down regulated proteins that are also significant? (fdr < 0.05)

Go to Uniprot https://www.uniprot.org/uniprot/. Search for you most downregulated protein.
> Q3. What is the full name of the protein? And what is its function?

Go to [HPRD ](http://www.hprd.org) - Query and enter the protein accession, search

> Q4. How many interactions does this protein have in HPRD?

Now go to [BioGRID](https://thebiogrid.org) and check the same protein here.

> Q5. How many interactions do you find for the two genes in BioGRID? 

> Q6. Why do you think there is a difference? 

Now look at [String](https://string-db.org). Note that here edges do not necessarily mean that proteins physically bind to each other. Note also that all interactions may not be shown. Go to settings and change max number of interactors to show to 50. You can check the color coding under legends to see what kind of interactions there are in the graph. 


In String you can also upload more than one protein at once. Try to up-load the 20 most significant genes.

>Q7. In settings tick only "databases" and "experiments" Do any of the proteins functionally interact? Click on the edge, what does it tell you?

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/gorilla.PNG" width="30%"></p>

***
## GO analysis assignment with GOrilla

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of proteins/genes. It can be used in two ways: a) upload two lists, your chosen significant set and a background or b) 
one single ranked list (ranked by adjusted p-value/fdr).

First start to upload a single list, that is your list with DE proteins sorted by fdr.
You should only have the Uniprot accession IDs in the list when you submit to Gorilla.
Tick Show output also in REViGO.
Focus for now only on the GO class process

> Q8. a)What is the most enriched GO term?
Click Visualize output in REViGO. Use default settings and start REViGO.
> b)What is the most enriched GO term in REViGO

Then try the ``two lists`` approach. First extract the genes from your list that are significant using the threshold padj < 0.05. 
Then divide the list in up-regulated and down-regulated proteins. 
Paste your extracted Uniprot accession IDs directly into the tool ``GOrilla`` as your target set.

As for the _background_ set, you can use the full set of proteins``.

> Q9. What are the most enriched GO terms now for up-regulated and down-regulated genes separately?
Give the answer for both GOrilla and REViGO



***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/panther.PNG" width="30%"></p>

***
## GO enrichment analysis with PANTHER

Panther is another tool that can be used to perform an overrepresentation analysis of GO terms.  [PANTHER](http://pantherdb.org/).
Note that in Panther you may upload a target set and your own background. You also have the option to use a Reference List that includes all genes from a whole genome as the background. 

Use your preferred set of significant proteins to explore:

* Statistical overrepresentation test
  * For now choose the Annotation Data Set: GO Biological process complete 
 
> Q10. Compare with your results from Gorilla
***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/reactome.PNG" width="30%"></p>

***

## Pathway analysis with REACTOME

Besides the function of the genes annotated as GO terms, proteins and genes can also be placed in pathways. Reactome is a pathway database that can be used for overrepresentation analysis.  [REACTOME](https://reactome.org) is a curated open source pathway database, that may show us a visualization of how molecules interact with each other.

Go to the ``Analyze Data`` page and paste your list of significant proteins. 
In the detail panel you will se a sorted list with the most enriched pathways at top. Click on one of them and see to the left how this pathway is placed in the hierarchy of pathways. Now click at the node representating the most enriched pathway in the pathway panel to get a more detailed picture. 

> Q11. Can you find which of your proteins are in the most enriched pathway?

> Q12. Take a picture for download that shows an illustration of your most enriched pathway. 




***

<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/david.PNG" width="30%"></p>

***
## Functional annotation with DAVID

[DAVID](https://david.ncifcrf.gov) is a Database for annotation, Visualization and Integrated Discovery. It provides a comprehensive set of functional annotation tools for any given gene list. you can identify enriched biological GO terms, visualize genes on BioCarta & KEGG pathway maps and convert gene identifiers from one type to another, among others.

Use your significant proteins and try the ``Functional Annotation``. Explore the different Annotation Summary Results.

Use DAVID default values and look at the ``Functional Annotation Clustering``.<br>
Click at Help and Manual.
> Q13. Can you find what information was used to make clusters?<br>
> Q14. Do you find similar enriched GO terms as with other tools?<br>
> Q15. Do you find any enriched KEGG pathways?<br>

-->

***
### Home: [Bioinformatics 1](https://github.com/bcfgothenburg/VT22/wiki/Bioinformatics-I)
***

_Developed by Katarina Truvé and Marcela Dávila, 2018. Modified by Marcela Dávila, 2022._