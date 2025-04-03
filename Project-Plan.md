# 1. Goals and Aims

In the article “Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer” by Beganovic et al (2023)[1] a multiomics study analyzed the underlying mechanisms of oxytetracycline production in mutant strain HP126. The genome and transcriptome analysis part of the article introduced three strains of S.rimosus, wild type strain R7, oxytetracycline HP126 and novel microbial chassis strain HP126 Δv3. The goal of the project is to attempt to repeat the genome and transcriptome analysis part of the study with regards to HP126 and attempt to obtain similar results.

# 2. Sample and data information

The data was collected from microbial samples of Streptomyces rimosus subsp. rimosus strain HP126. The DNA data consists of two different libraries. The first library is whole genome sequencing (WGS) single end long reads obtained through Oxford Nanopore Technologies. The other library is WGS paired-end short reads obtained through the Illumina sequencing platform. Both libraries were selected in a random fragmentation manner and had their data stored in the fastq format.

RNA – seq data used for transcriptome analysis was also obtained from microbial samples. Paired-end sequencing data was obtained from the Illumina platform following library selection with cDNA. The sequencing data is stored in fastq format.

# 3. Analyses and software
## 3.1. Basic Analyses

The basic analyses in the table below will be conducted as part of the project. The table also includes the software used for each analysis and the estimated running times.

![image](https://github.com/user-attachments/assets/9b6c23f4-6d30-475d-b731-06f0c8e38158)

The expected workflow will start with quality control of the raw short paired read data for both DNA and RNA. Trimming follows with another quality control step is performed to conclude data preprocessing.

After preprocessing the genome assembly is performed with Flye and nanopore data (single long reads) with the quality of assessed genome being investigated with two different software (QUAST and MUMerplot). The DNA is mapped and polishing with the Illumina data is done.  The obtained genome is then annotated with Prokka.

Synteny analysis with Blastn is the next step before finally moving into differential gene expression after which file conversion to compressed BAM format is pipelined. The BAM file is loaded int HTseq for reading counting. An, R script is prepared for DESeq2 and run to conclude differential gene expression analysis.   

## 3.2. Extra analyses

If time allows for it a couple of extra analyses will be conducted. The analyses in question are presented in the table below which once again describes analysis/process, software to be used and estimated run time.  

![image](https://github.com/user-attachments/assets/a1c851bb-9aca-468e-88c2-272430376dcd)

The two analyses that will be conducted are annotation refinement with Prokka and eggNOGmapper and metabolic pathway reconstruction with Pathwaytools.

## 3.3 Risk Assessment

The basic process that has the highest estimated running time is genome assembly with Flye at two hours. Generally, most analyses have a lower estimated running time which is promising in terms of time management.

When looking at the extra analyses what immediately stands out is the 13 hour estimated run time for eggNOGmapper. It is therefore important that instructions regarding the software are carefully read since fewer runs will be feasible which minimizes margin for error. Additionally, Pathway tools is a software not from the manual which means that no estimated running time was available. Furthermore, since the software was not from the lab manual instructions will have to be read carefully.

The risk assessment and time management plan are presented in section 4. Time plan.   

# 4. Time plan

The table below shows the constructed time management plan in terms of when each process should be executed and finished while also listing the required software. The estimated time is the time expected to run the analysis with a buffer for technical issues included in the estimation. for analyses requiring RNA data the the run time from the lab manual has been multiplied by three to accommodate for multiple runs required. The estimated run time has also been overestimated by to accommodate that it does not time out when running on Uppmax. 

Additionally, the deadlines and mandatory attendance lab sessions are also present and colored red and blue respectively.  

![image](https://github.com/user-attachments/assets/eda556a1-5b22-4f6b-a809-581fbd46b251)

# 5. Data Management plan
## 5.1. Folder tructure

Genome_Analysis_Lab/
* 0_Data/
   * raw_data/
      * Short_read_DNA_data/
         * Soft links
      * long_read_DNA_data/
         * Soft links
      * Short_read_RNA_data/
         * Soft links
   * Metadata/
      *Sample_information files
* 1_code
   * 0_batch_output/
      * folder for output files from batch jobs
   * 1_preprocess.sh
   * 2_assembly.sh
   * 3_annotation.sh
   * 4_comp_genomics.sh
   * 5_diff_exp.sh
   * 6_annot_ref.sh
   * 7_met_path.sh

* 2_analyses
   * 1_preprocessing
      * fastQC_DNA_raw
         * fastQC_DNA_raw.txt
      * fastQC_DNA_trimmed
         * fastQC_DNA_trimmed.txt
      * fastQC_DNA_trimmed_data
         * fastQC_DNA_trimmed datafile
      * fastQC_RNA_raw
         * fastQC_RNA_raw.txt
      * fastQC_DNA_trimmed
         * fastQC_RNA_trimmed.txt
      * fastQC_RNA_trimmed_data
         * fastQC_RNA_trimmed datafile
   * 2_Assembly
      * genome_assembly
         * genome assembly software output file
      * DNA_mapping
         * DNA mapping software output file
      * polishing
         * polishing software output file
   * 3_Annotation
      * output
         * genome annotation output file
   * 4_comparative genomics
      * Synteny
         * blastn output file
   * 5_Differential expression
      * RNA mapping
         * output file in BAM format
      * Read counting
         * output file from HTseq
      * DE-expression
         * DEseq.R
            * Output file after runing DEseq.R
   * 6_Annotation refinement
      * output
         * output file from Prokka
         * output file from eggNOGmapper
   * 7_Metabolic reconstruction
      * Output
         * output file from Pathwaytools

## 5.2. Comments regarding data management

The folder structure presented in 5.1. is preliminary and may change during the project due to unforeseen circumstances that may occur throughout the project.

# 6. References
[1]. Beganovic, S., Rückert-Reed, C., Sucipto, H. et al. Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer. Microb Cell Fact 22, 222 (2023). https://doi.org/10.1186/s12934-023-02215-x(https://doi.org/10.1186/s12934-023-02215-x)


