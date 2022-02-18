# Step-by-step tutorial on running nf-core pipeline on the UV-PBS IPR computing cluster

## Setup

Paper-based application is required for the issuance of IPR server login ID and pasword:
<http://www.protein.osaka-u.ac.jp/computer/DL/ws-uv.pdf> (only accessible from within IPR network)

### Login to the server (within IPR network)

Open powershell/cmd for windows user and terminal for Mac/Linux user.

Login to the server using the following command:

```shell
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 192.168.1.17 -l YOUR_USER_NAME
```

Where `YOUR_USER_NAME` is the username assigned upon registration.

Enter the password when prompted

To change password:

```shell
passwd
```

### File transfer

For Windows, WinSCP is often used for file transfer from local PC to the IPR server. for Mac users, there are several choices such as FileZilla or Cyberduck.

### Directory navigation and other convenient commands

Upon login, you should be at your current home directory.

Some of the symbols used for relative directories:
`.`: Current directory
`~`: Home directory
`..`: Up one level

Below are some of the most common commands using the command line:
`cd DIR`: Change directory to the directory `DIR`
`ls -al`: List all files in the current directory including hidden files
`pwd`: Print current directory
`mv a b`: Move file `a` to file `b`
`cp a b`: Copy file `a` to file `b`
`cat a`: Concatenate, prints file `a` to the current screen
`head a`: Shows the first 10 lines of file `a`
`tail a`: Shows the last 10 lines of file `a`
`ctrl + c`: Kill the current process, can be used for example when you mistakenly used `cat` on a huge file

### Setting up Conda and Nextflow

**Installing Miniconda3**
We will use Miniconda3 as a package manager to install Nextflow.

Download the latest Miniconda3 installation script and execute.

```shell
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
```

Follow the on-screen prompts to continue with the installation. It is recommended to follow the default installation instructions.

**Installing Nextflow**
To simplify procedures, we will be working with the base conda environment. For more advanced users, it is advisable to create a specific environment for Nextflow.

```shell
conda install -c bioconda nextflow
```

To update nextflow if it is outdated

```shell
conda update nextflow
```

### Setting up the template directory for running analysis

Clone (download) the pipeline required for analysis by using the following commands:
RNA-seq:

```shell
git clone https://github.com/johannesnicolaus/nfcore-rnaseq-uvpbs.git MY_PROJECT
```

ChIP-seq and ATAC-seq:

```shell
git clone https://github.com/johannesnicolaus/nfcore-chipseq-atacseq-uvpbs.git MY_PROJECT
```

Where `MY_PROJECT` will be the new directory created containing the scripts required for analysis.

Now that the directories are setup, we have to deposit the data to analyze. Data should be in fastq.gz format.

## Preparing data for analysis

### Uploading data to the server

You can use the file transfer clients mentioned above to move files from your local PC to the server. You should be able to use it just like any other file explorer (e.g. Windows explorer, Mac Finder).

fastq files should be ideally deposited in the `~/MY_PROJECT/raw_data` directory.

Public dataset can be downloaded using the SRAtoolkit, which is not going to be explained in this tutorial. You can check the following to download data from databases that support SRAtoolkit: <https://rnnh.github.io/bioinfo-notebook/docs/fastq-dump.html>

### If your data is not gzipped

Compress files using the shell utility `gzip`:

```shell
gzip ~/MY_PROJECT/raw_data/fastq_file.fastq
```

Or if you have many files you can use the wildcard `*`:

```shell
gzip ~/MY_PROJECT/raw_data/*.fastq 
```

### Samplesheet formatting

After uploading files, you would need to add a csv samplesheet which is also located in the work directory. The template samplesheets are provided and more information is available on the readme page of each pipeline template repository. You can download the samplesheet using file transfer clients and edit the values using excel or any other spreadsheet applications.

## Running the script

Navigate into the the analysis work directory.

```shell
cd ~/MY_PROJECT/work
```

Run the script by using `qsub`, which sends the job to the computing cluster. **NEVER RUN JOBS DIRECTLY ON THE LOGIN SERVER.**

```shell
qsub run.sh
```

Replace `run.sh` with the `.sh` file that you want to run

To check the current run progress, you can use the following command:

```shell
qstat
```

This command will print you the current progress of the job, where the job name and user name will be shown along with the CPU time and the queue status `S` (R: running, Q: waiting to run)

Errors and printed output files are produced in the `run.sh` script directory in the form of text files with the suffix `uv.ER` and `uv.OU` respectively.

Nextflow also writes run logs on the same directory with the prefix `.nextflow.log.N`. 