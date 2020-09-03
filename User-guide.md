<img src="screen/logoRNAdetectorBlack.png" width="300" hight="200">

# RNAdetector user guide
RNAdetector allows users to perform several RNA-Seq data analysis by using our intuitive GUI. Users can select from the dashboard:

- **Small RNA-Seq analysis** for the analysis of small RNA-Seq data. It can be used for identification and quantification of small ncRNAs such as ***miRNAs***, ***piRNAs***, ***tRFs***, and ***tsRNAs***.
- **RNA-Seq analysis** for the analysis of standard RNA-Seq data. It can be used for the identification and quantification of RNA species longer than 200 nt such as ***mRNAs***, ***lncRNAs***, and ***tUCR***.
- **Circular RNA analysis** for identification and quantification of ***circRNAs***.

Once one of the abovementioned analysis is performed, it is possible to execute downstream analysis such as:

- **Differential expression analysis** to compare the difference in the expression profile of such RNA molecules between case vs control samples
- **Pathway analysis** to execute a  miRNA-sensitive topological pathway analysis on the results obtained by the differential expression analysis. However, only the differentially expressed ***mRNAs*** and ***miRNAs*** can be analyzed.

## Add reference genomes \ transcriptomes and annotation files
### Download reference genomes and\or transcriptomes with their relative annotation files from the remote repository
Before proceeding with the analysis, users have to download reference indexed genomes and transcriptomes available in our remote repository or upload additional ones from users' computers by using the **Reference Sequences** section available from our dashboard and following step-by-step the indication showed on the user interface (read the next paragraph). To download reference indexed genomes and\or transcriptomes from our remote repository click on the icon ***Install from repository*** that appears after few seconds in the upper right section of the user interface and follow the step-by-step procedure detailed in the user interface (see the example figures below).

<img src="screen/refSeq_1.png" width="600" hight="400" hspace="120">
<img src="screen/refSeq_2.png" width="600" hight="400" hspace="120">
<img src="screen/refSeq_3.png" width="600" hight="400" hspace="120">

### Upload additional reference genomes \ transcriptomes
If users want to analyze additional species, they can do it by uploading their genomes \ transcriptomes in FASTA format. Additional FASTA genomes \ transcriptome can be uploaded from the **Reference Sequences** section of our dashboard by clicking the icon ***Add*** in the upper right section of the user interface and follow the step-by-step procedure detailed in the user interface (see the example figures below).
1. **Choose a name**. Write the name of the reference organism. It must contain only letters, numbers, and dashes.

<img src="screen/add_ref_1.png" width="600" hight="400" hspace="120">

2. **Select aligners**. Choose which alignment tool will be used for these sequences (users can select more than one). Based on the selected algorithms, the appropriate indexed methods will be used.

<img src="screen/add_ref_2.png" width="600" hight="400" hspace="120">

3. **Select a file**. Upload the genome \ transcriptome sequence in FASTA format and click ***Save*** to start the upload and index process.

<img src="screen/add_ref_3.png" width="600" hight="400" hspace="120">

### Upload additional annotation files
If users want to analyze additional ncRNAs classes or mRNAs of additional species (read the previous paragraph to see how to analyze additional species), they can do it by uploading their genomic coordinates in GTF or BED format. Additional *GTF* or *BED* genome annotation files can be uploaded from the **Annotations** section of our dashboard by clicking the icon ***Add*** in the upper right section of the user interface and follow the step-by-step procedure detailed in the user interface (see the example figures below).

<img src="screen/annotations.png" width="600" hight="400" hspace="120">

1. **Choose a name**. Write a name for the new annotation file. It must contain only letters, numbers, and dashes.

<img src="screen/add_ann_1.png" width="600" hight="400" hspace="120">

2. **Select a type**. Select the type of the annotation file (GTF or BED).

<img src="screen/add_ann_2.png" width="600" hight="400" hspace="120">

3. **Select a file**. Upload the annotation file and click ***Save*** to start the upload process.

<img src="screen/add_ann_3.png" width="600" hight="400" hspace="120">

## Small RNA-Seq analysis
To start the analysis, click **Run Analysis** on the dashboard and then **SmallRNA-seq Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. Four steps are required
1. **Choose type**. Here users have to indicate the *sample Code*, the *Analysis Name*, the *Input Type* (FASTQ, BAM, SAM), *sequencing strategy* (paired-end or single-end), and the *Number of threads* to be used for the analysis. *Sample code* is used for further analyses such as the Differential Expression Analysis. Specifically, it identifies the sample during the analysis, therefore, it should be a string without any spaces (only letters, numbers, and dashes). Click **Next** to proceed with the next step.

<img src="screen/smallRNAseq_1.png" width="600" hight="400" hspace="120">

2. **Set pipeline preferences**. Accordingly with the type of the input files, here users can choose which steps will be included in the analysis such as *trimming*, *BAM/SAM to FASTQ conversion*, *alignment*, and *quantification*. If trimming is enabled, it is possible to indicate the minimum PHRED quality and the minimum reads length for the reads quality filtering. For the alignment step, users can choose among ***Salmon***, ***TopHat***, and ***HISAT 2***, while for the quantification ***Feature Counts***, ***HT-seq***, and ***Salmon*** are available. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/smallRNAseq_4.png" width="600" hight="400" hspace="120">

3. **Select references**. If ***TopHat*** or ***HISAT 2*** have been selected for the alignment, at this step users have to select the reference indexed genome and genome annotation file while if ***Salmon*** has been selected, the reference indexed transcriptome must be selected. Reference indexed genomes and transcriptomes can be downloaded from our repository or new ones can be uploaded by using the **Reference Sequences** section available from our dashboard and following the step-by-step procedure detailed in the user interface (read the paragraph *Add reference sequences* of this user guide). Moreover, additional genome annotation files (GTF, BED) can also be uploaded by using the **Annotation** section available on our dashboard and following the step-by-step procedure detailed in the user interface (read the paragraph *Add reference sequences* of this user guide). Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/smallRNAseq_7.png" width="600" hight="400" hspace="120">

4. **Upload file**. Here users can add samples to the analysis and upload their files. It is possible to upload samples or by clicking ***add sample*** icon or by drag-and-drop from your local folder. For each sample, users will be also able to input a custom *Sample Code*. If users are uploading multiple samples for a batch analysis, they can also upload a sample description file (in TSV format) that can be used for the differential expression analysis (an example of a sample description file is shown in the figure below). Once the samples have been uploaded, click on the **Start Analysis** button to start the analysis.

<img src="screen/sample_info.png" width="400" hight="200" hspace="220">
<img src="screen/smallRNAseq_9.png" width="600" hight="400" hspace="120">

## RNA-Seq analysis
To start the analysis, click **Run Analysis** on the dashboard and then **RNA-seq Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. Four steps are required
1. **Choose type**. Here users have to indicate the *sample Code*, the *Analysis Name*, the *Input Type* (FASTQ, BAM, SAM), *sequencing strategy* (paired-end or single-end), and the *Number of threads* to be used for the analysis. *Sample code* is used for further analyses such as the Differential Expression Analysis. Specifically, It identifies the sample during the analysis, therefore, it should be a string without any spaces (only letters, numbers, and dashes). Click **Next** to proceed with the next step.

<img src="screen/RNAseq_1.png" width="600" hight="400" hspace="120">

2. **Set pipeline preferences**. Accordingly with the type of the input files, here users can choose which steps will be included in the analysis such as *trimming*, *BAM/SAM to FASTQ conversion*, *alignment*, and *quantification*. If trimming is enabled, it is possible to indicate the minimum PHRED quality and the minimum reads length for the reads quality filtering. For the alignment step users can choose among ***Salmon***, ***TopHat***, and ***HISAT 2***, while for the quantification ***Feature Counts***, ***HT-seq***, and ***Salmon*** are available. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/RNAseq_4.png" width="600" hight="400" hspace="120">

3. **Select references**. If ***TopHat*** or ***HISAT 2*** have been selected for the alignment, at this step users have to select the reference indexed genome and genome annotation file while if ***Salmon*** has been selected, the reference indexed transcriptome must be selected. Reference indexed genomes and transcriptomes can be downloaded from our repository or new ones can be uploaded by using the **Reference Sequences** section available from our dashboard and following the step-by-step procedure detailed in the user interface (read the paragraph *Add reference sequences* of this user guide). Moreover, additional genome annotation files (GTF, BED) can also be uploaded by using the **Annotation** section available on our dashboard and following the step-by-step procedure detailed in the user interface (read the paragraph *Add reference sequences* of this user guide).Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/RNAseq_7.png" width="600" hight="400" hspace="120">

4. **Upload file**. Here users can add samples to the analysis and upload their files. It is possible to upload samples or by clicking ***add sample*** icon or by drag-and-drop from your local folder. For each sample, users will be also able to input a custom *Sample Code*. If users are uploading multiple samples for a batch analysis, they can also upload a sample description file (in TSV format) that can be used for the differential expression analysis (an example of a sample description file is shown in the figure below). Once the samples have been uploaded, click on the **Start Analysis** button to start the analysis.

<img src="screen/sample_info.png" width="400" hight="200" hspace="220">
<img src="screen/RNAseq_8.png" width="600" hight="400" hspace="120">

## Circular RNA analysis
To start the analysis, click **Run Analysis** on the dashboard and then **CircRNA Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. Four steps are required
1. **Choose type**. Here users have to indicate the *sample Code*, the *Analysis Name*, the *Input Type* (FASTQ, BAM, SAM), and *sequencing strategy* (paired-end or single-end). *Sample code* is used for further analyses such as the Differential Expression Analysis. It identifies the sample during the analysis, therefore, it should be a string without any spaces (only letters, numbers, and dashes). Click **Next** to proceed with the next step.

<img src="screen/circSeq_1.png" width="600" hight="400" hspace="120">

2. **Set pipeline preferences**. Accordingly with the type of the input files, here users can choose which steps will be included in the analysis such as *trimming*, *BAM/SAM to FASTQ conversion*, which version of ***Ciri*** should be used for the identification and quantification of circRNAs, and the *Number of threads* to be used for the analysis. If trimming is enabled, it is also possible to indicate the minimum PHRED quality and the minimum reads length for the reads quality filtering. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/circSeq_2.png" width="600" hight="400" hspace="120">

3. **Select references**. Here users have to select the *reference indexed genome*, the *genome annotation file* (for circRNAs analysis the genomic annotation of coding-protein genes must be selected), and the BED file with the *Back-Spliced Junction Annotation* to be used for the analysis. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/circSeq_6.png" width="600" hight="400" hspace="120">

4. **Upload file**. Here users can add samples to the analysis and upload their files. It is possible to upload samples or by clicking ***add sample*** icon or by drag-and-drop from your local folder. For each sample, users will be also able to input a custom *Sample Code*. If users are uploading multiple samples for a batch analysis, they can also upload a sample description file (in TSV format) that can be used for the differential expression analysis (an example of a sample description file is shown in the figure below). Once the samples have been uploaded, click on the **Start Analysis** button to start the analysis.

<img src="screen/sample_info.png" width="400" hight="200" hspace="220">
<img src="screen/circSeq_7.png" width="600" hight="400" hspace="120">

## Sample group
Once that one of the above-mentioned analysis is completed, if it was executed on multiple samples, a ***sample group*** of those samples will be automatically created. A sample group includes all the samples analyzed for that project and contains all the samples' information which is essential for the further analyses implemented in **RNAdetector** such as the *differential expression analysis* and *pathway analysis* (read the sections below).

However, if users want to analyze only a subgroup of a previously created sample group or merge more sample groups in a single sample group it is possible by using the ***New Samples Group*** function available from our dashboard. To create a new sample group three steps are required
1. **Choose name and type**. Here users can write the *group code*, the *group name*, and select the *samples type* (Long RNAs, Small RNAs, or Circ RNAs). If users wish to create a new annotation for the samples, you have to select the *De Novo Annotation* option. This option will create a novel sample annotation using the provided description files (in TSV format). The sample code is used for further analysis and it identifies the samples during the analysis. Therefore, it must be a string without any spaces (only letters, numbers, and dashes). Click **Next** to proceed with the next step.

2. **Select analysis**. Here users can choose which samples will be included in this new sample group. It is possible to add not only a single sample but also other previously created sample groups and merge them in a new single sample group. If you select another sample group, all its samples and annotations will be included (annotations are ignored if *De Nove Annotation* was selected in the previous step). Click **Next** to proceed with the next step.

3. **Upload files**. Finally, here users can upload an optional sample description table (in TSV format) that can be used for sample annotation and differential expression analysis. In the end, click on the **Save** button to proceed with the creation of a new sample group.

## Differential expression analysis
To start the analysis, click **Run Analysis** on the dashboard and then **New DEGs Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. For the differential expression analysis, six steps are required.
1. **Choose name and type**. Here users can write the identification code of the samples, the name of the analysis, and select the previously generated sample group (read the previous section). Click **Next** to proceed with the next step.

2. **Select Variables and Contrasts**. Here users can choose which variables will be used to define the contrasts. After selecting the variables, you will be able to add one or more contrasts and defining case and control samples. Click **Next** to proceed with the next step.

3. **Common Parameters**. Here users can select several parameters which are essential for the analysis such as the p-value threshold, the Log offset, when the filtering should be applied, which method should be used for the p-values adjustment, which method should be used for the calculation of the meta-analysis p-value, which format should be used to export the final figures and the number of threads that have to be used for the analysis. Once everything has been selected, click **Next** to proceed with the next step.

4. **Normalization Parameters**. Here users can select the normalization method (DESeq2 or edgeR) and its parameters accordingly with user preferences. Once everything has been selected, click **Next** to proceed with the next step.

5. **Filtering Parameters**. Here users can choose if use several filtering criteria for the selection of transcripts to be considered for the differential expression analysis. Users can choose to filter transcripts according to their length, the average number of mapped reads, overall expression, and the prevalence of that transcript across the samples by indicating the percentage of samples which have to express it and its threshold number of mapped reads in order to be considered expressed. After that all the filtering criteria for the transcript selection have been selected, click **Next** to proceed with the next step.

6. **Statistics Parameters**. Here users can choose among several statistical methods (LIMMA, DESeq2, and edgeR) and their parameters to be used for the differential expression analysis. After entering all the parameters, you can start the analysis by clicking on the **Start Analysis** button.

## Pathway analysis
After that, the differential expression analysis is completed (read the previous section), it is also possible to perform pathway analysis. It is important to clarify that pathway analysis can only be performed on *mRNAs* and\or *miRNAs* which have been found differentially expressed by the previous analysis. To start the pathway analysis, click **Run Analysis** on the dashboard and then **New Pathway Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. For pathway analysis, three steps are required.
1. **Choose name and type**. Here users can write the *sample code*, the *analysis name*, and selected the differential expression analysis results to be used for the pathway analysis. Click **Next** to proceed with the next step.

2. **DEGs Analysis Parameters**. Here users can choose the criteria for the selection of the differentially expressed transcripts (mRNAs and\or miRNAs) to be used for the pathway analysis by writing the p-value cutoff and the Log-Fold change threshold. Click **Next** to proceed with the next step.

3. **Pathway Analysis Parameters**. Here users can choose the organism to be used for the pathway analysis and the p-values threshold for the selection of the statistically significant perturbated pathways. After entering all the parameters, you can start the analysis by clicking on the **Start Analysis** button.

## Final results
All the running analyses and, in the end, their results are shown in the ***Jobs*** section that is available from our dashboard. In the Jobs section, it is possible to monitor the progress of all the analysis and get their final results. Specifically, besides each analysis, there are several icons that give the opportunity to see the logs of the analysis, see the final report with several figures and tables, save the final report, or manually get the final results from their folders.