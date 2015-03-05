There are three aspects in the data collection program that can be customized: crawler, persistence and filters. You can extend and/or modify these aspects to suit your needs. The crawler must be customized in order to the program to be usefull. Persistence and filters customizations depends on your scenario. 

Taken together, the customizations available makes possible to adapt the program for many different data collection setups.

### Crawler

The program expects that you provide an implementation for the crawl method of a BaseCrawler derived class. The implementation that you provide is the one that actually do the collection of the resource, as this task varies according to resource type, resource origin and other things related to the data that you want to get.

Crawler customizations must be done in the file `crawler.py`. See the internal documention in this module for implementation details.

### Persistence

Persistence customization may be important if the default persistence handlers, available in `persistence.py`, do not fit your scenario. The existence of the persistence layer adds a lot of flexibility in the program, as all issues related to resources storage can be abstracted by the server. If you need, for example, to use a not supported DBMS, you just have to create a persistence handler for it, derived from BasePersistenceHandler or a subclass of it.

The default persistence handlers can also be extended to support specific features. For example, FilePersistenceHandler can easily be extended to support other file types beyond JSON and CSV. 

### Filters

Filters are stored in the file `filters.py` and are a completelly optional part of the program. You can use it, for example, to implement code that have to do some processing for all clients, sharing data among clients or maintain common state. Each filter has methods to execute code before and after the crawling of a resource, so they can also be used to modify, validate or store information at these two moments.

There is one filter that comes by default in the program: SaveResourcesFilter. This filter can be used to store resources sent by the client. Different from server's feedback option, however, this filter does not save the resources in the same place where the original resources are stored. Instead, SaveResourcesFilter uses a persistence handler to take care of low level persistence details. So, it serves also as an example of how you can use persistence handlers in other parts of the code.
