Bacnet allows to integrate microarray, tiling and RNA-Seq datasets. Once the correct ArrayExpress ftp link is provided in _**Bioconditions.txt**_, it will download all files part of the [MAGE-TAB](https://www.ebi.ac.uk/arrayexpress/help/magetab_spec.html) format (IDF, SDRF, ADF files) describing each differential expression experiment. At this point a human curation is usually needed to correctly name dataset and correct if necessary the different metadata information provided in the IDF.

All differential expression (log(Fold Change)) tables will be imported, and, if available, all absolute expression (log(Expression)) datasets. For RNASeq datasets, the user should also provide coverage file in WIG format.

Then, every dataset will be serialized in binary format to ease loading. Differential expression tables for all type of transcriptomic datasets will be normalized by centering and variance normalization as described in the [Listeriomics paper](https://msystems.asm.org/content/2/2/e00186-16). For each genome an expression table will be saved. These tables are the one then used by the expression atlas tool.


## Creation of transcriptomics datasets

Upon arriving at this panel you should have created the _Transcriptomes.txt_ transcriptomics table in the **BioConditions** panel.

The table lists all unique transcriptome present in this file. On the right side of the screen you can see the actual number of transcriptomes in the file as well as the different type of data present.

![Capture_d_écran__13_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/Transcriptomics.png)

Click on **Validate Transcriptomics database**. If some transcriptomes are still unvalidated (_Validated_ box unchecked) click on **Add unvalidated Transcriptomes to the database**. This step will take few minutes as it convert all transcriptomic files to appropriate binary files.

## Creation of transcriptome atlas

When all transcriptomes are added click on **Create Transcriptome atlas**. It creates files in the _StreamingData_ folder of your database (Eclipse console is giving you detailed pathway and files).


Now pursue on the [Proteomics](https://github.com/becavin-lab/bacnet/wiki/Add-Proteomics) panel.