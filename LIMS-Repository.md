#  Laboratory Information Management System (LIMS) for RCSIRM at University of Ketucky (UK), Kentucky USA

## Overview
The project aims to build a Laboratory Information Management System (LIMS) for our resource center (RCSIRM). The primary focus is building a robust backend that can evolve with the center`s metadata. The metadata includes tracking genealogy of the samples and subjects. The system also includes the typical LIMS features such as sample tracking, project tracking etc. It will be web based and accessible to all the stakeholders.

## General
* Guest credentials: GuestClient/4mystableisotopes
## Server Requirements
* Python 3  * package openpyxl-2.2.5. 
* JDK 1.7+
* Glassfish 4.1 (installed at /usr/local/glassfish4).
  * System Properties
    * LIMS_PYTHON_SCRIPT_DIR=/usr/bin/lims-deploy-python
    * LIMS_PYTHON_CMD=python3
  * Admin: https://lims.cesb.uky.edu:4848/ (web); https://vma5-lims.cesb.uky.edu:4848/ (LAN)
  * Application: https://lims.cesb.uky.edu/`[VERSION]`/ (web); https://vma5-lims.cesb.uky.edu:8181/`[VERSION]` (LAN)
  * Production: https://lims.cesb.uky.edu/production
  * Test: https://lims.cesb.uky.edu/test
  
# Release Notes:  
* **lims031216: March 03, 2016**
  * delete functionality for clients, contacts, projects and studies
* **lims031216-patch1: March 17, 2016**
  * delete functionality  
  * Search control in views (clients, projects and contacts) 
  * Fixed issue with Deleting contacts. The issue was representative of a more general problem of representing a single database table row using objects. Solved by synchronized loading of connected data sets based on the views and adopting a session-per-transaction strategy.
* **lims031216-patch2: April 17, 2016**
  * fixed: sign-out not working 2)removed contacts still appear in the contact selection table
  * fixed: removed contacts still appear in the contact selection table
  * feature: disable sign-in button after the button press to avoid multi click, shows progress animation to improve UX
  * feature: project contacts can be added, expired and deleted from the web interface.
  * feature: study contacts can be loaded from the metadata (using list fields), but expired and deleted from the web interface. Support for contact identifications (e.g., arbitrary text before ':' in the metadata for contact ids) 
  * feature: multi-admin login. If an admin is already logged in and another admin tries to log in, system shows a confirmation dialog with information on the logged in admin and seeks confirmation on whether to proceed with the login.
  * feature: documentation link on the LIMS menu. Improved documentation at https://bioinformatics.cesb.uky.edu/bin/view/RCSIRMInternal/NewSchema
  * project: significant clean up of the git repository
  * build: aggregate war pom to build the entire war from scratch using a single command
  * reforms: 
     * avoided code duplication for contact history on project and study. Required significant work with generics. 
     * Search panel for project contact has been generified to work across ContactRecords
     * ContactRecordOwner: Isolation of button actions and inline views for reuse (across project & study). 
     * Source code analysis, applying various fixes involving more than 40 files 
  * feature: Disable sign-in button after the button press to avoid multi click. Also, shows progress animation during authentication to improve user experience. 
  * feature: Teresa, Andrew and Rick are now admins. 
  * database: 
     * name changed to 'lims' from being version specific, such as lims031216
     * mysqldump option changed to `mysqldump lims > [sql backup file]` from `mysqldump --database lims031216 > [sql backup file]`. The switch `--database` hard wires database creation. The backup script has been updated.
* **lims031216p3: July 1, 2016**
  
# References:
* Markdown Online Editor - https://jbt.github.io/markdown-editor/
* Markdown - https://help.github.com/articles/github-flavored-markdown/
* ldapsearch -x | less
* Other Systems
  * MWTab
  * ISA, isatools.org
  * MISO at TCGA
  * Smith

  
  
  
