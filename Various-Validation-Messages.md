# ValidationMessages #
## Direct Checks ##

| Validation Code  | Definition  |
|---|---|
| TagType_in_ATTR_has_METADATA 	  | This validation checks that the tag type in the attribute is also present with its own metadata.   |
|  SINGLE_Study_ID | Checks that the metadata does not provide two study ids.  |
|  SINGLE_Project_ID |  Checks that the metadata does not provide two project ids.  |
|  PARENT_ASSIGNED_4SampleS | Checks that every sample has a parent (either subject or sample) assigned.   |
| ProtocolS_ASSIGNED_rDEFINED  | All bio units are produced following some protocol - checks that every unit has a protocol ID defined.   |
|  ProtocolS_ASSIGNED_4SampleS |   | All bio units are produced following some protocol - checks that every unit has a protocol ID assigned.

## TagType_in_ATTR_has_METADATA ##
This validation checks that the tag type in the attribute is also present with its own metadata. 

   * This is because specifying attribute without the corresponding tag type does not make sense.
   * Tag attributes must have the following format: tag_type%attr 
   * Example: wet_weight%units
      * The tag wet_weight must exist and be associated with the same record as  wet_weight%units.

## Database Checks ##

| Validation Code | Definition |
|---|---|
| DB_Project_EXISTS | Project specified by its id is present in the system. |
| DB_Study_EXISTS | Study specified by its id is present in the system. |
| DB_Study_IS_NEW | Study specified by its id is NOT present in the system. |
| DB_UnitS_ARE_NEW | None of the units (as determined by their fully qualified ID) are present in the system. |
| DB_Contact_IDs_VALID | Checks that the supplied study contact ids are present in the system. |
| DB_Contact_NAMEs_VALID | Checks that the supplied study contact names correspond to their ids. |
| DB_Protocol_PARENT_IDs_VALID | Checks that the protocol parent ids are present in the system. |
| !DB_TagType_NAMEs_VALID | Checks that !TagType names are present in the system. |
| DB_ATTR_NAME_VALID | Checks if the !TagType for the attribute has the proper parent. The parent is the tagType the attribute is connected to. |
| DB_TagType_IN_SCOPE | Checks that the tagTypes are used with the correct protocols. |