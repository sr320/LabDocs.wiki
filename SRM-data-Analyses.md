# SRM Analyses

Data-Independent Mass Spectrometry is a bottom-up proteomics method that separately gathers MS/MS spectra and MS survey spectra. The following workflow describes how to analyze DIA data.

### **Basic overview of the DIA pipeline**:

1) Convert raw files using MSConvert. Simultaneously demultiplex raw data files if data were collected with overlapping windows.

2) Use PECAN to create a peptide spectral library from data 

3) Get peptide and protein abundance information from Skyline 

This wiki is based partly on the following [Evernote entry](https://www.evernote.com/shard/s347/sh/edcb06ab-d008-418f-b28f-52f6614f1c39/2984ab55f427fcfe). 

Note: this might be a little less intuitive than the [DDA pipeline](https://github.com/sr320/LabDocs/wiki/DDA-data-Analyses). Additionally, the pipeline relies on Windows-based programs.

---

## Step 1: Convert RAW files

Based on data collection methods, you will choose either Step 1a OR Step 1b.

### Step 1a. Convert Raw files with MSConvert (No demultiplexing)
Output files from a mass spectrometer are in the .raw format, but PECAN requires demultiplexed .mzML files. [MSConvert](http://proteowizard.sourceforge.net/tools.shtml) is a GUI used to generate these 