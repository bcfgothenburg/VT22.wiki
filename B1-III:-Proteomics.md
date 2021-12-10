_Course: VT22 Bioinformatics 1 (SC00037)_
<hr>

**The aim of this practical is to get familiar with some statistical and bioinformatics methods to analyze QMS data, such as clustering, statistical significance among two groups and graphical representation.**


***
<p  align="center"><img src="https://github.com/bcfgothenburg/VT22/blob/main/prot_heatmap.png" width="30%"></p>

***

## The Data

Start by downloading the data by clicking [here](https://github.com/bcfgothenburg/VT21/blob/main/expression_data.xlsx?raw=true).

Your input data should look similar to: 

![proteomics.png](http://bio.biomedicine.gu.se/~marcela/courses/2016/proteomics/_images/proteomics.png)

>Make a note of the number of columns and rows (excluding the header)

## Data preprocessing

Let's read the data into ``R`` so we can process it.

Start ``RStudio``. 

Select the directory where you have stored your data in th menu: ``Session -> Set working directory -> Choose Directory``  and point where you have your text file stored.

Load the `tidyverse`, `readxl` and `writexl` packages

```{r eval=FALSE}
library(tidyverse)
library(readxl)
library(writexl)
```

If you do not have the packages pre-installed you can install them using `install.packages("PACKAGENAME")` where PACKAGENAME is replaced with the package you want to install. Do not forget to load the packages using the commands above.

The next command, will read the data into a variable that we can then manipulate and analyze:

```r
mydata <- read_xlsx("expression_data.xlsx")
```

The ``head`` command below will let you see the first columns of your variables, quite handy if you want to know what is stored in the different variables:
	

```r
head(mydata)
```

The  ``tail`` command will show you the last lines of your variables:


```r
tail(mydata)
```
	
To check how many values (or proteins we have):


```r
nrow(mydata)
```

It is common that in some experiments, we would have proteins without expression values, it is then necessary to remove those ``NA`` values. We can remove them with the ``drop_na`` function:


```r
mydata <- mydata %>% drop_na
```
  
>Q1. Did you have any NA values? Hint: use ``nrow(mydata)``

Now let's select data columns that contain the protein expression values: 

```r
exprdata <- mydata %>% select(Control_1:Hypoxia_3)
head(exprdata)
```

We need to check that the data is normally distributed. Sometimes the data is skewed to the right. Check if the distribution skewed to the right


```r
hist(unlist(exprdata))
```
 
If the data is skewed to the right it is a good idea to log-transform to get closer to a normal distribution as the T-test assumes data is normally distributed. The histogram below is an example of rightly skewed data:

<p align="center">
  <img src="http://bolt.mph.ufl.edu/files/2012/07/images-mod1-histogram5.gif">
</p>

Save the plots by clicking on ``File -> Save as -> Image`` in R.

>Q2. Do you need to log-transform?

If you need to log-transform use the function ``log2``:

```r
exprdata_log <- log2(exprdata)
hist(unlist(exprdata_log))
```


## Principal Component Analysis (PCA)

Now that the data is pre-processed, let's calculate the principal component among the samples. 
PCA is a mathematical procedure which reveals the internal structure of the data, in other words, it explains the variance in the data. 

Since we have the data per protein, and we want to check the difference per sample and not per gene (at least not yet), we need to transpose the data (changing the columns to rows):


```r
exprdata_log_t <- t(exprdata_log)
head(exprdata_log_t[,1:5])
```
 
We then save the PCA calculation:


```r
pc <- prcomp(exprdata_log_t, center=TRUE, scale=TRUE)
```
``center`` indicates whether the variables should be shifted to be zero centered and ``scale`` indicates whether the variables should be scaled to have unit variance.

By plotting it, we can identify which PC's are the ones that explain the variability of most of the data:


```r
plot(pc)
```
 
>Q3. Which PC's would be important to have a look at?

Now, let's visualize the PCA for the samples:


```r
pc_comp <- pc$x
plot(pc_comp[1:6,1], pc_comp[1:6,2], col=rep(c(1, 2), each=3), xlab="PC1", ylab="PC2", pch=16)
text(pc_comp[1:3,1], pc_comp[1:3,2], colnames(exprdata_log)[1:3], col=1, pos=4)
text(pc_comp[4:6,1], pc_comp[4:6,2], colnames(exprdata_log)[4:6], col=2, pos=2)
```

``col`` sets the color, while ``xlab`` and ``ylab`` sets the labels for the *x* and *y* axis. The ``pos`` argument specifies the position of the text relative to the points.

The ggplot2 way is:

```r
as.data.frame(pc_comp) %>% 
  mutate(Group = str_remove(colnames(exprdata), "_.")) %>%   # create group variable
  ggplot(aes(PC1, PC2, color=Group, label=row.names(.))) +   # plot PC1 and PC2
  geom_point() +                                             # add points
  geom_text(size=3, nudge_y = 2) +                           # add text and adjust relative to the points
  xlim(c(-50,50)) +                                          # set limits for x-axis
  theme_classic()                                            # set a classic theme
```
 	
>Q4. What can you conclude from this plot?


## Fold change

Fold changes are commonly used in the biological sciences as a mechanism for comparing the relative size of two measurements. 

As a first step, we need to merge our biological replicates, so let's calculate the mean, for both the "plus-oxygen" and the "minus-oxygen", using the ``mean`` function:


```r
head(apply(exprdata[,1:3], 1, mean))
```

Now, we will use ``cbind`` to add the results (in this case the calculated means) as 2 extra columns at the end of our data matrix:


```r
exprdata_out <- cbind(Accession=mydata$Accession,
                     exprdata, 
                     mean_Control = apply(exprdata[,1:3], 1, mean), 
                     mean_Hypoxia = apply(exprdata[,4:6], 1, mean))
head(exprdata_out)
```
  
Now let's compute the log2-fold change:


```r
exprdata_out <- exprdata_out %>% mutate(log2FC = log2(mean_Hypoxia/mean_Control))
```
	
For this example we are going to filter the data with log2-fold changes of ``+/-1``, but in principal you can use any threshold:


```r
exprdata_out %>% filter(log2FC > 1)
exprdata_out %>% filter(log2FC < -1)
```

Make a note of these proteins. 


## Calculating statistical significance

Now that we have identified differentially expressed candidates, it is necessary to determine if these changes are statistically significant, or not.
Let's use the ``t.test`` function:


```r
t.test(exprdata_log[1,1:3], exprdata_log[1,4:6])
```

>Q5. What is the p-value of this test? Is it significant?

``apply`` and ``cbind`` will help us again, to calculate the p-values for every protein:
	

```r
exprdata_out <- cbind(exprdata_out, 
                      pvalue = apply(exprdata_log, 1, function(x) {t.test(x[1:3], x[4:6])$p.value}))
head(exprdata_out)
```

When we are testing for potential differences between datasets, the incidence of false positives (in this case, peptides that are falsely called differentially expressed when they are not) will increase when we increase the amount of tests performed. It is therefore necessary to perform a multiple testing correction, which will adjust the individual p-value for each peptide while keeping the overall error rate (or false positive rate).

The ``p.adjust`` function harbours several methods to correct our pvalues. In this case we will use the Benjamini and Hochberg test, which deals with the false discover rate (FDR): the expected proportion of false discoveries amongst the rejected null hypotheses:


```r
exprdata_out <- cbind(exprdata_out, fdr = p.adjust(exprdata_out$pvalue, method="BH"))
head(exprdata_out)
```

>Q6. Are the protein candidates you identified before, statistically significant? Hint: use ``exprdata_out[abs(exprdata_out$log2FC)>1, ]`` to display the proteins and look at the fdr-values.

To count the number of statistically significant changes, we can:


```r
sum(exprdata_out$pvalue < 0.05)
sum(exprdata_out$fdr < 0.05)
```

>Q7. Why are there less statistically significant changes when we filter our data based on FDR?

Save the results in an excel file

```r
write_xlsx(exprdata_out, "results.xlsx")
```
	
## Graphical representation of the data

It is always nice to have a graphical representation of the data. In this case we will create heatmaps, where the individual values will be represented as colors.

First, we need to create a matrix with the data:
 

```r
heatdata <- as.matrix(exprdata_log)
```

And then the heatmap:


```r
heatmap(heatdata, Colv=NA, margins = c(7,5))
```

``Colv`` sets if we want to create a column dendrogram while ``margins`` sets a space between the text and the outer margin.
	
Now let's create another heatmap where we use only those peptides with a ``fdr <= 0.05``:
	

```r
set <- exprdata_log[exprdata_out$fdr < 0.05, ]
heatdata2 <- as.matrix(set)
heatmap(heatdata2, Colv=NA, margins = c(7,5))
```

>Q8. What can you say about the distribution of number of significantly up-regulated and down-regulated proteins from this plot?

You can save the plots by clicking on ``Export -> Save as Image``.


***


### Home: [Bioinformatics 1](https://github.com/bcfgothenburg/VT22/wiki/Bioinformatics-I)
***

_Developed by Arvid Sondén and Marcela Dávila, 2016_.
_Modified by Jari Martikainen, 2021._
