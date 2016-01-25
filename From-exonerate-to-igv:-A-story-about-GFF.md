Exonerate is a program which will produce sequence alignments using a variety of models. In this tutorial, transcriptome data (RNA) will be aligned to DNA gene sequences that have been cut out from assembled contigs.

The exonerate user guide can be found [here](http://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate-user-guide).

First, you need to download [exonerate](http://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate) and follow the instructions for installation. When you are done, you should have the two binaries `exonerate` and `exonerate-server`. We will only be using `exonerate` here, however.

Then, we run exonerate on our datasets of interest, in our case we use the RNA reads as queries and the DNA sequences as the target for alignment. Because we want the output in GFF format so that we can look at it in igv, we have to set the output format to be in a specific way so that a certain script can convert it to a pure GFF file but more on that later. This is what our exonerate run-script will look like:

    echo "Starting exonerate runs at:"
    date
    wait

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 1 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk1.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 2 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk2.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 3 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk3.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 4 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk4.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 5 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk5.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 6 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk6.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 7 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk7.output &

    exonerate --query Both_sets_1.fasta --query Both_sets_2.fasta --target gene_cut_performed_oriented_nonbac.fasta -m est2genome --showtargetgff yes --showalignment no --ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n" --targetchunkid 8 --targetchunktotal 8 > run3_chunks/run3_exonerate_chunk8.output &

    wait
    echo "All done at:"
    date

An explanation on what all this means seems to be in order: Even though this looks like 8 different commands, we are actually just chunking the target file into 8 separate chunks so that it can run in parallel which is faster. This is specified though using `--targetchunkid <chunknumber>` and `--targetchunktotal <totalchunks>`. You can also chunk the queries by using `--querychunkid` and `--querychunktotal`. If you have relatively small files to analyse, it will be easier to just run exonerate on one processor as a single command. Don't chunk anything in that case. `-m est2genome` is the alignment model we'll be using (there are many others which can be found [here](http://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate-manual)). `--showtargetgff yes` includes a GFF dump in the output; important for what we want. `--showalignment no` disables showing a human-readable alignment in the output file. We do this to make the output file a bit smaller. `--ryo ">%qi length=%ql alnlen=%qal\n>%ti length=%tl alnlen=%tal\n"` is the "roll your own output" modifier. This will format the output in a way that enables the use of a third party script to convert the output into a "clean" GFF file.

To do that, you need to download the [process_exonerate_gff3.pl](https://github.com/hyphaltip/genome-scripts/blob/master/data_format/process_exonerate_gff3.pl) script to where you're working and run it on all your output files kind of like this:

    process_exonerate_gff3.pl -gf 2 exonerate.output1 exonerate.ouput2 > exonerate.output.gff

Note: Input all your exonerate output files (ex 1...8 if you chunked it 8 times). `-gf 2` specifies GFF version 2. Omit if you want GFF version 3.

Now you have your output in GFF format. There may be a problem if you used forward and reverse reads as your queries however: The ID:s in the GFF file end with /1 or /2 depending on whethere it came from the reverse or forward read file. We can fix this pretty quickly however by dividing the GFF file into two, one that contains the forward reads and one that contains the reverse reads. The ID:s need to be the same for igv to realise theyre the same, however:

To get forward reads:

    cat exonerate.output.gff | cut -d '"' -f2 | grep "/1$" | grep -F -f - exonerate.output.gff | sed 's/\/1//g' > exonerate.ouput_fw.gff

To get reverse reads:

    cat exonerate.output.gff | cut -d '"' -f2 | grep "/2$" | grep -F -f - exonerate.output.gff | sed 's/\/2//g' > exonerate.ouput_rev.gff

These two files are the final result that you can mount as two different lanes in igv along with a bam-file if you want to do that. It will work since the read names are now the same.

If you want to add something to this tutorial, feel free to do so. If you have comments, just contact me.

/Alvar