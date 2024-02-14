12-02-024:
#1 Downloaded Arabidopsis genome
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
#2 The genome was compressed i.e. it was in .gz format. Decompressing it using gunzip/gzip
gunzip TAIR10_chr_all.fas.gz
gzip -d TAIR10_chr_all.fas.gz
#3 Counted the number of chromosomes in the genomes
grep ">" TAIR10_chr_all.fas
#4 Downloaded the Arabidopsis protein sequence
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
#5 Installed 'spack'
export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh
#6 Loaded 'Blast' and 'Diamond'
spack load blast (to see lists named blast: spack list blast)
spack load diamond (to know installed version: spack find -v diamond)
#7 Downloaded the zebrafish protein sequence
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
#8 Created blast database after unzipping the protein sequence
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out prot_blastdatabase
#9 Compared 'mgProteome.fasta' file(from Lab_1) to the zebrafish blast database
blastp -query ../Lab_1/EPP531_DATA/mgProteome.fasta -db zebrafish.1.protein.faa -out zebraVSmg.txt
#10 Created diamond database for zebrafish protein sequence
diamond makedb --in zebrafish.1.protein.faa -d prot_diamonddatabase
#11 Compared Arabidopsis protein sequence to the zebrafish diamond database
diamond blastp -d prot_diamonddatabase.dmnd -q Araport11_pep_20220914 -o zebraVSarab.txt
[Error: Loading query sequences... Error: Error reading input stream at line 333236: Invalid character ( ) in sequence]
So, deleted line 333236 using code and created new file named new_Araport11: sed '333236d' Araport11_pep_20220914 > new_Araport11
Rerun code for new file: diamond blastp -d prot_diamonddatabase.dmnd -q new_Araport11 -o zebraVSarab.txt