Guidelines for analysis of data dependent acquisition acquired mass spectra (or, shotgun proteomics). 

---
### 1) Convert mass spec (MS) .raw files .mzXML files for use in Comet
  - Linux only
  - Requires wine
  - Requires [ReAdW](); this is part of the [Trans-Proteomic Pipeline (TPP) package](http://tools.proteomecenter.org/wiki/index.php?title=Software:TPP).
Example of code:    
```
for file in *.raw
    do
    no_path=${file##*/}
    no_ext=${no_path%.raw}
    WINEPREFIX=~/.wine32 wine ReAdW.2016010.msfilereader.exe "$file" "$no_ext".mzXML
    done
```

Explanation:

Runs a for loop that looks for any ```.raw``` files in the current directory.

```no_path=${file##*/}``` - This removes the path from the current .raw file and stores it in the variable called ```no_path```

```no_ext=${no_path%.raw}``` - This removes the ```.raw``` extension from the filename stored in the ```no_path``` variable. It saves this extension-less filename in a new variable called ```no_ext```.

```WINEPREFIX=~/.wine32 wine ReAdW.2016010.msfilereader.exe "$no_ext".mzXML``` - Calls the ```wine``` program to run the ```ReAdW``` program. Operates on the current file (```$file```), and writes the output to a new file using the value stored in the variable ```$no_ext``` and appends a new extension, ```.mzXML```

---

### 2) Search files against a protein sequence database using Comet. 

For this step you will need three items:

- A protein database for your target organism, i.e. Crassostrea gigas proteome (contigs.fasta.transdecoder.pep) with the addition of three contaminant files (contam.other, contam.human, and contam.bovin).

- .mzXML files in one directory (excluding blanks and QCs)

- A comet.params files which I downloaded from this website. I chose the comet.params.high-low high res MS1 and low res MS2 e.g. Velos-Orbitrap.

All these files need to be in the same directory. Comet will produce pep.xml files for all your samples.

Example code to conduct  searches:

`!/home/shared/comet/comet.2016012.linux.exe -PPcomet.params.high-low -Dcontigs_contam.fasta.transdecoder.pep 20161205_Sample_*.mzXML`


Notes: Make sure your parameters reflect the type of data you have and that the database path is correct. More details can be found on the UWPR website. It is good practice to include a decoy search.
If searching all files in the directory, you can simply type: runCometQ *.raw


---
### 3) Calculate statistics associated with peptide and protein IDs using the Trans Proteomic Pipeline (Peptide and Protein Prophet). 
What you will need:

- TPP installed
- pep.xml search results from Comet

Notes: Commonly run TPP in the same directory as my Comet searches. You need to run it on each file individually, but each analysis is relatively fast. Common to use p-value cut-off for peptide probability of 0.9, but this can be changed depending on what you want. For each file, run: `xinteract -p0.9 -OAp -dDECOY_ -N[file name without pep.xml] file name.pep.xml`

---

### 4) [ABACUS](http://onlinelibrary.wiley.com/doi/10.1002/pmic.201000650/abstract) will correlate protein inferences across your sample files so that a single protein will be associated with each peptide.
You will need:

- [ABACUS installed](https://sourceforge.net/projects/abacustpp/files/)

- interact -....pep.xml files from TPP

- An Abacus parameters file

Example usage be found on the [UWPR tools page](http://proteomicsresource.washington.edu/protocols06/Abacus/) (note: the usage is specific to UWPR and may not be directly applicable to our usage). You can change the output format so that the file is formatted for use in Qspec (the subsequent step). To do this, change this line in the Abacus parameters file:
```output=Default``` to ```output=ProtQspec``` (per the [Abacus Google Group thread](https://groups.google.com/forum/#!topic/abacus-support/-KbwDlRA284)).
Once ABACUS runs, you will have a .tsv file with all your files joined together and corresponding spectral counts and normalized spectral abundance factor (NSAF), which will be your proxy for protein abundance.


---
via Rhonda

Data processing steps after Mass Spectrometry

I carried out all of my data processing by using ssh to remote login to Emu in the Roberts Lab. The following programs were installed to run the DDA proteomics analyses: Comet, Trans Proteomic Pipeline (Peptide and Protein Prophet), and Abacus. To use Jupyter Notebook to document my progress I tunnelled into Emu using the following procedure:

Open a Git Bash terminal locally and enter the following code:
ssh -N -L localhost:8000:localhost:7000 srlab@128.95.149.195

Enter password when prompted

Terminal is active but it won’t return any command prompt. You have created a tunnel into Emu. To start ipython on Emu

Open a new Git Bash terminal, but keep the first one open.

Enter ssh srlab@128.95.149.195

Enter password when prompted

Enter ipython notebook --no-browser --port=7000

Now you are remotely logged into Emu and have started ipython without the browser.

Open a browser locally and enter localhost:8000

This will open Jupyter in your browser on the Emu machine. It will prompt you for the token which you can find in the second Git Bash terminal you opened.

1) The MS creates .raw files (which I stored on Owl) and to run peptide searches in Comet you should convert the files into .mzXML files. I saved these files in a local directory on Emu. I did this for all my files by running the following code:

for file in ~/Documents/rhonda2016oyster/trochophora/C_gigas_proteome2016/20161205Sample*.raw do no_path=${file##*/} no_ext=${no_path%.raw} WINEPREFIX=~/.wine32 wine ReAdW.2016010.msfilereader.exe "no_ext".mzXML done

See Jupyter notebook

2) Next you will run a program called Comet which will search your .mzXML files against a protein sequence database. For this step you will need three items:

A protein database for your target organism, in my case a Crassostrea gigas proteome (contigs.fasta.transdecoder.pep) with the addition of three contaminant files (contam.other, contam.human, and contam.bovin). I added the contaminant files using the following code:
!cat contam.bovin contam.human contam.other contigs.fasta.transdecoder.pep > contigs_contam.fasta.transdecoder.pep

Your .mzXML files in one directory (excluding blanks and QCs)

A comet.params files which I downloaded from this website. I chose the comet.params.high-low high res MS1 and low res MS2 e.g. Velos-Orbitrap.

All these files need to be in the same directory. Comet will produce pep.xml files for all your samples.

I used the following code to conduct my searches:

!/home/shared/comet/comet.2016012.linux.exe -PPcomet.params.high-low -Dcontigs_contam.fasta.transdecoder.pep 20161205_Sample_*.mzXML

See Jupyter notebook

3) Next I calculated statistics associated with the peptide to protein matches using Trans Proteomic Pipeline (TPP). I used a p-value cut off of 0.9. I used the pep.xml files for this step and kept everything in the same directory. this step will create a series of interact- files for each of your pep.xml files. The following code was used:

!/usr/tpp_install/tpp/bin/xinteract -dDECOY_ -N20161205_sample_1 20161205_sample_1.pep.xml -p0.9 -OAp

See Jupyter notebooks 1 2 3 4

4) Abacus correlates protein inferences across my sample files so that a single protein can be associated with each peptide. The output will be a compiled single .tsv file with corresponding spectral counts and normalized spectral abundance factor (NSAF) which is a proxy for protein abundance.

I used the following code:

!/usr/tpp_install/tpp/bin/ProteinProphet interact*.pep.xml interact-COMBINED.prot.xml

I made an Abacus parameter file

And used this code in the bash window:

java -Xmx16g -jar /home/shared/abacus/abacus.jar -p ~/Documents/rhonda/Abacus_parameters.txt

See Jupyter notebook

5) The next step will involve the Qspec spectral counter which is a web-based program found here. Input files need to be in .txt file format. This program finds differntially abundant proteins by giving you a log fold change and z-statistic for each protein. A protein is generally considered significant if it has a log fold change of at least absolute value of 0.5 and a z-stat of at least absolute value of 2.

Written on February 5, 2017
  

---
via Rhonda's paper
Mass Spectrometry and Bioinformatics
We used shotgun proteomics, a gel-free data-dependent method using high performance liquid chromatography (HPLC) and tandem mass spectrometry (MS/MS) to identify larval mortality protein biomarkers. This technique was pioneered for the application in Pacific oysters in the Roberts lab at the University of Washington and published in Timmins-Schiffman et al 2013 and 2014. Resulting peptides were analyzed using the high resolution and accurate Orbitrap Fusion Lumos Mass Spectrometer at the University of Washington Proteomics Resource. The raw files were searched against a Pacific oyster protein database using Comet (Eng et al. 2012). The Trans Proteomic Pipeline (Eng et al. 1994; Eng et al. 2008) was used to calculate statistics associated with peptide to protein matches (p-value cut-off for peptide probability used was 0.9). We used Abacus (Fermin et al. 2011) to correlate protein inferences across samples and obtain a single protein identification for each peptide. Using Qspec (Choi et al. 2008) we identified differentially expressed proteins between living and dying oyster seed.