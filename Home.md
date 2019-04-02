## Barcount: python script to search for barcodes in the reads & match to database. 

![Barcount_workflow](https://user-images.githubusercontent.com/30901433/55394027-4a05cd80-5536-11e9-8d7e-6e19f320cfc9.png)
### Fig 1. Workflow showing how barcount works.
To run barcount, a reference database and a read file is required **(1)**. 
The read in the sequence file is loaded using BioPython SeqIO module. The 
user has the ability to specify the read file format which will be passed 
onto the SeqIO’s.parse() function, the default is fastq. Next, barcount 
checks if the read-length is within the upper and lower limits set by the 
user (do not necessarily have to be used simultaneously). Next, the 
barcode is found by finding the constant regions surrounding the 
barcode (flanks). The user should take care to provide flanks which 
are long enough to not appear at random. The algorithm first looks for
 exact matches of the flank in the sequence, then allowing one mismatch, 
then one insertion and one deletion. If both flanks are found, the 
sequence between is extracted as the barcode and compared to the 
reference database. The next step in the pipeline checks if the 
database contains the exact barcode, in which case it is immediately 
assigned to the gene. If not, the Levenshtein distance of the extracted
 barcode to all database barcodes is computed. The best match is chosen
 and the corresponding gene is assigned if the matching distance is 
within the user-defined cut-off (again, care should be taken to a 
threshold appropriate for the length of the barcode and considering 
the distribution of distances within the database). If there is a 
tie between two database entries, no barcode is assigned. 
If the rmdup filter is set, a hash of the sequence is computed 
using the Bio.SeqUtils.CheckSum.seguid() function which is checked
 against a cache of previously seen hashes. Note, that this can 
increase the runtime of barcount significantly so it might be 
worth considering alternative tools for this step if needed. 
Finally, the UMIs are identified by position (please make sure 
to specify those as described in the readme, using Pythonic indexing).
 If two UMIs are present (--umiA_position and --umiB_position set),
 they are concatenated and checked against a cache of previously seen UMIs. 
The cache is specific to each database entry, which means the maximum 
signal per gene is at 4^length(UMI) and significant saturation will 
be seen below that. Please consider this danger when using short UMIs 
and or very large read files **(2)**.
The generated stats and count files are generated **(3)**. 




## BarSeqTools: R package to characterise the _S.pombe_ Bioneer V5.0 deletion collection.
![Characterisation](https://user-images.githubusercontent.com/30901433/55394012-440fec80-5536-11e9-84ab-dad147f9605e.png)
### Fig 2. Workflow showing how BarSeqTools is used to characterise the deletion collection.
The sequence files are merged together into one large R1 and R2 read fastq file **(1)**. MAGIC, an R-script integrated within BarSeqTools extracts reads' barcodes & adds them into the R1 header prior to aligning 
to the reference genome. This links the barcode sequence to the mapped genes **(2)**. Barcode extraction, an R-script also integrated with BarSeqTools removes barcode sequence from R1 header **(3)**. 
Barcode consensuses are created based on the barcode sequence similarity **(4)**. The generated barcode consensuses are compared to the original barcode sequences to select the best matched barcode 
consensus **(5)**. The strength of each unique gene-barcode pair is calculated based on the frequency pair occurrence (i.e. how many times does the gene-barcode pair occur) & the pair proportion, computed as the number of times each unique gene maps to a unique barcode & _vice versa_ **(6)**, **(7)**. 
The user defined cut-off for the gene-barcode pair frequency & proportion automatically generates the gene-barcode pairs that meet these thresholds **(8)**. The user can visualise the genes in the Browser, 
a BarSeqTools R-built package **(9)**. The characterised library comprises the automatic gene-barcode pairs selection & the gene-barcode pairs manually annotated using the Browser **(10)**.