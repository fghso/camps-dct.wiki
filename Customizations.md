There are three aspects in the data collection tool that were made with customization in mind: crawler, filters and persistence. The crawler must be customized in order to the program to be usefull. Filters and persistence customizations depends on each users' particular scenario. 

The possibility to modify and/or extend these aspects of the program allows to easily adapt it for many different data collection setups.

### Crawler

The program expects that you provide an implementation for the `crawl` method of a `BaseCrawler` derived class. The implementation that you provide is the one that actually do the collection of the resource, as this task varies according to resource type, resource origin and other details related to the data that you want to get.

See the internal documentation of the `crawler` module for implementation details.

### Filters

Filters are a completely optional part of the program. You can use them, for example, to implement code to do some processing for all clients, as when you want to share data among clients or maintain common state information. Each filter has methods to execute code before and after the crawling of a resource, so they can also be used to modify, validate or store information at these two moments.

There is one filter that comes by default in the program: [`SaveResourcesFilter`](https://github.com/fghso/camps-dct/wiki/Filters-Configurations). It serves not only as an example of how a filter can be implemented, but also shows how persistence handlers can be used in different parts of the tool other than `serverlib`.

### Persistence

Persistence customization may be important if the default persistence handlers do not fit your scenario. If you need, for example, to use a not supported DBMS, you just have to create a persistence handler for it, derived from `BasePersistenceHandler` or one of its subclasses.

The default persistence handlers can also be extended to support specific features. For example, [`FilePersistenceHandler`](https://github.com/fghso/camps-dct/wiki/Persistence-Handlers-Configurations#filepersistencehandler) can easily be extended to support other file types beyond CSV and JSON.
