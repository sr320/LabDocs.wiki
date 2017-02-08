Here are general guidelines for analysis of data dependent acquisition acquired mass spectra (or, shotgun proteomics). @Ellior2 will be following these steps, Laura and Yaamini will be doing something slightly different and should see notes on DIA analysis.
1. Search files against a protein sequence database using Comet. 
You will need: 

- Comet installed and an appropriate comet.params file

- Your raw experimental files (excluding blanks and QCs) in one directory

- a protein sequence fasta file that you expect is a good match to your acquired data

I usually soft link my files to a specific search directory (link -s). The comet.params file must be in the same directory. Make sure your parameters reflect the type of data you have and that the database path is correct. More details can be found on the UWPR website. It is good practice to include a decoy search.
If searching all files in the directory, you can simply type: runCometQ *.raw


---
2. Calculate statistics associated with peptide and protein IDs using the Trans Proteomic Pipeline (Peptide and Protein Prophet). 
What you will need:

- TPP installed

- pep.xml search results from Comet
I usually run TPP in the same directory as my Comet searches. You need to run it on each file individually, but each analysis is relatively fast.
I use a p-value cut-off for my peptide probability of 0.9, but this can be changed depending on what you want.
For each file, run: xinteract -p0.9 -OAp -dDECOY_ -N[file name without pep.xml] file name.pep.xml

3. [ABACUS](http://onlinelibrary.wiley.com/doi/10.1002/pmic.201000650/abstract) will correlate protein inferences across your sample files so that a single protein will be associated with each peptide.
You will need:

- [ABACUS installed](https://sourceforge.net/projects/abacustpp/files/)

- interact -....pep.xml files from TPP

- An Abacus parameters file

Example usage be found on the [UWPR tools page](http://proteomicsresource.washington.edu/protocols06/Abacus/) (note: the usage is specific to UWPR and may not be directly applicable to our usage). Once ABACUS runs, you will have a .tsv file with all your files joined together and corresponding spectral counts and normalized spectral abundance factor (NSAF), which will be your proxy for protein abundance.