# Mapping with bowtie2

To get a list of options for bowtie2:

    bowtie2 -h

First, you have to build a database, similar to how blast works. This is done by writing:

    bowtie2-build -f file.fasta dbname

This will build a database for the "file.fasta" file with the prefix "dbname". 

To then run the bowtie2 analysis, you need to declare the database, forward and reverse libraries and what type of output. You can also added an argument to disregard unaligned reads to save space. The command for the running the bowtie2 mapping analysis is:

    bowtie2 -x dbname -1 <forward read file> -2 <reverse read file> -S <outputfile.sam> --no-unal

This can done from a script if you have multiple libraries that you can list and run in sequence. You can do this non-interactively by doing:

qsub -q <nodename> -cwd yourbowtiescript.sh -pe mpich <number of cores/slots>

Where the queue can be node0 or high_mem, for example. Also, -cwd means run from current working directory and the script where the bowtie2-runs were placed is called yourbowtiescript.sh. An example of a script is below:

    #!/bin/sh
    echo hostname`
    date
    echo "Running bowtie2 mapping"

    bowtie2 -x consensus -1 ../1_141018_BC4GVLACXX_P1354_101_1.fastq -2 ../1_141018_BC4GVLACXX_P1354_101_2.fastq -S P1354.sam --no-unal

    bowtie2 -x consensus -1 ../1_141018_BC4GVLACXX_P1355_101_1.fastq -2 ../1_141018_BC4GVLACXX_P1355_101_2.fastq -S P1355.sam --no-unal

    bowtie2 -x consensus -1 ../illumina_150Pair_Fw.fastq -2 ../illumina_150Pair_Rev.fastq -S 150Pair.sam --no-unal

    bowtie2 -x consensus -1 ../illumina_300Pair_Fw.fastq -2 ../illumina_300Pair_Rev.fastq -S 300Pair.sam --no-unal

    bowtie2 -x consensus -1 ../illumina_650Pair_Fw.fastq -2 ../illumina_650Pair_Rev.fastq -S 650Pair.sam --no-unal

    bowtie2 -x polished -1 ../1_141018_BC4GVLACXX_P1354_101_1.fastq -2 ../1_141018_BC4GVLACXX_P1354_101_2.fastq -S P1354.sam --no-unal

    bowtie2 -x polished -1 ../1_141018_BC4GVLACXX_P1355_101_1.fastq -2 ../1_141018_BC4GVLACXX_P1355_101_2.fastq -S P1355.sam --no-unal

    bowtie2 -x polished -1 ../illumina_150Pair_Fw.fastq -2 ../illumina_150Pair_Rev.fastq -S 150Pair.sam --no-unal

    bowtie2 -x polished -1 ../illumina_300Pair_Fw.fastq -2 ../illumina_300Pair_Rev.fastq -S 300Pair.sam --no-unal

    bowtie2 -x polished -1 ../illumina_650Pair_Fw.fastq -2 ../illumina_650Pair_Rev.fastq -S 650Pair.sam --no-unal

    date
    echo "Finished running bowtie2 mapping"


After bowtie is finished there will be one *.sam file for each run.
To save some space these files can be converted to the .bam format using samtools.
After conversion the bam-files can be sorted (needed for many viewing software).
Once the sorted files are created the intermediate sam and bam-file can be deleted to save space (don’t worry, the original sam can be recreated from the bam if you would need it for something else).

The whole thing would be done with these commands:
#Convert sam to bam
samtools view -Sb input.sam > output.bam

#Sort bam file by names
samtools sort -n input.bam output_sorted.bam

# Index BAM file
time samtools index output_sorted.bam

#Remove temporary files
rm input.sam
rm output.bam

For the runs we made so far there are now the following files in “/data02/tomas/skeletonema_MP/testMappning”:

150Pair_vs_consensus_name_sorted.bam
150Pair_vs_polished_name_sorted.bam
300Pair_vs_consensus_name_sorted.bam
300Pair_vs_polished_name_sorted.bam
650Pair_vs_consensus_name_sorted.bam
650Pair_vs_polished_name_sorted.bam
P1354_vs_consensus_name_sorted.bam
P1354_vs_polished_name_sorted.bam
P1355_vs_consensus_name_sorted.bam
P1355_vs_polished_name_sorted.bam

These files can be viewed in Tablet viewer for example. “http://ics.hutton.ac.uk/tablet/”

