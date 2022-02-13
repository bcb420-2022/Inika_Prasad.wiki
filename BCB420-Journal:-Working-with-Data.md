# 2. Choosing dataset 
About the knitr: :kable() function: [Info](https://bookdown.org/yihui/rmarkdown-cookbook/kable.html)

Funny problem: I'm only getting breast cancer datasets when doing a general search...

`sql <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",

             " gse.submission_date,",

             " gse.supplementary_file",

             "FROM",

             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",

             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",

             "WHERE",

             "  gse.submission_date > '2012-02-12' AND",


             "  gpl.organism LIKE '%Homo sapiens%' AND",

             "  gpl.technology LIKE '%high-throughput sequencing%' ",

             "  ORDER BY gse.submission_date DESC",sep=" ")

rs <- dbGetQuery(con,sql)
dim(rs)`
knitr::kable(rs[1:20,1:2], format = "markdown")

The R markdown file I have gives the appropriate data on a friend's computer. 



# 1. Getting started
**Objective:** Choose a dataset fulfilling the following criteria and read the paper/publication associated with the data: 
* with good coverage;
* not much older than ten years (quality!);
* with sufficient numbers of replicates;
* collected under interesting conditions;
* mapped to unique human gene identifiers.

Time estimated: 1.5 hours. Started 11th Feb, 15:20
Time taken XXX h

## Progress 
Task 1: Get Bioconductor and all packages running

**Error message:** `Do you want to install from sources the packages which need compilation?`

**Answer:** Probably not ([R Studio Community](https://community.rstudio.com/t/meaning-of-common-message-when-install-a-package-there-are-binary-versions-available-but-the-source-versions-are-later/2431))

**Error message:** `Error in getSQLiteFile() : could not find function "getSQLiteFile"`

**Answer:** Try library loading BiocManager and GEOmetadb. 
library(BiocManager) works well. library(GEOmetadb)gives 

`package or namespace load failed for ‘GEOquery’ in loadNamespace(i, c(lib.loc, .libPaths()), versionCheck = vI[[i]]):
 namespace ‘rlang’ 0.4.11 is already loaded, but >= 1.0.0 is required
Error: package ‘GEOquery’ could not be loaded`

**Restart everything**
What R version do I have? It's the first message on the console when you open 
Don't forget the load the BiocManager & GEOmetadb packages with library(BiocManager) 

**Error:** dbListTables gives character(0); not sure why. No error message.
**Answer:** Installed RSQLite package. 

**But now, a new problem appears**

**Command:** `geometadbfile <- getSQLiteFile()

**Error message:**
trying URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz'`

Content type 'binary/octet-stream' length 774275550 bytes (738.4 MB)

downloaded 151.9 MB

Error in download.file(url_geo, destfile = localfile, mode = "wb") : 
  download from 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz' failed
In addition: Warning messages:
1: In download.file(url_geo, destfile = localfile, mode = "wb") :
  downloaded length 159324985 != reported length 774275550
2: In download.file(url_geo, destfile = localfile, mode = "wb") :
  URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz': Timeout of 60 seconds was reached

Update: I can't figure out what's wrong right now so I'm going to do a software update on my Mac (macOS Monterey) and try again in a few hours.

## Conclusion & Outlook
The software update ran into issues so I did not pursue it. The code worked the next day, even though I did nothing different. Seems like sometimes waiting it out is the smartest idea. 

Next steps:

## Footnotes & References 
Material adapted from 