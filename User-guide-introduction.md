# RNAdetector user guide
RNAdetector allows users to perform several RNA-Seq data analysis by using our intuitive GUI. Users can select from the dashboard:

- **Small RNA-Seq analysis** for the analysis of small RNA-Seq data. It can be used for identification and quantification of small ncRNAs such as ***miRNAs***, ***piRNAs***, ***tRFs***, and ***tsRNAs***.
- **RNA-Seq analysis** for the analysis of standard RNA-Seq data. It can be used for the identification and quantification of RNA species longer than 200 nt such as ***mRNAs***, ***lncRNAs***, and ***tUCR***.
- **Circular RNA analysis** for identification and quantification of ***circRNAs***.

Once one of the abovementioned analysis is performed, it is possible to execute downstream analysis such as:

- **Differential expression analysis** to compare the difference in the expression profile of such RNA molecules between case vs control samples
- **Pathway analysis** to execute a  miRNA-sensitive topological pathway analysis on the results obtained by the differential expression analysis. However, only the differentially expressed ***mRNAs*** and ***miRNAs*** can be analyzed.

Before proceeding with the analysis, users can download reference indexed genomes available in our remote repository or upload additional indexed genomes from users' computers by using the **Reference Sequences** section available from our dashboard and following step-by-step the indication showed on the user interface. Additionally, *GTF* or *BED* genome annotation files can also be uploaded from the **Annotations** section of our dashboard.