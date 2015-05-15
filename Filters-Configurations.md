One filter is available by default, called `SaveResourcesFilter`. This is a post-processing filter that can be used to store resources sent by clients. While the `feedback` option allows resources to be saved in the same location of the resources beign collected, `SaveResourcesFilter` gives the possibility to save resources on different locations. 

The filter uses a persistence handler to actually store the resources, so [all handlers available](https://github.com/fghso/camps-dct/wiki/Persistence-Handlers-Configurations) to use with the server are also available to use with `SaveResourcesFilter`. The only specific configuration option of the filter is exactly the persistence handler to be used, as can be seen in the example bellow:
            
```xml
<filter>
    <class>SaveResourcesFilter</class>
    <name>String - Optional (Default: class name, i.e., SaveResourcesFilter)</name>
    <parallel>Boolean - Optional (Default: False)</parallel>
    <persistence>
        <class>String - Required</class>
        <!--- Other handler specific configurations --->
    </persistence>
</filter>
```
