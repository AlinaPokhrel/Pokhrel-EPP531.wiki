# The raw Hi-Fi and Hi-C data were symbolically linked to the current directory:
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .

ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
# A bash script was created for a command used to add a directory to the system's PATH environment variable; after running this command, any executables located in the '/pickett_shared/software/apptainer_unprivileged/bin/' directory will be accessible from anywhere in the terminal session without needing to specify the full path to the executable:
export PATH=$PATH:export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/  
# Applying the changes: this command tells the current shell session to read and execute the commands in the '.bashrc' file, thereby applying any changes made to the file immediately.
source ~/.bashrc
# Testing the LongQC: this command used the apptainer tool to execute longQC.py script within a Singularity container named 'longqc_latest.sif' while binding the current directory to the container and it's asling for the version of the longQC.py script
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
---LongQC 1.2.1
# Running longQC
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
