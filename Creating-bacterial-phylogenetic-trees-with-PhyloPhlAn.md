PhyloPhlAn is a program that can be used to generate bacterial phylogenetic trees out of your genomes. It includes a large number of bacterial genomes by default which you can add to with your own sequences or create a new tree using only your own sequences. Unfortunately, its design is somewhat user unfriendly, requiring some messing around for it to work the way you want.

Since there are hard-coded locations for where the input and output goes, you will need to download the program you a location you have absolute rights over such as for example home folder.

Download:

`wget https://bitbucket.org/nsegata/phylophlan/get/default.tar.gz`

then unpack:

`tar -zxf default.tar.gz`

Now you need to make sure you have the required versions of the external dependencies. Albiorix has the wrong versions of usearch and FastTree first in $PATH. Lets first fix usearch. Unless do not already have one, create a directory in your home that lies first in $PATH:

`mkdir ~/bin`

Then go into your `~/.bashrc` with a text editor and put `~/bin:` immediately after `export PATH=`

Now, copy the correct version of usearch into your prioritised directory:

`cp /usr/local/bin/usearch5.2.236_i86linux32 ~/bin`

Now to fix FastTree:

    cd ~/bin
    wget http://www.microbesonline.org/fasttree/FastTree
    source ~/.bashrc

You should now have all the dependencies sorted.

If the genome you want to put into a tree is in fasta DNA format, you need to convert it into a multi-sequence amino acid format (.faa). This can be done with prodigal:

    prodigal -i <genome.fasta> -a <genome.faa>

Then, you need to put your `genome.faa` the input directory in the phylophlan installation directory. If you have several genomes, just put them in the same place. It should look something like this:

    ~/phylophlan/input/job_name/genome.faa