# 1. Quality control and trimming of short paired Illumina reads
## 1.1. Quality control of raw Data

The first step of the project was to perform a quality check on the raw data using FastQC. The following code was used to perform quality control for both DNA and RNA sequencing data.

```
module load bioinfo-tools
module load FastQC

for file in DATA/raw_data/DNA_short_reads/*.fastq.gz; do
    filename=$(basename "$file" .fastq.gz)
    folder="output_${filename}"
    output_dir=Analyses/1_preprocessing/fastQC_DNA_raw/"$folder"
    
    mkdir -p "$output_dir"
    fastqc -o "$output_dir" "$file"
done

for file in DATA/raw_data/RNA_short_reads/*.fastq.gz; do
    filename=$(basename "$file" .fastq.gz)
    folder="output_${filename}"
    output_dir=Analyses/1_preprocessing/fastQC_RNA_raw/"$folder"
    
    mkdir -p "$output_dir"
    fastqc -o "$output_dir" "$file"
done
```

The obtained HTML files contained the report on the quality control of the raw data and is presented bellow in Figure 1.

![image](https://github.com/user-attachments/assets/9048e076-9c1c-498f-b476-306b9308bff7)

