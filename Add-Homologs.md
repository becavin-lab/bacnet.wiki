
## Determination of homologs
If a _HomologsStats.txt_ file is found by BACNET and it contains the information on the homologs for your database species you can skip this part.

Otherwise start by clicking on **Create Blast database for Homolog search**. It will automatically create a _Temp/BLASTDB_ folder, copy all genomes files and create a verification file. 

Click on **Create BlastP script**. As stated on the console you need to update the path of your **blast** bin folder and your data path on your computer. 
1. Open in Eclipse the page _bacnet.scripts > src > bacnet > scripts > database > HomologCreation.java_ and change the appropriate lines (**_PATH_BLAST_** for the correct OS). 
2. Update your data path (**_PATH_SCRIPT_**) to match the path given to you in BACNET console.

Check the following screenshot for the paths to change.

![Capture_d_écran__16_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/Homologs_1.png)

After applying those changes click again on **Create BlastP script**. Through command line launch the created BlastP scripts. All scripts are stored in _/GenomeNCBI/Temp/Threads/Commands/_.

To verify that BlastP scripts were run correctly click on **Check BlastP script**.

To create the homologs table click on **Create Homolog tables** and check in Eclipse console that no errors or unfound files were mentionned. If no problem appeared click on **Add Homologs information to Genomes** to finish adding the found homologs to your database.



If everything went well you can now deploy _"bacnet.e4.rap"_ by running it on Eclipse. Go to _Genes Information_ page on the _Home_ page. Select a gene, select _Homologs_ panel, you should see the 2 homologs of your protein in the other genomes.

![Capture_d_écran__17_](https://github.com/becavin-lab/bacnet/raw/master/wiki/homolog.PNG)

Now pursue on the [Biological Conditions](https://github.com/becavin-lab/bacnet/wiki/Add-Biological-conditions) panel.
