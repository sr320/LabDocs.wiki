We have been using online lab notebooks since 2007 and the platforms and workflows have certainly changed over the years. Below is a compendium of best practices based on our experience and the particular research we do. This is intended for those in our lab group, however [comments and suggestions are welcome](https://github.com/sr320/LabDocs/issues/new). 


## Select an appropriate platform
For most, Wordpress is recommended ie
* http://onsnetwork.org/
* http://safsoa.wordpress.com/
* http://genefish.wordpress.com/

## Make sure it is reproducible
Document in a fashion where someone could replicate your work

## Document daily
A record of your work should be published the day of activity.

## Maintain backup
Have a copy of your notebook in another location. This could be done in several ways.
- composing in text editor and hosting on GitHub
- using IFTTT to post/save entries elsewhere
- run script (ie wget) to archive contents

# Data Management
Data, including intermediate analysis, needs to have a url. This most often means it will live on a Network Attached Storage Device (NAS; aka a server).


_Archiving data_

Using the Owl NAS to store your data:

1. Ask Steven or Sam to generate a user account for you. A folder will be created for you in: ```owl/web/``` Ask Steven/Sam for the name of the folder, as well as your username and password.

2. Upload data to your Owl web folder:

  1. Navigate to <http://owl.fish.washington.edu/>
  2. Click on `Web Browser login`.
  3. Enter username and password. (NOTE: If it's your first time accessing your account, please change your password by clicking on the silhouette in the upper right corner, then "Personal" in the dropdown menu).
  4. Navigate to File Station > web > your_folder (If you don't see the File Station icon, click on the icon of four squares in the upper left corner and select File Station from the subsequent menu).
  5. Click-and-drag files from your computer to your ```owl/web``` folder.

Files that you have uploaded to your_folder are publicly viewable: http://owl.fish.washington.edu/your_folder

You can use the URLs for your files for linking in your notebook.

###IMPORTANT! 

_All folders need to contain a readme file._ 

The readme files should be plain text (i.e. do not create/edit the file with a word processor like Microsoft Word or LibreOffice Writer) and should describe the contents of the folder. If there are directories in the same folder as your readme file, the directory names should be listed and a brief description of their contents should be provided.


<img src="https://www.evernote.com/shard/s10/sh/d60ac518-b71e-4c12-9295-61a2036cecb8/a42eab5e1b4bf3d07f6a345dab5c7bb1/deep/0/Screenshot%206/8/13%2012:14%20PM.png" alt="Screenshot%206/8/13%2012:14%20PM" width = 50% />

_Please refrain from using any non alpha-numeric (including spaces) in file and folder names_


