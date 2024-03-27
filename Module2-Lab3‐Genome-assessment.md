## Removal of chloroplast and mitochondrial genomes from assembly
```
mkdir MT_CP_removal
cd MT_CP_removal

spack load minimap2
```
### 1. Got the filtered assembly after the removal of chloroplast sequences from Django (symbolically linked to the current directory) 
### 2. Mapped the filtered assembly to mitochondrial genome; used Camphor mitochondrial genome (GenBank: PP098734.1): set the output as FinalAlignment.paf
```
minimap2 -t 5 -x asm5 camphor_mt Sassafras_V1.0_with_Hi- 
C_90x_1700_0.4_harleen.hic.hap1.p_ctg.filtered.fasta > FinalAlignment.paf
```
### 3. Find and remove the list of mapping scaffolds
Copy the python script to current directory to find and remove scaffolds
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
```
Find the list of mapping scaffolds
```
python3 find_scaffolds_by_paf_coverage.py FinalAlignment.paf > FinalAlignment_list.txt
```
Remove the mapping contigs
```
python remove_contigs_by_name.py FinalAlignment_list.txt assembly_finalfiltered.fasta
```
### 4. Rerun the busco for genome quality assessment
```
busco -i /pickett_sphinx/projects/EPP531_AGA/Pokhrel/MT_CP_removal/assembly_finalfiltered.fasta -m genome -l embryophyta -c 5 -o ./MT_CP_removal/busco_finalresults
```
Busco results:
<img width="1512" alt="Screenshot 2024-03-27 at 1 19 46 AM" src="https://github.com/AlinaPokhrel/Pokhrel-EPP531/assets/158349507/f071ff89-dd7f-4cd5-822f-1b82c27b70d2">
