Prior to any transcriptomic or proteomic integration, one has to create **bioconditions.txt** tab-delimited text file. This file referenced all biological conditions which will be integrated in the multiomic website. It can be either metadata information on transcriptomic datasets from [ArrayExpress](https://www.ebi.ac.uk/arrayexpress/) or proteomic datasets found on specific publication.

If the file **BioConditions.txt** is found with the path indicated on the right of the screen, the list of all the bioconditions is presented in a table. The indicated number of bioconditions in the database and the number of bioconditions in the table can differ if some conditions are present more than once.

Click on **Validate BioConditions database**.

The _validated_ box should be checked for every condition in the table. If it is not the case you need to click on **Add unvalidated Biological conditions to the database**.

![Capture_d_écran__10_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/BioConditions.png)

When all conditions are validated click on **Create Transcriptomics table** then on **Create Proteomics table**. The created tables can be found, as stated in the console, in respectively the _Transcriptomes_ and _Proteomes_ folders of your database.

Now pursue on the [Comparisons](https://github.com/becavin-lab/bacnet/wiki/Add-Comparisons) panel.