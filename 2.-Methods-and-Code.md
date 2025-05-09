In this page, the scripts used during the project will be explained. Ale code presented is supposed to be run from the Genome Analysis project main folder according to the data management plan in the project plan page.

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

# 2. Trimming of DNA short reads

The following script was used to trim the short DNA paired reads produced by Illumina using Trimmomatic.
```
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 0:30:00
#SBATCH -J Trimming_DNA
#SBATCH --mail-type=ALL
#SBATCH --output=output%x.%j.out

module load bioinfo-tools
module load trimmomatic

output_dir=Analyses/1_preprocessing/DNA_trimmed_data
mkdir -p "$output_dir" 

trimmomatic PE \
    DATA/raw_data/DNA_short_reads/SRR24413065_1.fastq.gz DATA/raw_data/DNA_short_reads/SRR24413065_2.fastq.gz \
    "$output_dir"/out_DNA1_paired.fq.gz "$output_dir"/out_DNA1_unpaired.fq.gz \
    "$output_dir"/out_DNA2_paired.fq.gz "$output_dir"/out_DNA2_unpaired.fq.gz \
    ILLUMINACLIP:$TRIMMOMATIC_ROOT/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50
```
In the first step an output directory is created were the output from the "trimmomatic" command will be stored. When calling "trimmomatic" the input is defined while name for the output is defined. Finally, the parameters of the process are defined (The parameters in the code above are the most recently used, but were changed between runs).

# 3. Quality control of trimmed data

The following code was used to perform quality control with FastQC on the trimmed data.
```
#!/bin/bash -l
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J Quality_control_trim
#SBATCH --mail-type=ALL
#SBATCH --output=output%x.%j.out

module load bioinfo-tools
module load FastQC

for file in Analyses/1_preprocessing/DNA_trimmed_data/*_paired.fq.gz; do
    filename=$(basename "$file" .fq.gz)
    folder="output_${filename}"
    output_dir=Analyses/1_preprocessing/fastQC_DNA_trim/"$folder"

    mkdir -p "$output_dir"
    fastqc -o "$output_dir" "$file"
done

for file in Analyses/1_preprocessing/RNA_trimmed_data/*/*_paired.fq.gz; do
    filename=$(basename "$file" .fq.gz)
    folder="output_${filename}"
    output_dir=Analyses/1_preprocessing/fastQC_RNA_trim/"$folder"

    mkdir -p "$output_dir"
    fastqc -o "$output_dir" "$file"
done
```
The code is almost identical to the on described in section 1. The only difference is that the input has been changed to reflect the position of the trimmed data.

# 4. Genome Assembly

To perform genome assembly with the long reads the following script was used. The software of choice was Flye.

```
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 02:20:00
#SBATCH -J Genome_Assembly
#SBATCH --mail-type=ALL
#SBATCH --output=output%x.%j.out

module load bioinfo-tools
module load Flye

mkdir -p Analyses/2_Genome_Assembly/1_Flye_output/

flye --nano-raw DATA/raw_data/DNA_long_reads/SRR24413066.fastq.gz \
    --out-dir Analyses/2_Genome_Assembly/1_Flye_output/ -t 2
```
In the first step an output directory is created after which flye is called. `--nano-raw` describes the type of data used in the input while `--out-dir` is the output directory. `-t` are the number of threads to be used.