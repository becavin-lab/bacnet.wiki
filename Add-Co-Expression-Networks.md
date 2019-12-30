If absolute (log value) transcriptomic datasets are available, you can create a co-expression network through Bacnet interface. Select the datasets which will be taken into account for each genome. Once selected the Pearson correlation between all genes and genome elements available will be calculated and saved in a table. By switching then to _bacnet.e4.rap_ you will be able to visualize the network of co-expression for each gene in a [d3.js](https://d3js.org/) graphical interface.

## Co-Expression Network creation

If the file _CoExpressionNetworks.txt_ is found with the path indicated on the right of the screen, the list of all the coexpression networks is presented in the table. 

Click on **Create co-expression Network table**. Networks will be created for genomes for which enough transcriptomes datasets are found (check the console to see for which genomes it was created). Validate them by clicking on **Validate co-expression networks**. Verify that the _Validated_ boxes are checked for each genome. If not click on **Add unvalidated co-expression networks**.

Your database is now organised and contains all necessary files. You can proceed with the [deployment](https://github.com/becavin-lab/bacnet/wiki/Deploy-multi-omics-website) of your website.
