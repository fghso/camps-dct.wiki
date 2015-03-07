All server and client configurations are made in a XML configuration file. Logging and verbose options are also available through the command line and override the global settings specified in the configuration file. Type `python .\server.py -h` or `python .\client.py -h` to see more information about command line options.

###General

The example bellow shows a complete configuration file, with all options available. For each option, it also shows its value type, wether the option is required or not and what is the default value. Boolean options accepts the following values for True: true, t, yes, y, on, 1; and the following values for False: false, f, no, n, off, 0. In both cases, the values are not case sensitive.

```xml
<?xml version="1.0" encoding="ISO8859-1" ?>
<config>
    <global>
        <connection>
            <address>String - Required</address>
            <port>Integer - Required</port>
        </connection>
        <feedback>Boolean - Optional (Default: False)</feedback>
        <echo>
            <!--- The echo section itself is optional --->
            <verbose>Boolean - Optional (Default: None)</verbose>
            <logging>Boolean - Optional (Default: None)</logging>
            <loggingpath>String - Optional (Default: None)</loggingpath>
        </echo>
    </global>
    <server>
        <loopforever>Boolean - Optional (Default: False)</loopforever>
        <persistence>
            <handler>
                <class>String - Required</class>
                <echo>
                    <!--- The echo section itself is optional --->
                    <verbose>Boolean - Optional (Default: None)</verbose>
                    <logging>Boolean - Optional (Default: None)</logging>
                    <loggingpath>String - Optional (Default: None)</loggingpath>
                </echo>
                <!--- Other handler specific configurations--->
            </handler>
        </persistence>
        <filtering>
            <!--- The filtering section itself is optional --->
            <filter>
                <class>String - Required</class>
                <name>String - Optional (Default: class name)</name>
                <parallel>Boolean - Optional (Default: False)</parallel>
                <echo>
                    <!--- The echo section itself is optional --->
                    <verbose>Boolean - Optional (Default: None)</verbose>
                    <logging>Boolean - Optional (Default: None)</logging>
                    <loggingpath>String - Optional (Default: None)</loggingpath>
                </echo>
                <!--- Other filter specific configurations --->
            </filter>
        </filtering>
        <echo>
            <!--- The echo section itself is optional --->
            <verbose>Boolean - Optional (Default: None)</verbose>
            <logging>Boolean - Optional (Default: None)</logging>
            <loggingpath>String - Optional (Default: None)</loggingpath>
        </echo>
    </server>
    <client>
        <crawler>
            <class>String - Required</class>
            <echo>
                <!--- The echo section itself is optional --->
                <verbose>Boolean - Optional (Default: None)</verbose>
                <logging>Boolean - Optional (Default: None)</logging>
                <loggingpath>String - Optional (Default: None)</loggingpath>
            </echo>
        </crawler>
        <echo>
            <!--- The echo section itself is optional --->
            <verbose>Boolean - Optional (Default: None)</verbose>
            <logging>Boolean - Optional (Default: None)</logging>
            <loggingpath>String - Optional (Default: None)</loggingpath>
        </echo>
    </client>
</config>
```

General options explanations follows:

1. `global`
    * `connection`
        * `address`: server's machine hostname.
        * `port`: port where server will be listening for new connections.
    * `feedback`: enable/disable saving of new resources sent to server. When clients send new resources to server and feedback is enabled, these resources are saved in the same file where the original resources are stored and then become part of the list of resources to be crawled. So, this could be used to do a snowball crawling, for example.
    * `echo`: global output configuration. Echo configurations placed here override any echo configurations in other sections of the configuration file. This can only be overriden by command line options.
        * `verbose`: enable/disable information messages on screen.
        * `logging`: enable/disable logging on file.
        * `loggingpath`: define the path of logging file.
    
2. `server`
    * `loopforever`: define if server should finish or wait when all available resources have been crawled. If disabled, the program just terminates when no available resource exists. Otherwise, the server asks the persistence handler for a new resource from time to time, waiting until one is returned. This is specially usefull in conjuction with the `feedback` option when new resources insertion rate is lower than resources crawling rate, avoiding the server to finish prematurely.
    * `persistence`: more than one handler can be specified here but only the first will be considered, as the server just uses one persistence handler.
        * `handler`
            * `class`: name of the class of the persistence handler to be used.
            * `echo`: local output configuration. Options explanations are the same as in the global section.
    * `filtering`: more than one filter can be specified here. In the case of sequential filters, they are executed in the same order that they appear here.
        * `filter`
            * `class`: name of the class of the persistence handler to be used.
            * `name`: filter name. If no name is given, the filter is named after its class name.
            * `parallel`: define if it is a sequential or parallel filter. If enabled, a thread is started everytime the filter is executed (for both apply and callback methods).
            * `echo`: local output configuration. Options explanations are the same as in the global section.
    * `echo`: local output configuration. Options explanations are the same as in the global section.

3. `client`
    * `crawler`
        * `class`: name of the class of the crawler to be used.
        * `echo`: local output configuration. Options explanations are the same as in the global section.
    * `echo`: local output configuration. Options explanations are the same as in the global section.
    

###Persistence handlers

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

###Filters configuration options
            
```xml
<filter>
    <class>SaveResourcesFilter</class>
    <name>Optional (Default: class name, i.e., SaveResourcesFilter)</name>
    <parallel>Optional (Default: False)</parallel>
    <handler>
        <class>Required</class>
        <!--- Other handler specific configurations--->
    </handler>
</filter>
```
