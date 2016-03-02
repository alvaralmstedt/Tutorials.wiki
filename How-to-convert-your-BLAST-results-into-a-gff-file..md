If you want to view your blast output as for example a track in igv, you can covert the result into a gff file by using the [blast_to_gff.py](https://github.com/alvaralmstedt/py_scripts/blob/master/blast_to_gff.py) script. However, in order to get the correct blast output format, you should use the wrapper I wrote for it which can be found [here](https://github.com/alvaralmstedt/shell_scripts/blob/master/blast_to_gff_wrapper.sh). This will automatically run the blast for you (blastn, tblastn or blastx currently supported) and convert the output to gff format.

You will need to download both scripts and put them in your `$PATH`. Then, simply run `blast_to_gff_wrapper.sh` as you would you blast analysis:

    blast_to_gff_wrapper.sh -q query_file -d database_file -p tblastn -l -o output_file.tblastn

This will produce the output file `output_file.tblastn.gff`. 

Below are the options available for `blast_to_gff_wrapper.sh`:

    -h	:	Help. What you are reading now.
    -q	:	Query. Put the path to your query fasta here.
    -d	:	Database. Put the path to your blast database here.
    -o	:	Output. Put the name or path and name to your output location here.
    -p	:	Program. Currently only confirmed to work with tblastn 
		    but others should work too.
    -t	:	Threads. Number of threads/processors you want the blast analysis to 
			run on. (Default: 1)
    -l	:	Long. Puts additional information like stop, start
			and name of query, frame, bitscore; in the notes field
			of the gff file. 
			This will increase the result file size significantly.
    -k  :   Keep. This will keep the intermediate blast output. Otherwise
            it will be deleted, only saving the gff.

If you have trouble getting it to work, please email me at alvar.almstedt@gmail.com