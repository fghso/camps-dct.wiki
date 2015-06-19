There are three built-in persistence handlers available to use, two related to persistence in files (`FilePersistenceHandler` and `RolloverFilePersistenceHandler`) and one related to persistence in databases (`MySQLPersistenceHandler`). The configuration options for each one are given bellow.

####FilePersistenceHandler

`FilePersistenceHandler` stores and retrieves resources from a file. By default, two types of files are supported: CSV and JSON. In both cases, the handler expects the file to already exists and the column names to be specified in the file itself.

For CSV files, column names are written in the first row of the file. The handler considers single quotes (`'`) as escape characters, so column names with spaces can be specified enclosed in single quotes. In the case of data rows, fields enclosed in double quotes are considered strings while fields not enclosed are parsed as `None` (if their values are equal to `NULL` or `NONE`, both case insensitive, or if there is no value, i.e., a comma followed by other comma or by a newline character, with any number of blank spaces in between), boolean (if their values are equal to `TRUE`, `T`, `FALSE` or `F`, all case insensitive), float (if they are a number with a dot separator) or integer (if they don't fall in any of the previous categories). Again, single quotes are considered escape characters. The handler does not support field separators other than commas. When saving the file, the handler uses the most compact form possible, so fields are only escaped when necessary, `None` values are saved as empty fields and boolean values are saved as `T` or `F`. For an example of a CSV input file, see the file `resources.csv` in the /demo folder.

For JSON files, column names must be contained in a list whose key is `"columns"`. Resources are given in another list, whose key is `"resources"`. Each resource consists of a dictionary containing at least the resource ID. For each resource, columns with absent values are read as `None`, except for the column that holds the status code, for which an absent value is interpreted as `AVAILABLE`. When saving the file, the handler uses the most compact form possible, so `AVAILABLE` resources are also saved without the value for the status column and no identation is used. For an example of a JSON input file, see the file `resources.json` in the demo folder.

You can find bellow an example of the `persistence` section of the XML configuration file for `FilePersistenceHandler`, with all available options. Each option is explained next.

```xml
<persistence>
    <class>FilePersistenceHandler</class>
    <filename>String - Required</filename>
    <filetype>String - Optional only if the file name has a proper extension (.csv or .json)</filetype>
    <resourceidcolumn>String - Required</resourceidcolumn>
    <statuscolumn>String - Required</statuscolumn>
    <uniqueresourceid>Boolean - Optional (Default: False)</uniqueresourceid>
    <onduplicateupdate>Boolean - Optional (Default: False)</onduplicateupdate>
    <savetimedelta>Integer - Required</savetimedelta>
</persistence>
```

* `filename`: the complete file path to the file where the resources are stored.
* `filetype`: CSV or JSON (case insensitive). Determine the type of the input file. If the file name has a proper extension (.csv or .json) this field is not necessary. Note, however, that the value in this field takes priority over file extension.
* `resourceidcolumn`: the resource ID column in the file can have any name. This name must be informed here.
* `statuscolumn`: the status column in the file can have any name. This name must be informed here.
* `uniqueresourceid`: treat resource IDs like primary keys, raising an error when two resources with the same ID are found (when loading resources from the input file or inserting new resources).
* `onduplicateupdate`: if `True`, when a new resource is inserted with the same ID of an existent resource, update the information associated with the old resource to that of the new resource, instead of raise an error. The status value is not updated.
* `savetimedelta`: time interval, in seconds, to autosave resources from memory to file. When saving, no modifications to resources in memory are allowed. So, a large time interval improves performance, but also increases the risk of data loss. On the other hand, a small time inverval increases data safety, but could harm performance.


####RolloverFilePersistenceHandler

This handler is specially aimed at situations where the resources should be splited into multiple files but be trated as if they came from the same file. This helps to avoid the necessity of a huge resources file (in size or number of resources), while at the same time permits the verification of unique resource IDs, if needed. 

Two kinds of limits are considered: file size and amount of resources. It is possible to specify just one of them or both, but at least one must be specified. Amount of resources is a precise limit but size is just an aproximated limit. This happens because it is possible that there are clients still working on resources from a file when the size limit is reached. The `RolloverFilePersistenceHandler` will then create a new file and start to insert new resources on it, but as clients continue to send information related to resources in the old file, new data could be added to this file, increasing its size beyond the limit specified. This effect is more pronounced as more verbose is the file format used (e.g., it is more pronounced for JSON files than it is for CSV files).

The new files created by the `RolloverFilePersistenceHandler` when limits are reached are suffixed by an integer number in increasing order. So, for example, if the original file is `resources.csv` (as the file in the /demo folder), the next files will be `resources.csv.1`, `resources.csv.2`, `resources.csv.3` and so on. When loading a file, the handler also looks for other files in the same folder that follow this pattern and loads them too. For example, if the original file is `resources.csv`, `RolloverFilePersistenceHandler` will look for any file that starts with `resources.csv` and is suffixed by a dot-number pattern, loading the contents of these files too.

As shown bellow, the configuration options of `RolloverFilePersistenceHandler` are almost the same as of `FilePersistenceHandler`. The additional options are explained right after the XML example.

```xml
<persistence>
    <class>RolloverFilePersistenceHandler</class>
    <filename>String - Required</filename>
    <filetype>String - Optional only if the file name has a proper extension (.csv or .json)</filetype>
    <resourceidcolumn>String - Required</resourceidcolumn>
    <statuscolumn>String - Required</statuscolumn>
    <uniqueresourceid>Boolean - Optional (Default: False)</uniqueresourceid>
    <onduplicateupdate>Boolean - Optional (Default: False)</onduplicateupdate>
    <savetimedelta>Integer - Required</savetimedelta>
    <sizethreshold>Interger - Optional only if amountthreshold is specified (Default: 0)</sizethreshold>
    <amountthreshold>Integer - Optional only if sizethreshold is specified (Default: 0)</amountthreshold>
</persistence>
```

* `sizethreshold`: the limit of size (in bytes) of each resources file.
* `amountthreshold`: the limit of number of resources of each resources file.

####MySQLPersistenceHandler

`MySQLPersistenceHandler`, as its name implies, manages the storage of resources in MySQL databases. Its use is very straightforward. The important thing to know is that the table specified in the configuration file must already exist and must contain at least three columns: a primary key column, a resource ID column and a status column. A table like this could be created, for example, by the script:

```sql
CREATE TABLE `resources` (
  `resources_pk` int unsigned NOT NULL AUTO_INCREMENT,
  `resource_id` int NOT NULL,
  `status` tinyint NOT NULL DEFAULT '0',
  PRIMARY KEY (`resources_pk`)
);
```

The status column must be numeric, while the resource ID and primary key columns can be of other types. It is not necessary to set the primary key column as `AUTO_INCREMENT`, but all the three columns must be `NOT NULL`. 

The configuration options for the handler are shown bellow, followed by their explanations:

```xml
<persistence>
    <class>MySQLPersistenceHandler</class>
    <connargs>   
        <user>String - Required</user>
        <password>String - Required</password>
        <database>String - Required</database>
        <!--- Other MySQL Connector/Python specific configurations --->
    </connargs>
    <table>String - Required</table>
    <primarykeycolumn>String - Required</primarykeycolumn>
    <resourceidcolumn>String - Required</resourceidcolumn>
    <statuscolumn>String - Required</statuscolumn>
    <selectcachesize>Integer - Required</selectcachesize>
    <onduplicateupdate>Boolean - Optional (Default: False)</onduplicateupdate>
</persistence>
```

* `connargs`: connection arguments to access the dabatase. See [MySQL Connector/Python documentation](http://dev.mysql.com/doc/connector-python/en/connector-python-connectargs.html) for a list of all available options.
* `table`: name of the table.
* `primarykeycolumn`: name of the primary key column.
* `resourceidcolumn`: name of the column that holds resources IDs.
* `statuscolumn`: name of the column that holds resources status.
* `selectcachesize`: number of resources primary keys to put in cache. To prevent lock contention on MySQL and improve the performance of the collection process, the handler maintains a queue containing resources primary keys fetched from the database. The size of the queue is determined by this configuration option. The lower the number, the higher the frequency of cache fetch operations, because the queue becomes empty more quickly. If `selectcachesize` is less than or equal to zero, the cache size is infinite, which means that all resources primary keys are fetched from the database and put in the queue at once.
* `onduplicateupdate`: if `True`, when a new resource is inserted with the same ID of an existent resource, update the information associated with the old resource to that of the new resource, instead of raise an error. The status value is not updated. 