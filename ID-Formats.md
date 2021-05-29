# Format and Structure of LIMS IDs #

## Project IDs: ##

* **Format:** _InstitutionInitials_PIInitials_name_
    * Example: OSU_KH_miR1

## Study IDs ##

* **Format:** _Date_BioUnitSource_Treatment-Condition_
    * Example: 
        * 151006_UK049-PDX2_liq-13Glc
        * 150527_UK024-lungCA_Glc-Ser-Gly
        * 150327_A549_13C-Glc
        * **Fully Qualified Format:** _ProjectID:StudyID_
    * Example: ``OSU_KH_miR1:151006_UK049-PDX2_liq-13Glc``

## Subject IDs ##

* **Format:** _BioUnit_Treatment-Condition_
    * Example: mouse1_13C-Glc
* **Fully Qualified Format:** _ProjectID:StudyID:SubjectID_
    * Example: ``OSU_KH_miR1:151006_UK049-PDX2_liq-13Glc:mouse1_13C-Glc``

## Sample IDs ##

* **Format:** _LineageDerived_
    * Example: ``mouse1_13C-Glc-tissue-protein-extraction``
* **Fully Qualified Format:** _ProjectID:StudyID:SampleID_
    * Example: ``OSU_KH_miR1:151006_UK049-PDX2_liq-13Glc:mouse1_13C-Glc-tissue-protein-extraction``

## Box IDs ##

* **Format:** _sampletype#_
    * Example: media1 or protein-extract1
* **Fully Qualified Format:** _ProjectID:StudyID:BoxID_
    * Example: ``OSU_KH_miR1:151006_UK049-PDX2_liq-13Glc:protein-extract1``

## Contact IDs ##

* **Format:** _namesubstring:uniqueLIMSid_
    * Example: ``Scott:462f9b64-b8cd``