# Setting up and installing necessary software
* [JDK 18 installed for Mac](https://www.oracle.com/java/technologies/downloads/#jdk18-mac)
* Install GSEA: [GSEA v4.2.3 Mac App](http://www.gsea-msigdb.org/gsea/downloads.jsp)
* Cytoscape already installed 
* Cytoscape apps 
* * EnrichmentMap, version 3.3.4: Done 
* * Clustermaker2, version 2.2: Done 
* * WordCloud, version 3.1.4: Done
* * AutoAnnotate, version 1.3.5: Done

# Running the code 
* From Ruth Isserlin's _Example of running GSEA from R_ for Course BCB420H1S
* Plan:
1. Assign ranks to genes based on -log10(pvalue) * sign(logFC). Do I already have this ranked data?
2. Call Java jar in R 
3. Run GSEA and look at index file (time unknown) 
4. Download Bader lab geneset (.gmt) with HGNC symbols, GO Biological Processes and All Pwathways, and no Inferred from Electronic Annotation. 
5. Limit geneset size between 15 and 200 preliminarily. 

[Bader Lab dataset from April 01, 2022](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt)
 