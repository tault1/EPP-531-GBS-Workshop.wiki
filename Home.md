Welcome to the EPP-531-GBS-Workshop wiki!

# Homework from the GBS Workshop

## Homework 1

Following log into centaur, make a directory with username-hw within the analyses directory of EPP531_May2022.

```
cd /pickett_shared/teaching/EPP531_May2022/analyses/

mkdir tault1-hw

cd tault1-hw
```

I then went to the raw data file in EPP531_May2022 to determine the file name for my assigned dataset "SRR6922294" from GA.

```
cd ../../raw_data/Solenopsis_invicta/

ls
```

The file for the dataset was determined to be named "SRR6922294_1.fastq". Therefore, I went back into the "tault1-hw" directory and soft linked to this assigned dataset "SRR6922294" from GA. The `ls` command was used to determine successful softlink by presence of the file in the directory with blue text.

```
cd ../../analyses/tault1-hw/

ln -s ../../raw_data/Solenopsis_invicta/SRR6922294_1.fastq

ls 
```

To run fastqc, it was first loaded using spack. A new directory for results was made within the tault1-hw directory. Fastqc was run placing the output in the new results directory.

```
spack load fastqc

mkdir results

fastqc -t 6 -o results SRR6922294_1.fastq
```

To confirm the results were output as expected, I went into the results directory to identify the html and zip files. 

```
cd results/

ls
```

The two results files were then copied into the fastqc directory of the original Solenopsis_invicta directory and copying was confirmed by using the `ls` command to view the files in the directory.

```
cd ../../../raw_data/Solenopsis_invicta/fastqc/

scp tault1@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/tault1-hw/results/SRR6922294_1_fastqc.html .

scp tault1@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/tault1-hw/results/SRR6922294_1_fastqc.zip .

ls
```

## Homework 2

I first created a bwa directory within my results directory and made the genome index directory within the bwa directory for the reference genome.

```
cd /pickett_shared/teaching/EPP531_May2022/analyses/tault1-hw/results/
mkdir bwa
cd bwa/
mkdir Solenopsis_genome_index
cd Solenopsis_genome_index
```

I soft linked the reference genome into the index directory then soft linked the original fastq file to the bwa directory. 

```
ln -s /pickett_shared/teaching/EPP531_May2022/reference_genome/Solenopsis_invicta/Solenopsis_invicta.UNIL_Sinv.3.0.dna.toplevel.fa* .
cd ../
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/tault1-hw/SRR6922294_1.fastq .
```

I then loaded bwa program and ran the alignment
```
spack load bwa 
spack load samtools@1.9%gcc@8.4.1
bwa mem -t 6 Solenopsis_genome_index/TSolenopsis_invicta.UNIL_Sinv.3.0.dna.toplevel.fa SRR6922294_1.fastq | samtools view -bSh | samtools sort -@ 6 -o SRR6922294_sorted.bam
```