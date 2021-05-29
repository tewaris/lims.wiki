# LIMS Frequently Asked Questions #

## CV Upload Errors ##

### Duplicate controlled vocabulary ``tagfield_scope.id`` entries ###

* **Description:**  Duplicate controlled vocabulary tagfield_scope.id entries that have different types ("optional" vs "ignore") will cause an error between Python and JAVA parsing.
* **Error Message**: <verbatim>Error parsing the generated JSON file: <filename>.xlsx.json
org.glassfish.json.JsonArrayBuilderImpl$JsonArrayImpl cannot be cast to javax.json.JsonString</verbatim>
* **Solution:**  Remove the duplicate entries.