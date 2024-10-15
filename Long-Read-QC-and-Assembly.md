## Background

A cultivar of [_Cornus florida_ 'Cherokee Brave' (a flowering dogwood)](https://www.gardenia.net/plant/cornus-florida-cherokee-brave) was sequenced with PacBio Hifi and Hi-C methods with the goal of assembling a high quality, haplotype resolved genome assembly. 

## Installing miniconda/mamba

Before we can check out our data, we need to install and setup conda in order to run the needed software. Conda is an open source package and environment management system that can run on most operating systems (including our linux servers). It was originally designed for python, but can package and distribute software for any language. It can quickly install, run, and update packages and their dependencies. If a different version of python or a specific software is needed, conda can handle this as an environment management system as well. For more information, please check out [conda's website](https://docs.conda.io/en/latest/) or [this software carpentry lesson](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/).

We're going to install miniconda.

Navigate back to your home directory. This can be done with just `cd` and you know you're in your home directory if `pwd` returns:
`/nfs/home/<your username>`

Once you're sure you're in your home directory, find the link for the latest miniforge version from [the miniforge install page](https://github.com/conda-forge/miniforge) and grab it using wget:

```
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
``` 
Note: This will set up miniconda for you for isaac, but not on sphinx/centaur. You can follow the same instructions for set up on sphinx/centaur.

Then, run the script - 
```
bash Miniforge3-Linux-x86_64.sh
```
Miniconda will be installed. You will have to scroll through the user agreement then type "yes" to accept. Then accept the default location. **Important, when it asks if you want to initialize by default, type "yes" (no is the default).**

Now log out and then log back in. 

## QC with fastqc

We have a new analysis directory for our dogwood genome. Find it a create a directory for yourself.
```
cd /lustre/isaac/proj/UTK0318/dogwood_genome/
cd analysis
mkdir <yourusername>
cd <yourusername>
```

Now we can make a fastqc directory for our fist step.
```
mkdir 1_fastqc
cd 1_fastqc
```

### Install longqc

Now that we have conda installed and configured, we can think about looking at our raw data. You should always look at your raw data prior to doing anything with it! PacBio and Nanopore often come with their own quality check files, which are useful, but we'll still run fastqc as a check.

Setting up a conda environment with one software installation is a great reproducible way to get the dependent packages we need and run the software again in the future. This allows you to just activate the environment and be able to use that software again. Creating individual environments for packages/softwares also ensures that there's no conflicting versions of dependencies. For more information on conda environments please see [this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands) or the [working with environments](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/02-working-with-environments/index.html) portion of the software carpentry lesson.


Now lets create an environment and simultaneously install our software package into it. For this example we will name the environment the same thing as the software package, fastqc, just so its easy to remember
```
mamba create -n fastqc bioconda::fastqc
```
This is going to take a minute. 

And now we need to activate that environment in order to use the software.
```
mamba activate fastqc
```
You will need to activate the environment whenever you log in again (similar to module load).

You can tell that it was installed properly by just calling the software:
```
fastqc --help
```

### Run fastqc
Now we are ready to actually assess the quality of our data. 

Lets symbolically link to the fastqc.gz files.

```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run* .
ls
```

Lets create a job array for isaac. First, lets get our list of filenames into a file
```
ls *fastq.gz > files.txt
```
Check that it worked with nano, cat or head.

Now, lets work on our submission script, run_longqc.qsh
```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=2
#SBATCH -A ISAAC-UTK0318
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:10:00
#SBATCH --array=1-3

eval "$(conda shell.bash hook)"
conda activate fastqc
infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)
fastqc -t 2 $infile

```
The eval statement is required for conda to work. You need this because slurm does not execute your .bashrc file when running each job. This makes slurm inherit your conda install. I haven't been successful getting mamba to work with slurm, but I do still prefer it for centaur/sphinx.


Run it
```
sbatch run_fastqc.qsh
```
Check on it with sbatch.

### Copying QC to Desktop

Let's copy the output web summaries of fastqc to our laptops to look at them. Remember, when copying data to/from isaac, we should use the [data transfer nodes](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/data-transfer-new-cluster-kpb-2/).

Navigate to where you want to save the QC reports on your laptop then

```
scp <your username>@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/dogwood_genome/analysis/<yourusername>/1_fastqc/*html .
```
If you are you using a mac with zsh shell, this will probably throw an error about no matches being found, if that's the case you can escape the wildcard like this:
```
scp <your username>@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/dogwood_genome/analysis/<yourusername>/1_fastqc/\*html .
```

## Assembly

We use Hifiasm for genome assembly, which incorporates HiFi and Hi-C data to generate an assembly. For more information see their [documentation](https://hifiasm.readthedocs.io/en/latest/), [github](https://github.com/chhylp123/hifiasm), or [publication](https://www.nature.com/articles/s41592-020-01056-5). Output is a haplotype resolved assembly (i.e. you'll have two separate files for the contiguous haplotype 1 and 2). We don't have enough cores for everyone to run this either, but here's an example of what you could run if you were assembling your own genome.

```
## Just an example; don't run this for class
## Open up a screen session and run:
<location of hifiasm>/hifiasm \
	-o Cornus_florida_CherokeeBrave_v.3.0.0 \
	-t 40 \
	--hg-size 1541m \
	--h1 CherBrave_sp22227_S3HiC_R1.fastq.gz \
	--h2 CherBrave_sp22227_S3HiC_R2.fastq.gz \
	CherBrave_Run1_m64310e_211208_183918.fastq.gz \
	CherBrave_Run2_m54334Ue_211217_062947.fastq.gz \
	CherBrave_Run3_m54334Ue_220211_075016.fastq.gz \
	>& hifiasm_output.txt
```
* `-o` prefix for output files
* `-t` number of threads
* `--hg-size` estimated size of haploid genome
* `--h1` Hi-C forward reads
* `--h2` Hi-C reverse reads
* `input` PacBio Hifi reads (CherBrave_Run1-3)
* `>&` writes the standard output to hifiasm_output.txt

Check out [this documentation](https://hifiasm.readthedocs.io/en/latest/interpreting-output.html) for more information on the output files. Note it will output .gfa files, which are assembly graphs and will need to be converted to fasta files. This could be done by:
```
## example; don't do in class
# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.gfa \ # gfa file you want to convert
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.fasta # name you want the fasta file to be
```

## Stats on assembly 

### Hifiasm Assembly
Make a new folder in your long_read folder called 2_hifiasm.
`pwd` should output `/pickett_shared/teaching/EPP622_Fall2022/analysis/<your name>/long_read`
```
mkdir 2_hifiasm
cd 2_hifiasm
```
Hap 1 & 2 are located here: `/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/2_hifiasm`

Symbolically link hap 1 & 2 (the outputs from hifiasm)
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/2_hifiasm/*fasta .
```

Load java
```
spack load /wgx2dcw
```
Run bbmap and store the output in a .txt file (only uses 1 thread, so we should be good)
```
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.stats.txt
```
Let's take a look at the top part of the files
```
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.stats.txt
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.stats.txt
```
### 3D-DNA Assembly

As long as we have time, let's check out the scaffolded/chromosome level assembly. The chromosome level assembly was produced using Juicer and 3D-DNA. For more information about their pipeline and how to run it please see their [cookbook](https://aidenlab.org/assembly/manual_180322.pdf). There's lots of code involved, so if you are ever using their pipeline and need help, feel free to reach out, but I won't put all the code here.

Let's just check out how the final 3D-DNA assembly compares to the hifiasm assembly

The 3D-DNA assembly is here `/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/3_3d-dna`

Let's make a new folder and symbolically link the 3D-DNA hap 1 & 2 files!
```
cd ../
pwd
# should output /pickett_shared/teaching/EPP622_Fall2022/analysis/<your folder name>/long_read
mkdir 3_3d-dna
cd 3_3d-dna
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/3_3d-dna/*fasta .
```
Now run bbmap again
```
# java should already be loaded, so you don't need to load it again
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.stats.txt
```
Let's take a look at the top part of the files again
```
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.stats.txt
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.stats.txt
```