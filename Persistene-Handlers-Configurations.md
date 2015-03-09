There are three built-in persistence handlers available to use, two related to persistence in files (FilePersistenceHandler and RolloverFilePersistenceHandler) and one related to persistence in a database (MySQLPersistenceHandler). The configuration options for each one are given bellow.

####FilePersistenceHandler

FilePersistenceHandler stores and retrieves resources from a file. By default, two types of files are supported: CSV and JSON. In both cases, the handler expects the file to already exists and the column names to be specified in the file itself.

For CSV files, column names are written in the first row of the file. The handler considers single quotes (') as escape characters, so column names with spaces can be specified enclosed in single quotes. In the case of data rows, fields enclosed in double quotes are considered strings while fields not enclosed are parsed as None (if their values are equal to NULL or NONE, both case insensitive, or if there is no value, i.e., a comma followed by other comma or by a newline character, with any number of blank spaces in between), boolean (if their values are equal to TRUE, T, FALSE or F, all case insensitive), float (if they are a number with a dot separator) or integer (if they don't fall in any of the previous categories). Again, single quotes are considered escape characters. The handler does not support field separators other than commas. When saving the file, the handler uses the most compact form possible, so fields are only escaped when necessary, None values are saved as empty fields and boolean values are saved as T or F.

For JSON files, 

```xml
<handler>
    <class>FilePersistenceHandler</class>
    <filename>String - Required</filename>
    <filetype>Optional only if the file name has a proper extesion (.csv or .json)</filetype>
    <resourceidcolumn>String - Required</resourceidcolumn>
    <statuscolumn>String - Required</statuscolumn>
    <uniqueresourceid>Boolean - Optional (Default: False)</uniqueresourceid>
    <onduplicateupdate>Boolean - Optional (Default: False)</onduplicateupdate>
    <savetimedelta>Integer - Required</savetimedelta>
</handler>
```

####RolloverFilePersistenceHandler

```xml
<handler>
    <class>RolloverFilePersistenceHandler</class>
    <filename>Required</filename>
    <filetype>Optional only if the file name has a proper extesion (.csv or .json)</filetype>
    <resourceidcolumn>Required</resourceidcolumn>
    <statuscolumn>Required</statuscolumn>
    <uniqueresourceid>Optional (Default: False)</uniqueresourceid>
    <onduplicateupdate>Optional (Default: False)</onduplicateupdate>
    <savetimedelta>Required</savetimedelta>
    <sizethreshold>Optional only if amountthreshold is specified (Default: 0)</sizethreshold>
    <amountthreshold>Optional only if sizethreshold is specified (Default: 0)</amountthreshold>
</handler>
```

####MySQLPersistenceHandler

```xml
<handler>
    <class>MySQLPersistenceHandler</class>
    <user>Required</user>
    <password>Required</password>
    <host>Required</host>
    <name>Required</name>
    <table>Required</table>
    <primarykeycolumn>Required</primarykeycolumn>
    <resourceidcolumn>Required</resourceidcolumn>
    <statuscolumn>Required</statuscolumn>
    <onduplicateupdate>Optional (Default: False)</onduplicateupdate>
</handler>
```
