This workflow will take three 18S metabarcoding samples in the format that we receive from the sequencing facility through adapter trimming and the Bigelow edna-dada2 workflow to generate an ASV table, taxonomic assignment table, and a fasta file of ASV sequences. The workflow assumes you have a user account on Charlie and access to the Bigelow Github. You will need some familiarity with command line interface and bash, for a good introduction see [Mike Lee's amazing site](https://astrobiomike.github.io/unix/). If this is your first time working with metabarcoding data I encourage you to go through the [tutorial from last Fall's workshop](https://maine-edna.github.io/Tutorial/) before diving into HPCC analyses. If you need assistance please use the [issue tracker](https://github.com/BigelowLab/edna-dada2/issues) to post questions or bugs.

### Connecting to Charlie and installing or upgrading packages
These instructions assume you have access to Charlie and are connected via the Bigelow network or VPN (most cases). For other connections [please see instructions here](https://charlie.bigelow.org/connect-and-transfer/ssh-passthrough).

This pipeline is under development and as such, important updates will be made on a regular basis. When running this for the first time or after a hiatus it is necessary to update the packages before running the pipeline. This can be done with the following command on Charlie (note: this can take several minutes to finish).

Open terminal (or [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about), or Command Prompt)
```
ssh username@cfe.bigelow.org #replace username with your username
#enter your password
module load dada2
Rscript /mnt/storage/data/edna/packages/edna_user_installer.R charlier auntie dadautils
module purge
```

### Setting up your directory
The workflow described below assumes you use the following directory structure:
```
dada_3step
├── raw_reads                # directory with raw reads
├── process                  # output directory (created by pipeline if it doesn't exist)
├── job_submission.sh        # script to submit workflow to Charlie's job scheduler      
├── asv_18S_preprocess.R     # the edna-dada2 preprocess workflow RScript
├── asv_18S_preprocess.yaml  # the edna-dada2 preprocess workflow yaml configuration file
├── asv_18S_postprocess.R    # the edna-dada2 postprocess workflow RScript
└── asv_18S_postprocess.yaml # the edna-dada2 postprocess workflow yaml configuration file             
```
If you need to create this structure, navigate to where you would like to work on Charlie (typically your home directory or a directory under your name in a shared space) and type (or copy and paste) the following commands:
```
mkdir dada_3step
cd dada_3step
mkdir raw_reads
mkdir process
cp /mnt/storage/data/edna/packages/edna-dada2/job_submission.sh .
cp /mnt/storage/data/edna/packages/edna-dada2/3step/asv_18S_preprocess.R .
cp /mnt/storage/data/edna/packages/edna-dada2/3step/asv_18S_preprocess.yaml .
cp /mnt/storage/data/edna/packages/edna-dada2/3step/asv_18S_postprocess.R .
cp /mnt/storage/data/edna/packages/edna-dada2/3step/asv_18S_postprocess.yaml .
cp /mnt/storage/data/edna/dada/example/*.gz raw_reads/ #these are the example data - do not use or remember to delete before adding your own data
```
### Editing the configuration file
You will need to edit several lines of the [configuration file](https://github.com/BigelowLab/edna-dada2/wiki/Configuration-Files). Open the file using nano or another editor
```
pwd #copy the full path that this command returns for the next step

nano asv_18S_preprocess.yaml

#edit data_path: /full/path/to/dada_3step 
#edit email:
#edit the primer: fields to be sure your primer sequences are listed

 
```
**A note for MiFish and other short amplicons**: when amplicons are shorter than 200bp read quality stays very high throughout amplicon and can impact the automatic threshold process to calculate truncLen. If you are having problems with few reads passing the filter step try modifying quantile_min to 0.8 or lower, you may have to select a few sets of reads and tune this parameter. As more folks encounter this issue I will update with better advice. 

### Editing the job submission file
```
nano job_submission.sh
#edit #PBS -M to add your email username
#edit data_path=/full/path/to/dada_3step
#make sure the preprocess script is not commented out and that the postprocess script is commented out
```
### Submitting the job
`qsub job_submission.sh`

### Check the status of the job

Type `qstat`

You should see your username listed next to your job. If there are many jobs you can use the following to only look at your jobs. Replace username below with your username. The job will have an R in the S (status) column if it is running as expected or an E if there are errors. If you get an error check the files that end in run_dada2_pipeline.e[jobid]

`qstat -u username`

### Viewing preprocess results
The job should finish in <10 minutes. Results and log will appear in the `process` directory. To look at results 
```
cd process
less filter_and_trim.csv #check filtering results
#download and view quality_profiles.pdf (use sftp, see below for example)
``` 
A key consideration when working with your own data and using the auto trimming feature is to check the overlap values in overlap.csv. This table uses the expected amplicon size you entered in the configuration file and calculates if you trimmed off too many bases to merge paired reads downstream. If values in the overlap column (the fifth column) are negative you will be unable to merge pairs and the postprocessing step will return no reads. If you see negative values take a closer look at your quality profiles and try adjusting your trimming parameters.

### Running postprocess
If you are happy with the results so far you are ready to run the final postprocess step.
```
cd .. #get back to dada_3step
nano asv_18S_postprocess.yaml
#edit input_path: to point to the filtN directory in your dada_3step/process directory
#edit output_path: to point to the dada_3step/process directory
#edit truncLen: to point to the truncLen.csv file in your dada_3step/process directory
#edit refFasta: to point to the taxonomic database of your choice
```
### Editing the job submission file
```
nano job_submission.sh
#make sure the postprocess script is not commented out and that the preprocess script is commented out
```
### Submitting the job
`qsub job_submission.sh`

### Viewing postprocess results
The job should finish in <10 minutes. Results and log will appear in the `process` directory. To look at results 

If you used the default settings the first 10 lines of `seqtab-nochim.csv` (head -10 seqtab-nochim.csv) should be:

**ASV**|**E-EnvStd-01_S186_L001_R1_001.fastq.gz**|**E-EvStd_S358_L001_R1_001.fastq.gz**|**E-HAB179_S370_L001_R1_001.fastq.gz**
:-----:|:-----:|:-----:|:-----:
ASV_001|25|0|23173
ASV_002|7123|4064|0
ASV_003|4395|4117|0
ASV_004|2442|896|0
ASV_005|204|112|2020
ASV_006|1266|632|0
ASV_007|657|472|729
ASV_008|693|1076|0
ASV_009|888|823|0

### Downloading and visualizing results
Files can be moved between your computer and Charlie using sftp. Open a new tab in terminal and type:
```
pwd #copy the path to the process directory
sftp user@cfe.bigelow.org
get /full/path/to/dada_3step/process/seqtab-nochim.csv #replace the path with your own
get /full/path/to/dada_3step/process/ASV_sequences.fasta
get /full/path/to/dada_3step/process/ASV_taxa.csv
```
Create a directory called dada_3step_local on your computer and move the files into the directory (sftp will download to user directory unless you specify a path). Download the [info.csv](https://github.com/BigelowLab/edna-dada2/blob/main/info.csv) file and [visualization_script.R](https://github.com/BigelowLab/edna-dada2/blob/main/visualization_script.R) from [GitHub](https://github.com/BigelowLab/edna-dada2) and place them in the dada_3step_local directory. Open visualization_script.R in RStudio. Follow the script in RStudio to create barplots and explore the dataset.

### Uploading your data
At this point you are probably ready to move your own files to Charlie. You can do this using a server browser like [Cyberduck](https://cyberduck.io/), or with sftp. To use sftp open a new tab in terminal and type:
```
sftp user@cfe.bigelow.org
put /full/path/to/reads/on/your/machine/*.gz /full/path/to/charlie/directory/where/you/want/reads
```

