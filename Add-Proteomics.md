Proteomics processed datasets are usually provided in supplementary information of scientific papers. For that reason, no automatic downloading system is provided by Bacnet. The user has to download and format each proteomic expression dataset as tab-delimited expression tables. All datasets will be then integrated into the proteomic expression atlas tables, one for each genome.

## Proteomic datasets creation

Upon arriving at this panel you should have created the _Proteomes.txt_ proteomics table in the BioConditions panel.

The table lists all proteomes present in this file. 

![Capture_d_écran__14_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/Proteomics.png)

Click on **Validate Proteomics database**. If some proteomes are still unvalidated (_Validated_ box unchecked) click on **Add unvalidated Proteomes to the database**. This step will take few minutes as it convert all proteomic files to appropriate binary files.

## Proteome atlas creation

When all proteomes are added click on **Create Proteome atlas**. It creates files in the _Proteomes_ folder of your database (Eclipse console is giving you detailed pathway and files).

Now pursue on the [Co Expression Network](https://github.com/becavin-lab/bacnet/wiki/Add-Co-Expression-Networks) panel.