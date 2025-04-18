# 1. Quality control and trimming of short paired Illumina reads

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

The obtained HTML files contained the report on the quality control of the raw data and is presented below in Figure 1.

![image](https://github.com/user-attachments/assets/9048e076-9c1c-498f-b476-306b9308bff7)

The basic summary table obtained from FastQC confirmed that the data from both strands contained 1183170 sequences with a length between between 100 and 300 base pairs. When observing the quality assessment of the raw data it is obvious that the Per base sequence quality should be improved to be used in further downstream analyses. This particularly true for the reverse strand as many reads had very low scores. The poor quality of some reads indicated that trimming was required.

Trimming was performed using the Trimmomatic software which required to determine input parameters. Different values for the parameters were tested. For the final selection, the first input was to remove the Illumina adapter sequences by using the default parameters provided in the manual. In addition a sliding window of 4 with a threshold for the score being 20. Finally, a sliding window the allowed minimum length of resulting trimmed reads would be 50.

In Figure 2. below the Per base quality scores of the trimmed data can be observed. The trimmed data consisted of 1079049 sequences with the minimum length being 50 as expected. The quality of the forward strands was very good and the reverse strand improved in a manner that would make it usable for further analyses such as polishing of assembled genome.

When attempting the trimming, several more aggressive attempts with higher scoring threshold were performed. However, while the quality of the obtained data improved slightly, the number of reads was notably lower. Therefore, the reads produced by the the more conservative choice of parameters explained earlier were selected.        

