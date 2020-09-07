<img src="screen/logoRNAdetectorBlack.png" width="300" hight="200">

## Differential expression analysis
To start the analysis, click **Run Analysis** on the dashboard and then **New DEGs Analysis**. After that, follow the indications step-by-step described on the user interface to set and start the analysis. For the differential expression analysis, six steps are required.
1. **Choose name and type**. Here users can write the ***identification code*** of the samples, the ***analysis name***, and select the previously generated sample group (read the previous section) that it is automatically made after the identification and quantification analysis step (RNA-Seq analysis; small RNA-Seq analysis; circular RNA analysis). Click **Next** to proceed with the next step.

<img src="screen/DE_1.png" width="600" hight="400" hspace="120">

2. **Select Variables and Contrasts**. Here users can choose which variables will be used to define the contrasts. After selecting the variables, you will be able to add one or more contrasts and defining case and control samples. Click **Next** to proceed with the next step.

<img src="screen/DE_2.png" width="600" hight="400" hspace="120">

3. **Common Parameters**. Here users can select several parameters which are essential for the analysis such as the p-value threshold, the Log offset, when the filtering should be applied, which method should be used for the p-values adjustment, which method should be used for the calculation of the meta-analysis p-value, which format should be used to export the final figures and the number of threads that have to be used for the analysis. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/DE_3a.png" width="600" hight="400" hspace="120"><img src="screen/DE_3b.png" width="600" hight="400" hspace="120">

4. **Normalization Parameters**. Here users can select the normalization method (DESeq2 or edgeR) and its parameters accordingly with user preferences. Once everything has been selected, click **Next** to proceed with the next step.

<img src="screen/DE_4.png" width="600" hight="400" hspace="120">

5. **Filtering Parameters**. Here users can choose if use several filtering criteria for the selection of genes\transcripts to be considered for the differential expression analysis. Users can choose to filter genes\transcripts according to their length, the average number of mapped reads, overall expression, and the prevalence of that genes\transcripts across all the analyzed samples by indicating the percentage of them, which have to express that gene\transcript, and its threshold number of mapped reads in order to be considered expressed. After that all the filtering criteria for the transcript selection have been selected, click **Next** to proceed with the next step.

<img src="screen/DE_5a.png" width="600" hight="400" hspace="120"><img src="screen/DE_5b.png" width="600" hight="400" hspace="120">

6. **Statistics Parameters**. Here users can choose among several statistical methods (LIMMA, DESeq2, and edgeR) and their parameters to be used for the differential expression analysis. After entering all the parameters, you can start the analysis by clicking on the **Start Analysis** button.

<img src="screen/DE_6.png" width="600" hight="400" hspace="120">
