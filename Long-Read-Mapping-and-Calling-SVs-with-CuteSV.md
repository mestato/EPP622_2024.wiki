## Map Reads with Minimap2

Create directory and link to reference genome and read files
```
cd /lustre/isaac/proj/UTK0318/dogwood_genome/<yourusername>
mkdir 2_minimap2
cd 2_minimap2
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr.fasta
```

Install minimap2

```
conda create -n minimap2 bioconda::minimap2
conda activate minimap2
```

We are going to skip indexing the genome explicity (minimap2 will do it on the fly), but if you are going to run minimap2 on the same genome more than once it saves times to index once and save that index to a file. 

Run read mapping
```
#!/bin/bash
#SBATCH -J minimap2 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 05:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mstaton1@utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 10 AppSpring_1.0.0_Hap1.Chr.fasta CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
```
 
Convert sam to sorted bam , delete sam. Samtools is part of the module system, so we don't have to install it. 
```
#!/bin/bash
#SBATCH -J samtools
#SBATCH --nodes=1
#SBATCH --cpus-per-task=3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem=13G

module load samtools
samtools sort -m 4G -@ 3 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
```

Get alignment stats
```
conda install qualimap
qualimap bamqc -bam Australasica_with_rg_sorted.bam -outdir stats -nt 5 --java-mem-size=16G
```

## Call SVs with CuteSV

Create directory
```
mkdir 3_cutesv
cd 3_cutesv
ln -s ../2_minimap2/CherBrave_Run1.bam
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr.fasta
```

Install CuteSV
```
conda create -n cutesv bioconda::cutesv
conda activate cutesv
```

Run CuteSV with pacbio HIFI recommended options
```
#!/bin/bash
#SBATCH -J cutesv 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 05:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mstaton1@utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
# Create output directory if it doesn't exist
mkdir -p cuteSV_tmp

cuteSV \
--max_cluster_bias_INS 1000 \
--diff_ratio_merging_INS 0.9 \
--max_cluster_bias_DEL 1000 \
--diff_ratio_merging_DEL 0.5 \
--threads 10 \
CherBrave_Run1.bam \
AppSpring_1.0.0_Hap1.Chr.fasta \
CherBrave_Run1.vcf \
./cuteSV_tmp

```

the last four arguments of cuteSV are: <sorted.bam> <reference.fa> <output.vcf> <work_dir>


Get SV stats

## Visualize with IGV