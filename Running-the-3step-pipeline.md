This workflow will take three 18S metabarcoding samples in the format that we receive from the sequencing facility through adapter trimming and the Bigelow edna-dada2 workflow to generate an ASV table, taxonomic assignment table, and a fasta file of ASV sequences. The workflow assumes you have a user account on Charlie and are familiar with basic command line operations. If you need assistance please use the Issues tracker to post questions or bugs.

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
```