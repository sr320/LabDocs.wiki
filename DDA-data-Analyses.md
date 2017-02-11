Guidelines for analysis of data dependent acquisition acquired mass spectra (or, shotgun proteomics). 

> Instructions are specifically written for use on the Roberts Lab computer called Emu. Emu runs Linux (Ubuntu 16.04LTS).
> Currently only the following steps have been validated: Step 1, Step 2a, Step 3.

---
### 1) Convert mass spec (MS) .raw files to .mzXML files for use in Comet


  - Requires wine
  - Requires [ReAdW](http://tools.proteomecenter.org/wiki/index.php?title=Software:ReAdW).    


Examples of code:    

```
WINEPREFIX=~/.wine32 ReAdW.2016010.msfilereader.exe \
20161205_Sample_1.raw \
20161205_Sample_1.mzXML	
```

```
for file in *.raw
    do
    no_path=${file##*/}
    no_ext=${no_path%.raw}
    WINEPREFIX=~/.wine32 ReAdW.2016010.msfilereader.exe "$file" "$no_ext".mzXML
    done
```

Explanation:

```for file in *.raw``` - Runs a for loop that looks for any ```.raw``` files in the current directory. Each file is stored in the variable called ```file```.

```no_path=${file##*/}``` - This removes the path from the current .raw file and stores just the filename in the variable called ```no_path```

```no_ext=${no_path%.raw}``` - This removes the ```.raw``` extension from the filename stored in the ```no_path``` variable. It saves this extension-less filename in a new variable called ```no_ext```.

```WINEPREFIX=~/.wine32 ReAdW.2016010.msfilereader.exe "$file" "$no_ext".mzXML``` - Calls the ```wine``` program to run the ```ReAdW``` program. Operates on the current file (```$file```), and writes the output to a new file using the value stored in the variable ```$no_ext``` and appends a new extension, ```.mzXML```

---

### 2) Search files against a protein sequence database using Comet. 

For this step you will need three items:

- A protein database for your target organism, i.e. Crassostrea gigas proteome (contigs.fasta.transdecoder.pep) with the addition of three contaminant files (contam.other, contam.human, and contam.bovin).

- .mzXML files in one directory (excluding blanks and QCs) - 2a
- .raw files in one directory (excluding blanks and QCs) - 2b 

- A comet.params file.
Downloaded from this website. I chose the comet.params.high-low high res MS1 and low res MS2 e.g. Velos-Orbitrap.

All these files need to be in the same directory. Comet will produce pep.xml files for all your samples.

**2a** Example code to conduct searches:
_Note: this step is multi-threaded_
```
/home/shared/comet/comet.2016012.linux.exe \
-Pcomet.params.high-low \
-Ddatabase_CgCont.fa \
20161205_Sample_1.mzXML
```

~~**2b** Example code to conduct searches:~~
```
WINEPREFIX=~/.wine32 wine \
/home/shared/comet/comet.2016012.win32.exe \
-Pcomet.params.high-low \
-Ddatabase_CgCont.fa \
*.raw
```

Notes: Make sure your parameters reflect the type of data you have and that the database path is correct. More details can be found on the UWPR website. It is good practice to include a decoy search.
If searching all files in the directory, you can simply type: runCometQ *.raw


---
### 3) Calculate statistics associated with peptide and protein IDs using the Trans Proteomic Pipeline (Peptide and Protein Prophet). 
What you will need:

- TPP installed
- pep.xml search results from Comet

Notes: Commonly run TPP in the same directory as my Comet searches. You need to run it on each file individually, but each analysis is relatively fast. Common to use p-value cut-off for peptide probability of 0.9, but this can be changed depending on what you want. For each file, run: `xinteract -p0.9 -OAp -dDECOY_ -N[file name without pep.xml] file name.pep.xml`

[xinteract man page](https://gist.github.com/sr320/39f620271896a380f87086d4b61aabd8)

Examples:    
```
/usr/tpp_install/tpp/bin/xinteract \
-dDECOY_ \
-N20161205_Sample_1 \
20161205_Sample_1.pep.xml \
-p0.9 \
-OAp
```

```
find *xml | \
xargs basename -s .pep.xml | \
xargs -I {} /usr/tpp_install/tpp/bin/xinteract \
-dDECOY_ \
-N{} \
{}.pep.xml \
-p0.9 \
-OAp \
&>> output.error.xin.log
```

---

### 4) [ABACUS](http://onlinelibrary.wiley.com/doi/10.1002/pmic.201000650/abstract) will correlate protein inferences across your sample files so that a single protein will be associated with each peptide.

The output will be a compiled single .tsv file with corresponding spectral counts and normalized spectral abundance factor (NSAF) which is a proxy for protein abundance.


You will need:

- [ABACUS installed](https://sourceforge.net/projects/abacustpp/files/)

- interact -....pep.xml files from TPP

- An Abacus parameters file

Example usage be found on the [UWPR tools page](http://proteomicsresource.washington.edu/protocols06/Abacus/) (note: the usage is specific to UWPR and may not be directly applicable to our usage). You can change the output format so that the file is formatted for use in Qspec (the subsequent step). To do this, change this line in the Abacus parameters file:
```output=Default``` to ```output=ProtQspec``` (per the [Abacus Google Group thread](https://groups.google.com/forum/#!topic/abacus-support/-KbwDlRA284)).
Once ABACUS runs, you will have a .tsv file with all your files joined together and corresponding spectral counts and normalized spectral abundance factor (NSAF), which will be your proxy for protein abundance.



Example:     

```
/usr/tpp_install/tpp/bin/ProteinProphet \
interact*.pep.xml \
interact-COMBINED.prot.xml \
&>> output.error.PP.log
```

Make Abacus parameter file, then

`java -Xmx16g -jar /home/shared/abacus/abacus.jar -p ~/Documents/rhonda/Abacus_parameters.txt`

or

```
java -Xmx16g -jar /home/shared/abacus/abacus.jar -p \
Abacus.params
```

### 5) Qspec spectral counter which is a web-based program found here. 

Input files need to be in .txt file format. This program finds differntially abundant proteins by giving you a log fold change and z-statistic for each protein. A protein is generally considered significant if it has a log fold change of at least absolute value of 0.5 and a z-stat of at least absolute value of 2.


