# Sydney_OConnor_BIOM5350_Final_Project

The goal of this project is to investigate whether PD-L1 and PD-L2 gene expression differs between lung adenocarcinoma tumor tissue and normal lung tissue from the same patient. 

Repository contents: 
1. lung_cancer_analysis.ipyb: python notebook containing the data processing and analysis.
2. README.md: project description, data sources, and instructions for running the code.
3. Claude Code Chat History: contains the prompt and responses used to help with Python coding.
4. Analytical Planning and Implementation: describes the steps of analysis and how AI was used. 

Data Sources: 
The data files are located in ~/P00_Final_Project_Data in CoCalc:
1. TCGA-LUAD.star_tpm.tsv
2. TCGA-LUAD.clinical.tsv
3. gencode.v36.annotation.gtf.gene.probemap

The gene expression and clinical data for lung adenocarcinoma are fro the Cancer Genome Atlas through the UCSC Xena Platform. The Gene annotation data is from GENCODE version 36.


How to run the code: 
1. Clone this repository into CoCalc home folder
2. Open lung_cancer_analysis.ipynb
3. Restart the kernel and run all cells

The Python packages used in this notebook are pandas, NumbPy, Matplotlib, Seaborn, and SciPy.

Display Item of Merit: 
The display idtem of merit can be found at the bottom of the notebook under "Adjust P Values Using the Bonferroni Correction." The paired plots can also be found under "Visualize Paired Gene Expression." 

