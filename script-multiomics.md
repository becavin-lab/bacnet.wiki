In this tutorial, we will explazin how-to use BACNET architecture to make query-base multi-omics analysis.

We have added a test function which is ran when the BannerView is ran. 
Open ''bacnet.e4.rap.TestPart.java'' -> go to runTests() function, and add 
```
System.out.println("test run");
```

![script_multiomics](https://github.com/becavin-lab/bacnet/raw/master/wiki/script_bacnet.png)

When running "bacnet.e4.rap", you will see ''test run'' displayed in the console.

Here are a list of BACNET script to add in runTests() to browse ListeriomicsSample database.

(If you need help for BACNET API go on the [JavaDoc](https://becavin-lab.github.io/bacnet/))


* [How-to get List of genomes?](#List-of-genomes)
* [How-to get List of transcriptomes?](#List-of-transcriptomes)
* [How-to get List of proteomes?](#List-of-proteomes)
* [How-to get list of genes and ncRNA?](#Get-list-of-genes-and-ncRNA)
* [How-to search gene and print available information?](#Search-gene-and-print-available-information)
* [How-to get list of genes and ncRNA?](#Get-list-of-genes-and-ncRNA)

***



## List of genomes
```
ArrayList<String> genomes = Genome.getAvailableGenomes();
for(String genome : genomes) {
     System.out.println(genome);
}
```

Expected output with ListeriomicsSample
```
Listeria monocytogenes EGD-e
Listeria monocytogenes EGD
Listeria monocytogenes 10403S
```


## List of biological conditions
```
ArrayList<BioCondition> bioconditions = BioCondition.getAllBioConditions();
for(BioCondition biocond : bioconditions) {
    System.out.println(biocond.getName() +" "+ biocond.getGenomeName() +" "+ biocond.getTypeDataContained());
}
```

Expected output with ListeriomicsSample
```
BHI_2014_EGDe Listeria monocytogenes EGD-e [RNASeq]
CellWall_2004_EGDe Listeria monocytogenes EGD-e [Proteome]
EGD_WT Listeria monocytogenes EGD-e [GeneExpr, Tiling]
EGDe_280212 Listeria monocytogenes EGD-e [GeneExpr, Tiling]
EGDe_30C Listeria monocytogenes EGD-e [TSS]
EGDe_37C_RiboSeq Listeria monocytogenes EGD-e [RiboSeq]
EGDe_37C_TSS Listeria monocytogenes EGD-e [TSS]
EGDe_37C_TermSeq Listeria monocytogenes EGD-e [TermSeq]
Exoproteome_2010_EGDe Listeria monocytogenes EGD-e [Proteome]
Extracellular_BHI_2011_EGDe Listeria monocytogenes EGD-e [Proteome]
Extracellular_UGiessen_2010 Listeria monocytogenes EGD-e [ExpressionMatrix]
IFN_Intracellular_UGiessen_2010 Listeria monocytogenes EGD-e [ExpressionMatrix]
Intracellular_UGiessen_2010 Listeria monocytogenes EGD-e [ExpressionMatrix]
Macrophages_2014_EGDe Listeria monocytogenes EGD-e [RNASeq]
Stat_2009_EGDe Listeria monocytogenes EGD-e [Proteome]
prfA_Star Listeria monocytogenes EGD-e [GeneExpr, Tiling]
```

## List of transcriptomes
```
ArrayList<BioCondition> bioconditions = BioCondition.getAllBioConditions();
for(BioCondition biocond : bioconditions) {
    for(OmicsData omics : biocond.getTranscriptomesData()){
        System.out.println(biocond.getGenomeName() + " " + omics.getName());
    }
}
```

Expected output with ListeriomicsSample
```
Listeria monocytogenes EGD-e BHI_2014_EGDe_f
Listeria monocytogenes EGD-e BHI_2014_EGDe_r
Listeria monocytogenes EGD-e EGD_WT.ge
Listeria monocytogenes EGD-e EGD_WT.+.gr
Listeria monocytogenes EGD-e EGD_WT.-.gr
Listeria monocytogenes EGD-e EGDe_280212.ge
Listeria monocytogenes EGD-e EGDe_280212.+.gr
Listeria monocytogenes EGD-e EGDe_280212.-.gr
Listeria monocytogenes EGD-e EGDe_30C_f
Listeria monocytogenes EGD-e EGDe_30C_r
Listeria monocytogenes EGD-e EGDe_37C_RiboSeq_f
Listeria monocytogenes EGD-e EGDe_37C_RiboSeq_r
Listeria monocytogenes EGD-e EGDe_37C_TSS_f
Listeria monocytogenes EGD-e EGDe_37C_TSS_r
Listeria monocytogenes EGD-e EGDe_37C_TermSeq_f
Listeria monocytogenes EGD-e EGDe_37C_TermSeq_r
Listeria monocytogenes EGD-e Macrophages_2014_EGDe_f
Listeria monocytogenes EGD-e Macrophages_2014_EGDe_r
Listeria monocytogenes EGD-e prfA_Star.ge
Listeria monocytogenes EGD-e prfA_Star.+.gr
Listeria monocytogenes EGD-e prfA_Star.-.gr
```

## List of proteomes
```
ArrayList<BioCondition> bioconditions = BioCondition.getAllBioConditions();
for(BioCondition biocond : bioconditions) {
    for(OmicsData omics : biocond.getProteomicsData()){
        System.out.println(biocond.getGenomeName() + " " + omics.getName());
    }
}
```

Expected output with ListeriomicsSample
```
Listeria monocytogenes EGD-e CellWall_2004_EGDe
Listeria monocytogenes EGD-e Exoproteome_2010_EGDe
Listeria monocytogenes EGD-e Extracellular_BHI_2011_EGDe
Listeria monocytogenes EGD-e Stat_2009_EGDe
```

## Get list of genes and ncRNA
Search them in a genome (ex: Listeria monocytogenes EGD-e)
```
// get genome
String genomeName = Genome.EGDE_NAME;
System.out.println("Open: "+genomeName);
Genome genome = Genome.loadGenome(genomeName);
// get list of genes and print all
LinkedHashMap<String, Gene> genes = genome.getGenes();
for(String geneName : genes.keySet()) {
    Gene gene = genes.get(geneName);
    System.out.println(gene + " ("+gene.getGeneName()+")");
}
// get list of ncRNA
LinkedHashMap<String, NcRNA> ncrnas = genome.getNcRNAs();
for(String ncrnaName : ncrnas.keySet()) {
    NcRNA ncrna = ncrnas.get(ncrnaName);
    System.out.println(ncrna + " ("+ncrna.getGeneName()+")");
}
```

Expected output with ListeriomicsSample
```
Open: Listeria monocytogenes EGD-e
Load Listeria monocytogenes EGD-e
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1.fna
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1_genomic.fna
Number of chromosomes found 1
lmo0001	318	1673	1356	+ (dnaA)
lmo0002	1867	3012	1146	+ (dnaN)
lmo0003	3121	4464	1344	+ ()
lmo0004	4644	4865	222	+ ()
lmo0005	4869	5981	1113	+ (recF)
lmo0006	6030	7970	1941	+ (gyrB)
lmo0007	8065	10593	2529	+ (gyrA)
lmo0008	10728	12242	1515	+ ()
lmo0009	12258	12776	519	+ ()
lmo0010	12918	13886	969	+ ()
........
lmot01	82705	82777	73	+ ()
lmor01	237466	239020	1555	+ ()
lmor02	239265	242195	2931	+ ()
lmor03	242276	242385	110	+ ()
........
```

## Search gene and print available information
```
String geneName = "lmo0200";
String genomeName = Genome.EGDE_NAME;
Genome genome = Genome.loadGenome(genomeName);
// search gene
Gene gene = genome.getGeneFromName(geneName);
// print general information
System.out.println(gene + " " + gene.getInfo());
```

Expected output with ListeriomicsSample
```
Load Listeria monocytogenes EGD-e
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1.fna
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1_genomic.fna
Number of chromosomes found 1
lmo0200	203640	204353	714	- prfA, listeriolysin positive regulatory protein
```

## search gene and print its sequence (DNA and AA)
```
String geneName = "lmo0200";
String genomeName = Genome.EGDE_NAME;
Genome genome = Genome.loadGenome(genomeName);
// search gene
Gene gene = genome.getGeneFromName(geneName);
// print gene nucleotide sequence
System.out.println(gene.getSequence());
// print gene amino acid sequence
System.out.println(gene.getSequenceAA());
```

Expected output with ListeriomicsSample
```
Load Listeria monocytogenes EGD-e
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1.fna
/Users/christophebecavin/Documents/BACNET/ListeriomicsSample/Database/Genomes/Listeria monocytogenes EGD-e/GCF_000196035.1_ASM19603v1_genomic.fna
Number of chromosomes found 1
ATGAACGCTCAAGCAGAAGAATTCAAAAAATATTTAGAAACTAACGGGATAAAACCAAAACAATTTCATAAAAAAGAACTTATTTTTAACCAATGGGATCCACAAGAATATTGTATTTTTCTATATGATGGTATCACAAAGCTCACGAGTATTAGCGAGAACGGGACCATCATGAATTTACAATACTACAAAGGGGCTTTCGTTATAATGTCTGGCTTTATTGATACAGAAACATCGGTTGGCTATTATAATTTAGAAGTCATTAGCGAGCAGGCTACCGCATACGTTATCAAAATAAACGAACTAAAAGAACTACTGAGCAAAAATCTTACGCACTTTTTCTATGTTTTCCAAACCCTACAAAAACAAGTTTCATACAGTCTAGCTAAATTTAATGATTTTTCGATTAACGGGAAGCTTGGCTCTATTTGCGGTCAACTTTTAATCCTGACCTATGTGTATGGTAAAGAAACTCCTGATGGCATCAAGATTACACTGGATAATTTAACAATGCAGGAGTTAGGATATTCAAGTGGCATCGCACATAGCTCAGCTGTTAGCAGAATTATTTCCAAATTAAAGCAAGAGAAAGTTATCGTGTATAAAAATTCATGCTTTTATGTACAAAATCTTGATTATCTCAAAAGATATGCCCCTAAATTAGATGAATGGTTTTATTTAGCATGTCCTGCTACTTGGGGAAAATTAAATTAA
MNAQAEEFKKYLETNGIKPKQFHKKELIFNQWDPQEYCIFLYDGITKLTSISENGTIMNLQYYKGAFVIMSGFIDTETSVGYYNLEVISEQATAYVIKINELKELLSKNLTHFFYVFQTLQKQVSYSLAKFNDFSINGKLGSICGQLLILTYVYGKETPDGIKITLDNLTMQELGYSSGIAHSSAVSRIISKLKQEKVIVYKNSCFYVQNLDYLKRYAPKLDEWFYLACPATWGKLN
```

## search gene and print its sequence (DNA and AA)

```

Expected output with ListeriomicsSample
```


***
