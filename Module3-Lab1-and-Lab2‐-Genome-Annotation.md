### RepeatModeler and RepeatMasker
### Dependencies Needed
#Prerequisites: Perl 5.8.0 or higher, Python 3.
#Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)
#Softwares: [Tandem Repeat Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF), [RECON](http://eddylab.org/software/recon/), [RMBlast](https://www.repeatmasker.org/rmblast/), [GenomeTools](https://genometools.org/), [LTR_retriever](https://github.com/oushujun/LTR_retriever), [MAFFT](https://mafft.cbrc.jp/alignment/software/), [CD-HIT](https://sites.google.com/view/cd-hit), [NINJA](https://github.com/TravisWheelerLab/NINJA)
#Search Engine: Will use BLAST.
#Core Softwares: [RepeatMasker](https://www.repeatmasker.org/RepeatMasker/), [RepeatModeler](https://www.repeatmasker.org/RepeatModeler/)
Input Data: Redbud Genome
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```
## Building Database
### Load the right Perl
```
spack load /ajwoixl
```
```
/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```
## RepeatModeler
```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```
## Merge All the repeat libraries
```
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta /pickett_sphinx/projects/EPP531_AGA/hkaur3/genome_annotation-redbud > Redbud_totalRepeatLib.fa
```
## RepeatMasker
### Mask our genome
```
/pickett_shared/software/RepeatMasker/RepeatMasker \
-lib Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_chr_all.fasta \
>& Redbud_1.0.0_RMasker.out
```
Download RNAseq Data from NCBI
Make a SRR-accession list .txt file

ERR706845
SRR1909126
SRR1909127
SRR957672
Downloading SRAs from NCBI
```
spack load sratoolkit

for i in $(cat srr_accessions.txt);
do
    prefetch $i && fasterq-dump $i
done
```
Merged all the fastq files in their respective pairs and compressed them i.e. single-ends together and paired-ends together

STAR index the masked genome

Copy/softlink the masked genome to current directory
```
cp /pickett_sphinx/projects/EPP531_AGA/Pokhrel/Mapping/Redbud_Genome_Hap2.fasta.masked
```
Run STAR
```
spack load star
STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeSAindexNbases 13 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3
```
STAR Mapping RNAseq Data
```
STAR \
        --genomeDir Hap1 \
        --readFilesIn Redbud_rnaseq_1.fastq.gz Redbud_rnaseq_2.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \

>& star_hap1.out
```