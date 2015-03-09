All server and client configurations are made in a XML configuration file. Logging and verbose options are also available through the command line and override the global settings specified in the configuration file. Type `python .\server.py -h` or `python .\client.py -h` to see more information about command line options.

###General

The example bellow shows a complete configuration file, with all available options. For each option, it also shows its value type, wether the option is required or not and what is the default value. Boolean options accepts the following values for `True`: `true`, `t`, `yes`, `y`, `on`, `1`; and the following values for `False`: `false`, `f`, `no`, `n`, `off`, `0`. In both cases, the values are case insensitive.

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
            * Other [handler specific configurations](https://github.com/fghso/camps-dct/wiki/Persistence-Handlers-Configurations).
    * `filtering`: more than one filter can be specified here. In the case of sequential filters, they are executed in the same order that they appear here.
        * `filter`
            * `class`: name of the class of the persistence handler to be used.
            * `name`: filter name. If no name is given, the filter is named after its class name.
            * `parallel`: define if it is a sequential or parallel filter. If enabled, a thread is started everytime the filter is executed (for both apply and callback methods).
            * `echo`: local output configuration. Options explanations are the same as in the global section.
            * Other [filter specific configurations](https://github.com/fghso/camps-dct/wiki/Filters-Configurations).
    * `echo`: local output configuration. Options explanations are the same as in the global section.

3. `client`
    * `crawler`
        * `class`: name of the class of the crawler to be used.
        * `echo`: local output configuration. Options explanations are the same as in the global section.
    * `echo`: local output configuration. Options explanations are the same as in the global section.
