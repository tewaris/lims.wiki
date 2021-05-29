## LIMS for [RCSIRM](https://bioinformatics.cesb.uky.edu/RCSIRM/WebHome) at Markey Cancer Center, University of Kentucky (UK), Lexington, Kentucky USA

![LIMS.png](https://bitbucket.org/repo/ga5ogM/images/3313871286-LIMS.png)

LIMS stands for **Laboratory Information Management System**. It is designed to keep track of the projects (internal, & external) at the resource center. Users will be internal to the lab with three levels of access: CLIENT, USER and ADMIN. 

## LIMS Admin Guide
1. [**Admin Login**](AdminLogin). Actions available under 'ADMIN' authorization.
1. [**Remove Duplicate Entries**](Doc_2_Admin_2_Remove_Duplicates.md). Provides a step-wise instruction on removing duplicates for various entities.
1. [**Accessing MySQL Database**](MySQLAccess). Provides instructions for common tasks done directly on the underlying MySQL server.
1. [**LIMS Repository**](https://bitbucket.org/tewaris/lims). Provides access to source code (with history) and documentation.
For server logs, login to admin console on glassfish server, select admin server, and then "View Log Files".
Make sure you select the most recent log file.

## LIMS User Guide ##
1. [**User login**](UserLogin). Actions available under 'USER' authorization.
1. [**Validate a New Study**](ValidateNewStudy). Lets clients verify their metadata before they send us the samples.
1. [**Upload a New Study**](UploadNewStudy). Upload a new study, to be used by the center only.
1. [**Re-Upload an Old Study**](ReuploadOldStudy). Update data of an uploaded study.
1. [**Various Validation Messages**](ValidationMessages). Checks metadata for various inconsistencies with details for their resolution.
1. [**Controlled Vocabulary**](ControlledVocabulary). Fine-grained control over the type of information allowed to be stored in LIMS.
1. [**Tagging System**](TaggingSystem). Tags used to extract metadata and data from Excel worksheets for LIMS upload, deposition and archiving.
1. [**ID Formats**](IdFormats). ID formats for Project, Study, Contact, Subject, Sample and Storage.
1. [**FAQ**](FAQ). Frequently asked questions.