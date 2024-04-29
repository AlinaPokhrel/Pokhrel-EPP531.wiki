BRAKER
Input files for BRAKER3
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
```
Download the [orthoDB](https://academic.oup.com/nar/article/51/D1/D445/6814468) protein database for plants.
```
wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz
```

Decompress the file
```
gunzip Viridiplantae.fa.gz
```
Set the path for BRAKER and AUGUSTUS config files
```
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```
Set path for AUGUSTUS config file in singularity interactive shell
```
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```
Make a new directory for BRAKER
```
mkdir braker_hap1
```
Script for running BBRAKER
```
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```
Check the stats on gff3 file
```
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'
```
Run BUSCO on the protein fasta file


## EnTAP
Create new directory for EnTAP
```
mkdir EnTAP
```
Softlinking the brakerr.aa file to the current directory
```
ln -s /pickett_sphinx/projects/EPP531_AGA/hkaur3/genome_annotation-redbud/braker/braker_hap1
```

Rename the BRAKER protein file-because BRAKER gives the same name for the output file
```
mv braker.aa Ccanadensis_protein_hap1.fasta
```
Softlink the protein file to EnTAP directory
```
ln -s path_to/Ccanadensis_protein_hap1.fasta .
```
Required dependencies for EnTAP
```
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder
```
Run EnTAP
```
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
```