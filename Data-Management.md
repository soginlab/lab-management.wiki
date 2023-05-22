# Lab Data Practices

In the Sogin lab we have a systematic method for keeping track of our daily lab activities, including data and metadata surrounding our valuable samples, specimens, and experiments. These best practices allow for open communication between our lab members and those of general scientific community. As a member of the lab, we require you to follow the practices outlined below when collecting new samples and setting up new experiments. 

## Shared Access
The Lab google drive has a specific folder where all sampling and project information needs to be collected: [05_lab_samples](https://drive.google.com/drive/u/1/folders/1YV2QmPwu59RFdhuRHDg61L6td-dUGdeK)

There are four different file types within the lab sample folder. Not all files or fields are required to be be filled out for each project. 

## Project Nr
### Relevant file: [01_project-nrs-metabar](https://docs.google.com/spreadsheets/d/1MvmgwkO-5S_VWq8ReR_huMF01aiFXwEdtrkB0EhMDZE/edit#gid=0)
This is the principle file where we document and organize specific laboratory projects. It must contain a unique project code that can be linked to other organizational documents. You must also include relevant sampling / experimental dates, a short project description, the name of the project lead, and any associated sample numbers. As the project progresses, please fill in remaining fields to track the progress of the project. 

## Sample and Specimen Data
### Relevant files: [02_specimen-nr-metabar](https://docs.google.com/spreadsheets/d/1hj3eONOLAlRPCDsVnzyo2xRCqGyRFeYmqFSCZrlFaoY/edit#gid=0), [02_SAM-nr-metabar](https://docs.google.com/spreadsheets/d/1T7cOfDD9znqeAOQgAefI-CtHOFiJDuTXOW3iXnkGoZo/edit#gid=0)

For all samples and/or specimens collected in the lab, you must fill out these two spreadsheets. Depending on the project, you many only need one of them. Samples are individual organisms, sediments, waters collected at a specific date, time and location. Specimens refer to individuals  that can lead to multiple samples. For example, if you were to do an experiment comparing the root exudates at different times of day, the plant that the exudate was being collected from would be the Specimen, but each time the exudate was collected would qualify as an individual sample. 

When entering data, please be sure to fill out all the necessary columns, which are highlighted in green in both files. If you have any questions about any of the categories feel free to ask. Below are some more detailed descriptions on a few of the columns which may need further explanation from the sample numbers file.

Sample storage - The sample storage column refers to the physical parameters and location at which samples are being stored for example, -80C Freezer or a 4C Fridge. You must also specify the specific location location of the sample, i.e., -80C freeze, Rack A1.

Sample Protocol - This should include a brief but detailed description of the methodology used in collecting the sample, and should include parameters such as sample volumes, preservative volumes, and temporary storage practices.

MIMMARKS package - the MIMARKS package refers to the package which will be used to submit genomic data to NCBI's Biosample database. For the purposes of our lab, your sample types will likely fall into one of two categories, MIMARKS specimen-Host associated or MIMARKS specimen-Sediment. This will determine which of the corresponding MIMARKS data files needs to be filled out for that sample. For more info on MIMARKS see below.

## MIMARKS Package data
### Relavent files: [03_MIMARKS.specimen.sediment.5.0](https://docs.google.com/spreadsheets/d/1oVX2d_U0kYruVRkwJSp89lvMSB9EeDEW/edit#gid=935309231), [03_MIMARKS.specimen.host-associated.5.0](https://docs.google.com/spreadsheets/d/1Lpc6ObPiRqo1dqmcLUrDL7oyoTC98vyg/edit#gid=1473722475)

MIMARKS is a subset of NCBI's Biosample database. It stands for Minimum Information about Marker Gene Sequences. Depending on the type of sample used, you may need to use multiple packages. The two main packages used in the Sogin lab are the Host-associated and Sediment packages. Each package requires a certain amount of information to be submitted with each sample, much of which is standard accross packages (ex: Sample_name, organism, lat_lon). There are also certain categories which are package specific, for example the sediment package requires sameple depth and elevation, and the host-associated package requires host in addtion to organism.  

Another important group of variables that need to get input into all MIMARKS databases are those surrounding collection location. In addition to Lat-Long coordinates, the Biosample system uses standardized Environmental Ontology (ENVO). This sytem has assigned a designated numerical code to diferent environment types across ecological levels. For more information please see [ENVO](https://sites.google.com/site/environmentontology/home).

A list of the most commonly used ENVO codes used in the Sogin lab has been compiled, and can be found in the lab samples folder under [ENVO_Codes](https://docs.google.com/spreadsheets/d/1wQpD8MQdYZnshhTM7Y2cGzw6p0z_VobREE-ALCwjtyI/edit#gid=0). However, this list is not exhaustive, if you think your data may require other inputs you can search for the associated ENVO codes through the [European Bioinformatics Ontology Lookup Service](https://www.ebi.ac.uk/ols/index).

In addition to ENVO codes, a standardized name must be input for the sample's country of origin. While these are relatively Straight forward (for the U.S. it's USA) it's important to be accurate and ensure that this data is properly encoded, as NCBI uses the exact match to track the samples country of origin. A full list of accepted country names can be found [here](https://www.insdc.org/documents/country-qualifier-vocabulary).


## Experimental data
### Relevant files: [04_exp-nr-metabar](https://docs.google.com/spreadsheets/d/1OmkQecucP916PkfCRrraU3v8uAyo0A6oNblnT1iNNxA/edit#gid=0)

Finally, once you use a sample in a wet lab experiment (e.g., DNA extraction), you must fill out this form. All fields need an entry anad should be filled out as soon as the data is collected. The protocol for the experiment should be described in brief or linked to directly in the protocols folder if it is a standardized protocol. All data files produced as part of an experiment should retain the experiment number somewhere in the file name.

## Sogin Lab Box folder
###Relevant files: [Box Data Repository](https://ucmerced.app.box.com/folder/199305180190)

Throughout experiments, in addition to keeping track of any samples or specimen on the google drive, all data should be backed up on the Box drive in the data repository. Within the repository, each project should get it's own folder that contains a ReadMe file, as well as folder for both unprocessed data (raw sequences, photos etc.) and a processed data file ( MAGs,assemblies, etc.) See the repository structure [here](https://ucmerced.app.box.com/file/1172078338587).