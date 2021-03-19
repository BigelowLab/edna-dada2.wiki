This workflow will take three 18S metabarcoding samples from adapter trimming, through the Bigelow edna-dada2 workflow to generate an ASV table, taxonomy assignment and a fasta of ASV sequences.

This loop will run cutadapt (accissible on Charlie with `module load dada2`) on all samples, assuming that you have 

```
for sample in $(cat samples)
do

echo "On sample: $sample"
    
cutadapt -a ^CYGCGGTAATTCCAGCTC...CRAAGAYGATYAGATACCRT -A ^AYGGTATCTRATCRTCTTYG...GAGCTGGAATTACCGCRG -m 150 -M 550 --discard-untrimmed -o ${sample}_R1_001_trimmed.fastq.gz -p ${sample}_R2_001_trimmed.fastq.gz ${sample}_R1_001.fastq.gz ${sample}_R2_001.fastq.gz >> Env_samples_trimming_stats.txt 2>&1

done
```