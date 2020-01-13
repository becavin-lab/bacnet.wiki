The second _bacnet.e4.rap.setup_ panel helps you create a phylogenomics tree figure, using [JolyTree](https://research.pasteur.fr/fr/software/jolytree/), of the different genomes listed in **genomes.txt** file. This tree will be displayed in the final website and used to reorder genome list in the corrected phylogeny related order.

An homolog search tool is also available to complete the phylogenomics study. You can run an external script using BlastP search for comparison of all annotated proteins in all genomes. Then a Bacnet internal script will summarize Blast results and select best homolog hit for each protein in each genome. Thus, in your multiomics website, you will be able to display all homologs of a gene through all listed genomes in the gene visualization panel.


## Creation of the phylogenomic tree 
If you don't already have a _.svg_ phylogenomic tree in the **Annotation** folder of your database you need to create it. To do so click on **Run Phylogenomic tree creation**. Details on the next steps should be written in the console.
Install JolyTree either using _https://gitlab.pasteur.fr/GIPhy/JolyTree_ or directly use the one in _bacnet.e4.rap.setup_. 
To use it you will need to install some dependencies on your computer: **mash** (Ondov et al. 2016) version >= 1.0.2, **gawk** version >= 4.1.0, **FastME** (Lefort et al. 2015) version >= 2.1.5.1, **REQ** version >= 1.2.

### Installation of needed packages (Linux or MAC-OS)
To facilitate their installation go to _[anaconda.org](https://www.anaconda.org)_ website, search for the dependency name and use the command line given. 

### Installation of needed packages (Windows)
Some of the dependencies are not available on Windows. Therefore you will need to install _**Windows Subsystem Linux**_ to enable Linux packages to work.

1. On your Start Menu open _**turn Windows features on and off**_ and check the box _**Windows Subsystem for Linux (Beta)**_. Press OK then restart your computer.
2. Install your **WSL** desired distribution through the Windows Store (_e.g.: Ubuntu 16.04 LTS_), once it's downloaded open it. The completing of the installation once the distribution launched can take a few minutes.
3. Once it's completed you will be asked to choose a username and a password. 
4. To update the packages of your distribution (not automatically done on Windows) launch the commands _sudo apt update_ and _sudo apt upgrade_.
5. All the command needed for phylogeny will be launched through MobaXterm interface. _[Download](https://mobaxterm.mobatek.net/)_ it and open it. Make sure the _Xserver_ (top right corner) is launched. 
6. Launch a new WSL session: click on **Sessions > New Session**, on the window that opened click on **Shell** and select your WSL distribution for _Terminal Shell_ and click OK.
![Capture_d_écran__16_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/MobaXterm.png)
7. Install the different packages through this WSL session by launching the commands **"sudo apt install _packagename_"**.
8. To access the usual Windows drives through your WSL session you need to type **"cd /mtn/"** and they should be accessible.

### Next steps (for any OS)

1. Launch the creation of the tree using: **"JolyTree.sh -i D:\Programming\GitRepository\ListeriomicsSample\GenomeNCBI\Fasta/ -b PhylogenyGenomes"** and copy the results in _D:\Programming\GitRepository\ListeriomicsSample\Temp\__.

2. Next you need to install FigTree on your computer by going to _http://tree.bio.ed.ac.uk/software/figtree/_. Run FigTree and load the file _PhylogenyGenomes.nwk_ that you created with JolyTree.

3. To create your final phylogenomic tree select **Align Tip Labels** and **Trees>Transform branches>Proportional**, resize labels in **Tip Labels>Font Size** and resize FigTree to have a vertical image. Save the figure in _D:\Programming\GitRepository\ListeriomicsSample\Database\Annotation\PhylogenyGenomes.svg_ so that BACNET interface can access it.



(We have added 3 other genomes in ListeriomicsSample to be able to create the phylogenomicTree. remove them when creating your own database)

Once your phylogenomic tree is created and available you can order the genomes table. For this click on **Organize genome table with phylogenomic tree**.

![Capture_d_écran__16_](https://github.com/becavin-lab/bacnet/raw/master/wiki/figtree.PNG)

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



If everything went well you can now deploy _"bacnet.e4.rap"_ by running it on Eclipse. Go to _Genomics_ tool, you should obtain the list of genomes and the corresponding phylogenomic tree.

![Capture_d_écran__16_](https://github.com/becavin-lab/bacnet/raw/tutorial/wiki/phylogeno_highlight.PNG)


Now pursue on the [Biological Conditions](https://github.com/becavin-lab/bacnet/wiki/Add-Biological-conditions) panel.
