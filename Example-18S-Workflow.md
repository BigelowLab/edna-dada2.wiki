This workflow will take three 18S metabarcoding samples in the format that we receive from the sequencing facility through adapter trimming and the Bigelow edna-dada2 workflow to generate an ASV table, taxonomic assignment table, and a fasta file of ASV sequences. The workflow assumes you have a user account on Charlie and are familiar with basic command line operations. If you need assistance please use the Issues tracker to post questions or bugs.

### Setting up your directory
The workflow described below assumes you use the following directory structure:
```
dada_project
├── raw_reads               # directory with raw reads
├── cutadapt                # directory with trimmed reads ready for analysis
├── process                 # output directory (created by dada.R if it doesn't exist)
├── job_submission.sh       # script to submit workflow to Charlie's job scheduler      
├── dada.R                  # the edna-dada2 workflow RScript
└── dada.yaml               # the edna-dada2 workflow yaml configuration file
```
If you need to create this structure, navigate to where you would like to work on Charlie (typically your home directory or a directory under your name in a shared space) and type (or copy and paste) the following commands:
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
This loop will run cutadapt (accessible on Charlie with `module load dada2`) on all samples, assuming that you are in a directory with reads following [sampleid]_R1_001.fastq.gz, [sampleid]_R2_001.fastq.gz and have a text file named samples.txt with a list of [sampleid]. See [here](https://astrobiomike.github.io/amplicon/dada2_workflow_ex#removing-primers) for further information.

```
cp /mnt/storage/data/edna/dada/example/*.gz raw_reads/
cp /mnt/storage/data/edna/dada/example/samples.txt raw_reads/

cd raw_reads
module load dada2
#copy the following block staring at for and ending at done, paste, and type enter/return

for sample in $(cat samples.txt)
do

echo "On sample: $sample"
    
cutadapt -a ^CYGCGGTAATTCCAGCTC...CRAAGAYGATYAGATACCRT -A ^AYGGTATCTRATCRTCTTYG...GAGCTGGAATTACCGCRG -m 150 -M 550 --discard-untrimmed -o ${sample}_R1_001_trimmed.fastq.gz -p ${sample}_R2_001_trimmed.fastq.gz ${sample}_R1_001.fastq.gz ${sample}_R2_001.fastq.gz >> Env_samples_trimming_stats.txt 2>&1

done

#move the trimmed files to the cutadapt directory for use in the dada2 workflow
mv *trimmed*.gz ../cutadapt
```
### Editing the configuration file
You will need to edit several lines of the [configuration file](https://github.com/BigelowLab/edna-dada2/wiki/Configuration-Files). Open the file using nano or another editor
```
#navigate back to the dada_project folder (if you are in raw_reads the following command should work):
cd ..

pwd #copy the full path that this command returns for the next step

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

### Check the status of the job

Type `qstat`

You should see your username listed next to your job. If there are many jobs you can use the following to only look at your jobs. Replace username below with your username.

`qstat|grep username`

### Viewing results
The job should finish in <15 minutes. Results and log will appear in the `process` directory. To look at results 
```
cd process
head -10 seqtab-nochim.csv
``` 

If you used the default settings the first 10 lines of `seqtab-nochim.csv` should be:

**ASV**|**E-EnvStd-01_S186_L001_R1_001_trimmed.fastq.gz**|**E-EvStd_S358_L001_R1_001_trimmed.fastq.gz**|**E-HAB179_S370_L001_R1_001_trimmed.fastq.gz**
:-----:|:-----:|:-----:|:-----:
ASV_001|0|33|24853
ASV_002|7294|4253|0
ASV_003|4536|4318|0
ASV_004|2595|980|0
ASV_005|213|119|2231
ASV_006|1328|675|0
ASV_007|690|515|790
ASV_008|724|1167|0
ASV_009|905|857|0

### Downloading and visualizing results
Files can be moved between your computer and Charlie using sftp. Open a new tab in terminal and type:
```
pwd #copy the path to the process directory
sftp user@cfe.bigelow.org
get /full/path/to/dada_project/process/seqtab-nochim.csv #replace the path with your own
get /full/path/to/dada_project/process/ASV_sequences.fasta
get /full/path/to/dada_project/process/ASV_taxa.csv
```
Create a directory called dada_project_local on your computer and move the files into the directory (sftp will download to user directory unless you specify a path). Download the info.csv file and visualization_script.R from GitHub and place them in the dada_project_local directory. Open in visualization_script.R RStudio. Follow the script in RStudio to create barplots and explore the dataset.
