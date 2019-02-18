## ****S.pombe Bioneer Deletion Collection Characterisation****

The deletion collection was constructed and commercialised by Bioneer (http://www.bioneer.com/). 
The construction was PCR based whereby the gene of interest was replaced by a cassette (KAN) with two unique barcode sequences, uptag and dntag. Repetitive gaps were allowed flanking each barcode, hereby, referred to as G1-G4.

The characterisation libraries were prepared using custom-PCR primers such that one read contained the gDNA and one read contained the barcode (Fig. 1).

![characterisation_libraryprep](https://user-images.githubusercontent.com/30901433/52954826-0c345780-3383-11e9-8b3f-6cc73912c377.png)

**Fig. 1: Characterisation library preparation.**
The collection was grown in the required media, DNA was extracted and sheared (step 1). The sheared fragments were end-repaired and adaptor ligated (step 2). Custom-primers were added allowing amplification of the barcodes and of the gDNA fragments (step 3). Libraries were the pair-end sequenced with read 1 (R1) containing the barcode sequence and read 2 (R2) containing the gDNA region (step 4).


The characterisation of which barcode belongs to which gene was performed using a custom-built R package called BarSeqTools (Fig. 2).

![characterisationoverview](https://user-images.githubusercontent.com/30901433/52954732-ce373380-3382-11e9-9151-096f94b4e6a1.png)

**Fig. 2: Characterisation analysis overview.**
Briefly, the reads were manipulated to extract the barcodes from R1 whilst removing the index information from R1 and adding the extracted barcodes into the header. R2 reads were then filtered by the R1 header, thus linking the barcode with the gDNA (step 1). The gDNA were aligned to the reference genome and the reads genomic coordinates annotated to the genes (step 2). Custom utility functions created under BarSeqTools allowed to select for high-confidence gene-barcode pairs (step 3.) 