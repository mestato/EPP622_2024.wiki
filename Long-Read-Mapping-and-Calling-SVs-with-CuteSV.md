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

Index genome
```
minimap2 -x  map-hifi -d fortune.mmi fortune_primary_v1.4.0.fasta
```

Run read mapping
```
minimap2 -ax map-hifi -t 10 /pickett_flora/projects/citrus_pangenome/analysis/variant_calling/raw_data/reference/fortune.mmi /pickett_flora/projects/citrus_pangenome/analysis/variant_calling/raw_data/Australasica_ccs_consensus.fastq > Australasica.sam
```
 
Convert sam to sorted bam , delete sam
```
samtools view -bS Australasica.sam > Australasica.bam

```

Get alignment stats
```
samtools flagstat Australasica.bam
conda install qualimap
qualimap bamqc -bam Australasica_with_rg_sorted.bam -outdir stats -nt 5 --java-mem-size=16G
```

## Call SVs with CuteSV

Create directory

Install CuteSV
```
conda install -c bioconda cutesv
```

Run CuteSV with pacbio HIFI recommended options
```
cuteSV <sorted.bam> <reference.fa> <output.vcf> <work_dir>
--max_cluster_bias_INS		1000
	--diff_ratio_merging_INS	0.9
	--max_cluster_bias_DEL	1000
	--diff_ratio_merging_DEL	0.5
```
Get SV stats

## Visualize with IGV