If absolute (log value) transcriptomic datasets are available, you can create a co-expression network through Bacnet interface. Select the datasets which will be taken into account for each genome. Once selected the Pearson correlation between all genes and genome elements available will be calculated and saved in a table. By switching then to _bacnet.e4.rap_ you will be able to visualize the network of co-expression for each gene in a [d3.js](https://d3js.org/) graphical interface.

## Co-Expression Network creation

If the file _CoExpressionNetworks.txt_ is found with the path indicated on the right of the screen, the list of all the coexpression networks is presented in the table. 

![database](https://github.com/becavin-lab/bacnet/raw/master/wiki/coexpression.PNG)

Click on **Create co-expression Network table**, this will create _Database/Network/CoExpressionNetworks.txt_. this file give the listof genomes for which we have enought transcriptomics datasets to construt co-expression network. You should see now in _bacnet.e4.rap.setup_ the list of genome for which enough transcriptomes datasets are found (check the console to see for which genomes it was created). 

Validate co-expression networks by clicking on **Validate co-expression networks**. Verify that the _Validated_ boxes are checked for each genome. If not click on **Add unvalidated co-expression networks**. This will take few minutes as it will create all co-expression networks. It calculates pearson correlation, from all transcriptomic datasets, between all genes of a genome.


When everything is computed you can check the results in _bacnet.e4.rap_. Go in the _home_ page of the website and select _Co-Expression Network_. For each gene you can display the network of co-expressed elements.

![database](https://github.com/becavin-lab/bacnet/raw/master/wiki/coexpr_network.PNG)

Your database is now organised and contains all necessary files. You can proceed with the [deployment](https://github.com/becavin-lab/bacnet/wiki/Deploy-multi-omics-website) of your website.
