# Controlled Vocabulary #
The controlled vocabulary allows validation of metadata template files to make sure valid tables (record types), fields, and field values are used.

## Overall Implementation ##

* The implementation of the controlled vocabulary is through the specification of the following three parts:
      1. The description of an hierarchy of protocols.
      1. The identification of valid tagfields and tagfield_attributes and method of validation.
      1. The definition of tagfield scopes that associate valid tagfields with specific protocols and tables.
* The is also a mechanism for specifying obsolete tagfields and their new tagfield names.

## Guidelines ##

* Subject tagfields (data) are scoped via treatment protocols associated with subjects.
  * Repeated direct measurements of a subject should be put in measurement table records.
* Sample tagfields (data) are scoped via collection or sample_prep protocols associated with samples.
  * Repeated direct measurements of a sample should be put in measurement table records.
* Measurement tagfields (data) are scoped via measurement protocols associated with measurements.
* Protocol tagfields (data) are scoped via parent protocols associated with a child protocol. 

## Specific Implementation Details ##

### Parent Protocol IDs ###
Contains information on parent protocol IDs. 

* These are used in setting parent protocol IDs in the metadata.

| *#parent_protocol.id* | *#.type* | *#.parentID* |*#.filename* | *#.description* |
|--|--|--|--|--|
| polar_preparation| collection| |file_polar_preparation |polar extraction of acetonitrile-chloroform-methanol|

### Tagfield IDs ###

Tag fields denote the type of information captured in metadata on a subject or sample.

| *#tagfield.id* | *#.validationCode* | *#.description* |
|--|--|--|--|--|
| protein_weight| numeric |mass of protein in sample|

### Tagfield Attributes ###
Attributes are additional information on a given tag field.

| *#tagfield_attribute.id* | *#.type* | *#.parentID* |*#.filename* | *#.description* |
|--|--|--|--|--|
| flask_media_subject_tare%units| text| |flask_media_subject_tare units|

### Tagfield Scopes ###

Scope controls the vocabulary in the metadata file. 

* The scope_type values (used to be just type) can be one of the following: optional, required or ignore. 
* Optional tags are valid for records with the given protocol.
* Required tags must be present with a non-empty value to have a valid record.
* Ignore tags must be present but the records are skipped if any tag fields is found empty. 
* Empty is defined as any white-space character.
* Tagfield scopes can be added to the general metadata file.

| *#tagfield_scope.id* | *#.table* | *#.scope_type* |*#tagfield.id* | *#parent_protocol.id* | 
|--|--|--|--|--|
**#tagfield_scope.allowed_values (optional)* | *tagfield_scope.min (optional)* | *tagfield_scope.max (optional)* | 
| replicate-tissue_slice_experiment| subject-sample| optional|replicate|tissue_slice_experiment| 1,2,3 | 1 | 10 |

### Obsolete Tagfields ###
Obsolete tagfields have been replaced with a new tagfield name (id).

* The replacement value is the new tagfield id. 

| *#obsolete_tag.id* | *#obsolete_tag.replacement* |
|--|--|
| empty_flask_tare | empty_flask_weight|