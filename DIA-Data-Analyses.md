# DIA Analyses

Data-Independent Mass Spectrometry is a bottom-up proteomics method that separately gathers MS/MS spectra and MS survey spectra. The following workflow describes how to analyze DIA data.

### **Basic overview of the DIA pipeline**:

1) Use PECAN to create a peptide spectral library from data 

2) Get peptide and protein abundance information from Skyline 

This wiki is based partly on the following [Evernote entry](https://www.evernote.com/shard/s347/sh/edcb06ab-d008-418f-b28f-52f6614f1c39/2984ab55f427fcfe). 

*Note: this might be a little less intuitive than the [DDA pipeline](https://github.com/sr320/LabDocs/wiki/DDA-data-Analyses). Additionally, the pipeline relies heavily on Windows-based programs, so it is best to designate a Windows computer for all analyses.*

# PECAN
PECAN correlates your acquired peptide spectra to a database of known sequences and creates a library of proteins and peptides that you detected in your experiment. PECAN requires several inputs, each of which must be prepared before running PECAN in the command line.

### 1. Instal [PECAN](https://bitbucket.org/maccosslab/pecan/overview) on the desired machine.

### 2. Install [MSConvert](http://proteowizard.sourceforge.net/tools.shtml) on the same machine.

### 3. Convert .raw data files to mzML files using MSConvert
Output files from a mass spectrometer are in the .raw format, but PECAN requires mzML files. MSConvert is a GUI used to generate these files with the appropriate centroid peaks using 64-bit and zlib compression.

Below are the settings required for MSConvert:

![MSConvert-settings](https://raw.githubusercontent.com/sr320/LabDocs/master/img/MSConvert-settings.png)

After the .raw files are converted to mzML files, upload the zML files to the desired folder. This information will be used to generate the mzML file path list, an input for the `pecanpie` command used later on.

### 4. Obtain a list of peptides you want to identify in your sample.
The peptide list must be a tab delimited FASTA file, with protein name and protein sequence. When interested in all proteins in the sample (characteristic of shotgun proteomics), this list is a reference proteome for the organism of interest. Here are some shortcuts to reference proteome of interest:

[C. gigas proteome](http://owl.fish.washington.edu/halfshell/bu-git-repos/nb-2017/C_gigas/data/Cg_Gigaton_proteins.fa)

[C. gigas proteome with human contaminants](http://owl.fish.washington.edu/halfshell/bu-git-repos/nb-2017/C_gigas/data/Cg_Giga_cont_AA.fa)

[P. generosa proteome]()

### 5. Append Quality Control peptides to your background list.
Quality Control peptides can vary on a case-by-case basis. A tabular version of the QC peptide list for the January 2017 Lumos run can be found [here](owl.fish.washington.edu/generosa/Generosa_DNR/Pierce_PRTC.tabular)

The final file, after appending the QC peptides, will contain both the peptides of interest list QC peptides in a tab delimited FASTA format with protein name and sequence.

### 6. Install a [Protein Digestion Simulator](https://omics.pnl.gov/software/protein-digestion-simulator) on the same Windows machine.

### 7. Run an in silico tryptic digest of your peptides of interest + QC peptides.

Settings for the in silico tryptic digest, as discussed on [Issue #483](https://github.com/sr320/LabDocs/issues/483). Each screenshot refers to a different tab in the program window. The screenshots are sequentially (Tab #1-Tab #4).

![PDS tab 1](https://github.com/RobertsLab/Paper-DNR-Proteomics/blob/master/images/2017-02-19_final-Digest-Settings1.png?raw=true)

*Note: "Delimited Input File Options" depends on the format of your fasta file. This one only has protein ID and sequence.*

![PDS tab 2](https://github.com/RobertsLab/Paper-DNR-Proteomics/blob/master/images/2017-02-19_final-Digest-Settings2.png?raw=true)

![PDS tab 3](https://github.com/RobertsLab/Paper-DNR-Proteomics/blob/master/images/2017-02-19_final-Digest-Settings3.png?raw=true)

*Note: Use default settings*

![PDS tab 4](https://github.com/RobertsLab/Paper-DNR-Proteomics/blob/master/images/2017-02-19_final-Digest-Settings4.png?raw=true)

*Note: Use default settings*

To execute digest, on select "Parse and Digest" on Tab #2.

### 8. Identify a background proteome
The background proteome should be a tab delimited file with protein names and associated peptide sequences. It can be the same file as the peptide list in Step 4.

### 9. Create an mzML file path list
- mzML file path list: I create this using nano in my directory and it is just a list of the path to each mzML that you will include in your analysis.

### 10. Create a peptide path file
- peptide path file: create using nano; file path to your peptide list

### 11. Obtain the isolation scheme
- isolation scheme: create using nano; list of DIA precursor isolation windows. This will be experiment dependent. You will need to look at your method file to figure this out.

### 12. Estimate the memory needed
- an estimate of the memory needed - I always just ask Sonia, who sits behind me, but I will ask her how to derive a valid estimate

### 13. Using PECAN, create a peptide spectral library from your data.

```
pecanpie -o [directory to create] -b [background proteome.txt] -n [blib file name] --isolationSchemeType BOARDER --pecanMemRequest [Gb] [mzML file path list name] [peptide file path name] [isolation scheme file name] --fido --jointPercolator
```

This step will be fast, but is just setting up the real pecan run. Navigate to your newly created directory and run pecan: ./run_search.sh

Pecan takes a while to run, especially if you are looking for all possible peptides in your proteome.

#Skyline

2. Get protein and peptide abundance information from Skyline.
You will need:

- Skyline (preferably Skyline daily, but you need to get permission to download it)

- your .blib file from pecan

- your fasta proteome, including QC protein sequence
You should already have instructions on how to use Skyline. You will put all your data in Skyline and export the peak area integration values (your proxy for peptide/protein abundance). You are relying on Skyline to pick the correct peaks across all samples. I would check how well Skyline is doing by 1) ensuring that all your QC peptides are chosen correctly and 2) ensuring that a certain number (10? 20? 100?) of your peptides were chosen correctly across all samples. From this information you can derive an estimated error rate for Skyline.
You export your peak areas in a csv file.

3. Normalize your peak areas for experimental peptides/proteins by peak areas of your QCs.
I do this by calculating the coefficients of variation for all my QC peptides across all samples. Since the same amount of QC was spiked into each sample, peak areas should be the same. I then select the QC peptides with CV<10 and I normalize all experimental peak areas by the average of those QC peak areas. You will then have a normalized dataset to analyze.