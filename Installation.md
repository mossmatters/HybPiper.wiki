#**HybPiper Installation**

Clone the HybPiper repository from GitHub:

`git clone https://github.com/mossmatters/HybPiper.git`


#Dependencies
* Python 2.7 or later (to use the argparse module for help documents)
* [BIOPYTHON 1.59 or later](http://biopython.org/wiki/Main_Page) (For parsing and handling FASTA and FASTQ files)
* [EXONERATE](http://www.ebi.ac.uk/~guy/exonerate/) (For aligning recovered sequences to target proteins)
* [BLAST command line tools](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) (Aligning reads to target protiens)
* [SPAdes](http://bioinf.spbau.ru/en/spades) (Assembling reads into contigs)
* [GNU Parallel](http://www.gnu.org/software/parallel/) (Handles parallelization of searching, assembling, and aligning)

*Required for BWA version of the pipeline and for the intron and depth calculation scripts*:

* [BWA](http://bio-bwa.sourceforge.net/) (Aligns reads to target nucleotide sequences)
* [samtools](http://www.htslib.org/) (Read/Write BAM files to save space).

**NOTE:** A previous version of the pipeline required Velvet and CAP3 for assembly. These have been unreliable at assembling individual genes, and SPAdes has replaced them.

---
#Setup
##Install the dependencies.
Normal installations are fine for most tools, as long as they are in your `$PATH`. Here are some tips on installing individual tools. Your mileage may vary!

###Python and BioPython 
The [Anaconda distribution](https://www.continuum.io/downloads) may be easiest to use and install. If you use Anaconda, installing BioPython is as easy as:

`conda install biopython`

Or with a plain installation of Python and the pip package manager:

`pip install biopython` or `sudo pip install biopython`

###BLAST 
The BLAST command-line tools may be downloaded as pre-compiled binaries from the NCBI website (see above), and the binaries should be in your `$PATH`.

###Spades 
If you download pre-compiled binaries, make sure that the contents of `spades/bin` and `spades/share/spades` are in your `$PATH`

For GNU Parallel, you will have to accept the "license" before you are able to use the tool as part of HybPiper. From the command line run:

`parallel --bibtex`

This will display citation information on GNU Parallel. You remove the message by typing `will cite` and hitting enter.

###MACOSX installation notes

Both Exonerate and SPAdes require zlib. Installation of libraries can be messy, so on MacOSX, perhaps the easiest way to install Exonerate is with homebrew: http://brew.sh/

Install homebrew, and then "tap" the science repository:

	brew tap homebrew/science

Now install exonerate:

	brew install exonerate

Homebrew will install zlib as part of the dependencies for exonerate. 

You can also install most of the other tools this way:

	brew install bwa
	brew install samtools
	brew install spades
	brew install blast
	brew install parallel

I have also found that on some systems (typically after the El Capitan update), Spades may fail with an "image not found" error. If this happens, the most reliable fix is to use homebrew to install the most recent version of GCC:

`brew install gcc`

Also make sure that the homebrew directory, `/usr/local/bin` is first in your $PATH in your `.bash_profile`.

##Check installation

You can check the installation by executing the `reads_first.py` script with the `--check-depend` flag.
