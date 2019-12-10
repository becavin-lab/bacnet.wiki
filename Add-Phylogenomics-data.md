This panel is dedicated to the creation of a phylogenomic tree and the determination of homologs.

## Creation of the phylogenomic tree
If you don't already have a _.svg_ phylogenomic tree in the **Annotation** folder of your database you need to create it. To do so click on **Run Phylogenomic tree creation**. Details on the next steps should be written in the console.

1. Install JolyTree either using _https://gitlab.pasteur.fr/GIPhy/JolyTree_ or directly use the one in _bacnet.e4.rap.setup_.
To use it you will need to install some dependencies on your computer: **mash** (Ondov et al. 2016) version >= 1.0.2, **gawk** version >= 4.1.0, **FastME** (Lefort et al. 2015) version >= 2.1.5.1, **REQ** version >= 1.2. To facilitate their installation go to _[anaconda.org](https://www.anaconda.org)_ website, search for the dependency name and use the command line given. 
_Note that some of the packages are not available for Windows installation._

2. Launch the creation of the tree using: **"JolyTree.sh -i D:\Programming\GitRepository\ListeriomicsSample\GenomeNCBI\Fasta/ -b PhylogenyGenomes"** and copy the results in _D:\Programming\GitRepository\ListeriomicsSample\Temp\__.

3. Next you need to install FigTree on your computer by going to _http://tree.bio.ed.ac.uk/software/figtree/_. Run it FigTree and load the file _PhylogenyGenomes.nwk_ that you created with JolyTree.

4. To create your final phylogenomic tree select **Align Tip Labels** and **Trees>Transform branches>Proportional**, resize labels in **Tip Labels>Font Size** and resize FigTree to have a vertical image. Save the figure in _D:\Programming\GitRepository\ListeriomicsSample\Database\Annotation\PhylogenyGenomes.svg_ so that BACNET interface can access it.

Once your phylogenomic tree is created and available you can order the genomes table. For this click on **Organize genome table with phylogenomic tree**.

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

Now pursue on the _**Comparisons**_ panel.
