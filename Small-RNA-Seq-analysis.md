<img src="screen/logoRNAdetectorBlack.png" width="300" hight="200">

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
