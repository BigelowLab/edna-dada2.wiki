This workflow will take three 18S metabarcoding samples from adapter trimming, through the Bigelow edna-dada2 workflow to generate an ASV table, taxonomy assignment and a fasta of ASV sequences. The workflow assumes you have a user account on Charlie and are familiar with basic command line operations. If you need assistance please blah.

### Setting up your directory
The workflow described here assumes you use the following directory structure:
```
dada_project
├── raw_reads               # directory with raw reads
├── cutadapt                # directory with trimmed reads ready for analysis
├── process                 # output directory (created by dada.R if it doesn't exist)
├── job_submission.sh       # script to submit workflow to Charlie's job scheduler      
├── dada.R                  # the edna-dada2 workflow RScript
└── dada.yaml               # the edna-dada2 workflow yaml configuration file
```
If you need to create this structure, navigate to where you would like to work on Charlie (typically your home directory or a directory under your name in a shared space) and type:
```
mkdir dada_project
cd dada_project
mkdir raw_reads
mkdir cutadapt
mkdir process
cp /mnt/storage/data/edna/packages/edna-dada2/job_submission.sh .
cp /mnt/storage/data/edna/packages/edna-dada2/dada2_18S.R .
cp /mnt/storage/data/edna/packages/edna-dada2/dada2_18S.yaml .
```
### Removing Primers
This loop will run cutadapt (accessible on Charlie with `module load dada2`) on all samples, assuming that you are in a directory with reads following [sampleid]_R1_001.fastq.gz, [sampleid]_R2_001.fastq.gz and have a text file named samples with a list of [sampleid]. See [here](https://astrobiomike.github.io/amplicon/dada2_workflow_ex#removing-primers) for further information.

```
cp /mnt/storage/data/edna/dada/example/*.gz raw_reads/
cp /mnt/storage/data/edna/dada/example/samples.txt raw_reads/

cd raw_reads
module load dada2
for sample in $(cat samples.txt)
do

echo "On sample: $sample"
    
cutadapt -a ^CYGCGGTAATTCCAGCTC...CRAAGAYGATYAGATACCRT -A ^AYGGTATCTRATCRTCTTYG...GAGCTGGAATTACCGCRG -m 150 -M 550 --discard-untrimmed -o ${sample}_R1_001_trimmed.fastq.gz -p ${sample}_R2_001_trimmed.fastq.gz ${sample}_R1_001.fastq.gz ${sample}_R2_001.fastq.gz >> Env_samples_trimming_stats.txt 2>&1

done

#move the trimmed files to the cutadapt directory
mv *trimmed*.gz ../cutadapt
```
### Editing the configuration file
You will need to edit several lines of the [configuration file](https://github.com/BigelowLab/edna-dada2/wiki/Configuration-Files). Open the file using nano or another editor
```
cd dada_project
pwd #to get full path needed for next step
nano dada2_18S.yaml
#edit data_path: /full/path/to/dada_project 
#edit email:
#edit refFasta: #optional (default is PR2) 
```
### Editing the job submission file
```
nano job_submission.sh
#edit #PBS -M to add you email username
#edit data_path=/full/path/to/dada_project
```
### Submitting the job
`qsub job_submission.sh`

### Comparing results
The job should finish in <15 minutes. Results and log will appear in the `process` directory. To look at results `cd process` and `head -11 seqtab-nochim.csv` 

If you used the default settings the first 10 lines of `seqtab-nochim.csv` should be:

|E_PS_4_S143_L001_R1_001_trimmed.fastq.gz|E_PW_4_S144_L001_R1_001_trimmed.fastq.gz|Euk572F-Countway-1_S63_L001_R1_001_trimmed.fastq.gz|
|----------------------------------------|----------------------------------------|---------------------------------------------------|
|6260                                    |13657                                   |0                                                  |
|22                                      |61                                      |17026                                              |
|5586                                    |10207                                   |0                                                  |
|2368                                    |4175                                    |0                                                  |
|2205                                    |3090                                    |4                                                  |
|2343                                    |2941                                    |0                                                  |
|2328                                    |2901                                    |0                                                  |
|1194                                    |2846                                    |0                                                  |
|1694                                    |1984                                    |48                                                 |
|1282                                    |1831                                    |243                                                |
