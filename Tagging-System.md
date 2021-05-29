# Dataset Conversion Tags #
Set of tags used to extract metadata and data from Excel worksheets for LIMS upload, deposition, and archiving.
This is part of the Metadata from Experimental SpreadSheets Extraction System (MESSES).

# Description #
Tags are used to describe fields in a record of data. They are a semantic descriptive header used to parse a column (field) of data from the spreadsheet.

Rows of tags describe the sets of field in one or more types of records. These tag header rows describe how to translate part of the SOP worksheet into records that can be inserted into a database table.

## Special Tags ##

* *#tags* - identifies tag header rows. Must be put in column A of a row.
    * Additional tag-value pairs in a cell with #tags are applied to all child records in this section.
* *#ignore* - ignore this row. Must be put in column A of a row.
    * Use this to ignore additional header explanation rows and unused data records within a block of records.
* *#export* - identifies sheets to be exported.
    * This tag must be in the sheet name.
* *#translate* - identifies sheets that have id translations to apply.
    * This tag must be in the sheet name.
    * *#table.field.'original'* - identifies field column with the original field value to be replaced, specific to a table.
    * <b>#table.field%attribute.'original'</b> - identifies field column with the original field attribute value to be replaced, specific to a table.
    * *#table.field.'new'* - identifies field column with the new value to replace 'original' value, specific to a table.
    * <b>#table.field%attribute.'new'</b> - identifies field column with the new attribute value to replace 'original' attribute value, specific to a table.
    * <b>*#table.field.'new'</b> - identifies field column with the new list values to replace 'original' value, specific to a table.
* *#lookup* - identifies sheets that have additional fields to add.
    * This tag must be in the sheet name.
    * *#table.field.'key'* - identifies field and associated column with value to match.
    * *#table.field%attribute.'key'* - identifies field%attribute and associated column with value to match.
    * *#table.field.'addition'* identifies field to add and associated column with its value.
    * *#table.field%attribute.'addition'* identifies field%attribute to add and associated column with its value.
    * <b>*#table.field.'addition'</b> identifies list field to add and associated column with its values.

## Tag Rows ##
* Tag rows are identified by putting '#tags' in column A of the SOP worksheet.
* Cells on this row will have tags in the columns to be converted.
* Subsequent non-blank rows are interpreted as data unless the tag '#ignore' is used in column A.

## Column Tag Format ##

* Tags begin with a '#' symbol and identify a specific relational database table, field, and optionally a field-attribute.
  * Format: *#table_name.field_name*
	 * Example: #sample.dry_weight
		* sample - the sample data relational table (workbench worksheet)
		* dry_weight - the field name.
  * Format: *#table*
	 * Example: #sample
		* sample - the sample data relational table (workbench worksheet)
  * Format: *#.field_name*
	 * Example: #.dry_weight
		* dry_weight - the field name, for the table last identified.
  * Format: *#table_name.field_name%attribute_name*
	 * Example: #sample.dry_weight%units
		* sample - the sample data relational table (workbench worksheet)
		* dry_weight - the field name.
		* units - units attribute for the field.
  * Format: *#.field_name%attribute_name*
	 * Example: #.dry_weight%units
		* dry_weight - the field name, for the last table identified.
		* units - units attribute for the field.
  * Format: *#%attribute_name*
	 * Example: #%units
		* units - units attribute for a field previously identified in a table previously identified.

## Column Tag Value Format ##

* Values for a tag field can be specified directly using an equal sign "=".
  * Format: *#table_name.field_name=field_value*
	 * Example: #study.title="labeled mouse study 278"
		* study - the study table.
		* "labeled mouse study 278" - value for the study title field.
  * Format: *#table_name.field_name%attribute_name=attribute_value*
	 * Example: #sample.dry_weight%units=g
		* sample - sample table
		* dry_weight - dry_weight field
		* units - attribute for dry weight with a value of "g".
* Multiple tags can be specified in a single cell using a semicolon ";".
  * However, only one tag can be left without a direct value for unambiguous interpretation of a column.
  * Format: *#table_name.field_name;#table_name.field_name=field_value;...*
	 * Example: #sample.dry_weight;#.dry_weight%units=mg
		* sample - the sample data table.
		* dry_weight - field for the column interpretation
		* units - field with a direct value of "mg".
* Values can be combined into a single value using a plus sign "+".
  * Format: *#table_name.field_name;#table_name.field_name=field_value+field_value*
	 * Example: #study.title="labeled mouse study 278 "+#.type
		* study - the study table.
		* "labeled mouse study 278 " - part of value for the study title field.
		* "#.type" - part of value of the study title field taken from the study type field.

## List Field Tags ##

* List field tags begin with '*#' (*asterisk followed by the pound sign*) and identify a specific relational database table, field, and optionally a field-attribute that has multiple values.
* They have the same format as normal column field tags.
  * Format: **#table_name.field_name*
	 * Example: *#sample.dry_weight
		* sample - the sample data relational table (workbench worksheet)
		* dry_weight - the field name.
* Individual values are separated by commas "," both in the column cells or in the column tag value.
  * Format: **#table_name.field_name=field_value,field_value,...*
	 * Example: *#study.labeling=13C,15N
		* study - the study table.
		* 13C,15N - two values for the study labeling field.
* List field tags can be listed multiple times in a record, with each value(s) appended.

## ID Tags ##
* ID tags indicate an identifier for a record in a relational table. Often an ID uniquely identifies a record.
  * Format: *#table.id*
	 * Example: #sample.id
		* sample - type of id tag. This often is a table name.
		* id - indicates that this is an id tag.
  * Format: *#.id*
	 * Short format can be used when the table is already specified.

## Child Tags ##

* Child record tags provides a mechanism for indicating parent-child relationships between records in the same table or between tables.
  * The child tag indicates the creation of a new record.
  * Subsequent normal tags identify fields in the new child record.
  * A special parentID field is added using the first ID tag indicated in the header row.
  * Format: *#table%child.field*
	 * Example: #sample%child.id
		* sample - sample table
		* child.id - indicates a child id
	 * Short format can be used when the table is already specified.
  * Format: *#%child.id*
	 * A #%child.id tag is required for every child record.
  * Format: *#%child.id=field_value*
	 * Add field_value to parentID to create the child ID.

## Worksheet Examples ##

* **Example** :

| |  *A* |  *B* |  *C* |  *D* |  *E* |  *F* |
|--|--|--|--|--|--|
| *1* | #tags | | #sample.id  | | #.dry_weight;#.dry_weight%units=mg | |
| *2* | #ignore | Num. | sample  | wet weight | dry weight(mg) | |
| *3* | | 1 | KO labelled_1  | 40 | 8.5 | |
| *4* | | 2 | KO labelled_2  | 45 | 9.7 | |
| *5* | | ... | ...  | ... | ... | |

* **Example involving time points**:

| |  *A* |  *B* |  *C* |  *D* |  *E* |  *F* |
|--|--|--|--|--|--|
| *1* | #tags | | #sample.id  | #%child.id=-media-0h;#.dry_weight;#.dry_weight%units=mg | #%child.id=-media-3h;#.dry_weight;#.dry_weight%units=mg | #%child.id=-media-12h;#.dry_weight;#.dry_weight%units=mg |
| *2* | | | KO labelled_1  | 4.2 | 8.5 | 16.3 |
| *3* | | | KO labelled_2  | 4.7 | 9.7 | 20.1 |
| *4* | | | ...  | ... | ... | ... |