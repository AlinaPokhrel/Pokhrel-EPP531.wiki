Create new directory
```
mkdir 3D-DNA
cd 3D-DNA
```
Link the Fasta and Juicer output.
Juicer output
```
ln -s /pickett_sphinx/projects/EPP531_AGA/hkaur3/Juicer/aligned/merged_nodups.txt .
```
Reference fasta
```
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/references/assembly-CP_filtered.fasta.filtered .
```
Load Parallel
```
spack load /acgsl7y
```
Run 3D-DNA
```
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh assembly-CP_filtered.fasta.filtered merged_nodups.txt

or

bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh --editor-repeat-coverage 8 --editor-coarse
```