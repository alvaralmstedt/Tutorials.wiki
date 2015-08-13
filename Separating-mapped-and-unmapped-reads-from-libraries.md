Edit: We made a script to automate this whole process. It is available [here](https://github.com/alvaralmstedt/shell_scripts/blob/master/mapping_filtering.sh).

First, make sure you have mapped your reads against a reference sequence(s). To find you how to do this with bowtie2, you can look [here](https://github.com/alvaralmstedt/Tutorials/wiki/Bowtie2-mapping). Make sure you run the mapping without the `--no-unal` flag (if you use bowtie2), as you need the unaligned reads present in the sam file.

When you have your sam/bam files, they need to be separated into two; one with the mapped reads and one with the unmapped reads. To do this, use the following two commands:

If you have bam files:

    samtools view -F4 sample.bam > sample.mapped.sam
    samtools view -f4 sample.bam > sample.unmapped.sam

Or if you have sam files:
 
    samtools view -S -F4 sample.sam > sample.mapped.sam
    samtools view -S -f4 sample.sam > sample.unmapped.sam

These commands will look in the bam/sam file and extract reads depending on what is in column 4 in every line. Unmapped reads have “0” and mapped reads will have some other bigger number. `-f4` will check for this “0” while `-F4` will do the inverse, similar to the `-v` flag in grep.

When you have separated your sam files, you will want to make lists of the read names. 
To make these lists from the sam files:

    cut -f1 non_mappers1.sam | sort | uniq > non_mappers1_ids.lst

These lists will be used to pull out the correct reads from the original libraries so that you have your mapped and unmapped data separated and in fastq format. To do this, we will use a script called seqtk, availible [here](https://github.com/lh3/seqtk). Note: be careful not to run this script too many times in parallel as it can be very memory hungry. Okay, so to run the script we will do something like this:

    seqtk subseq library1.forward.fastq non_mappers1_ids.lst > forward_non_mappers.fastq

    seqtk subseq library1.reverse.fastq non_mappers1_ids.lst > reverse_non_mappers.fastq

..
etc..

Do this for both forward and reverse for both mappers and non_mappers. And there you have it! Fastq files separated depending on whether they mapped to your reference or not.

To see how many reads are in your resulting fastq files, you can grep for pluses in them:

    grep -c "+" forward_non_mappers.fastq > read_count.txt

If there is anything missing, feel free to add.
/Alvar
