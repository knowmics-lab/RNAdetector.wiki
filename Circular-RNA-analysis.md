<img src="screen/logoRNAdetectorBlack.png" width="300" hight="200">

## Circular RNA analysis
To start the analysis, click **Run Analysis** on the dashboard and then **CircRNA Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. Four steps are required:
1. **Choose type**. Here users have to indicate the *sample Code*, the *Analysis Name*, the *Input Type* (FASTQ, BAM, SAM), and *sequencing strategy* (paired-end or single-end). *Sample code* will be used for further analyses such as the Differential Expression Analysis. It identifies the sample during the analysis, therefore, it should be a string without any spaces (only letters, numbers, and dashes). Click **Next** to proceed with the next step.

<img src="screen/circSeq_1.png" width="800" hight="600" hspace="50">

2. **Set pipeline preferences**. Accordingly with the type of the input files, here users can choose which steps will be included in the analysis such as *trimming*, *BAM/SAM to FASTQ conversion*, which version of ***Ciri*** should be used for the identification and quantification of circRNAs, and the *Number of threads* to be used for the analysis. If trimming is enabled, it is also possible to indicate the minimum PHRED quality and the minimum reads length for the reads quality filtering. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/circSeq_2_new.png" width="800" hight="600" hspace="50">

3. **Select references**. Here users have to select the *reference indexed genome*, the *genome annotation file* (for circRNAs analysis the genomic annotation of coding-protein genes must be selected), and the BED file with the *Back-Spliced Junction Annotation* to be used for the analysis. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/circSeq_6.png" width="800" hight="600" hspace="50">

4. **Upload file**. Here users can add samples to the analysis and upload their files. It is possible to upload samples or by clicking ***add sample*** icon or by drag-and-drop from your local folder. For each sample, users will be also able to input a custom *Sample Code*. If users are uploading multiple samples for a batch analysis, they can also upload a sample description file (in TSV format) that can be used for the differential expression analysis (an example of a sample description file is shown in the figure below). Once the samples have been uploaded, click on the **Start Analysis** button to start the analysis.

<img src="screen/sample_info.png" width="400" hight="200" hspace="220">
<img src="screen/circSeq_7_new.png" width="800" hight="600" hspace="50">
<img src="screen/circSeq_7.png" width="800" hight="600" hspace="50">