In this page, the scripts used during the project will be explained

# 1. Quality control of raw data

The following code was used to perform quality control on short, paired Illumina reads raw data with FastQC.
```
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J Quality_controll_raw
#SBATCH --mail-type=ALL
#SBATCH --mail-user christos.tricopoulos.9273@student.uu.se
#SBATCH --output=output%x.%j.out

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
The important part of the script are the two loops. In the first loop the every soft link associated with a fastq.gz file has its name kept in a separate variable to create a specific output folder for each. The process is then repeated for the RNA Illumina data.
