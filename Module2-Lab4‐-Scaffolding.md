### Running Juicer
```
mkdir Juicer
cd Juicer/
```
#Hap 1
```
mkdir hap1
cd hap1/
```
```
mkdir references
cd references/
```
```
ln -s ln -s /pickett_sphinx/projects/EPP531_AGA/Pokhrel/MT_CP_removal/assembly_finalfiltered.fasta.
```
```
spack load /be6uuqp
```
```
bwa index assembly_finalfiltered.fasta
```
```
cd ../
```
```
mkdir restriction_sites
cd restriction_sites/
```
```
python /pickett_shared/software/juicer-1.6/misc/generate_site_positions.py DpnII filteredsassafrass_hap1.p_ctg ../references/assembly_finalfiltered.fasta
```
```
awk 'BEGIN{OFS="\t"}{print $1, $NF}' filteredsassafrass_hap1.p_ctg_DpnII.txt > filteredsassafrass_hap1.p_ctg_DpnII.chrom.sizes
cd ..
```
```
mkdir fastq
cd fastq/
```
```
ln -s /pickett_sphinx/projects/EPP531_AGA/Pokhrel/HiFiasm_troubleshoot/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/Pokhrel/HiFiasm_troubleshoot/salbidum01_1334141_S3HiC_R2.fastq.gz .
cd ..
```
Running bash script
```
bash /pickett_shared/software/juicer-1.6/AWS/scripts/juicer.sh \
        -g filteredsassafrass_hap1.p_ctg \
        -D /pickett_shared/software/juicer-1.6/AWS/ \
        -t 10 \
        -d /pickett_sphinx/projects/EPP531_AGA/Pokhrel/Juicer/hap1/ \
        -z ./references/references/assembly_finalfiltered.fasta \
        -p ./restriction_sites/filteredsassafrass_hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/filteredsassafrass_hap1.p_ctg_DpnII.txt
```
