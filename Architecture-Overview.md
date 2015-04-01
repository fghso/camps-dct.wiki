The data collection tool was built as a simple client-server program. Every resource that needs to be collected is identified in the program by an ID. For example, the resources could be web pages, which are identified by their URL, or they could be users in a social network, which are identified by their user ID code. The server is responsible for distribute resource IDs among clients and maintain the collection status of every resource. Clients are responsible for calling the code written by the user to do the actual crawling of the resources sent by the server. 

To allow customizations and extensions, the tool has a modular design, as shown in the following figure:

![Architecture Overview Schema](https://raw.githubusercontent.com/wiki/fghso/camps-crawler/images/architecture.png)

Everything starts by running the `server` executable module. After some initialization procedures, this module transfers control to the `serverlib` module, where resides the code to handle requests. `serverlib` is the heart of the server side of the tool. For each new client a new thread is started encapsulating a loop where all transactions between the server and this new client are dealt with. Management operations (like remove clients and shut down server) are also performed by `serverlib` module in response to requests made by the `manager` module.

Clients are started by running the `client` executable module. This module takes care of all interactions with the server, leaving the real process of data collection to the `crawler` module. The code to do the crawling is written by the user inside the `crawler` module.

`serverlib` is also responsible for the application of filters. Filters are segments of code stored in the `filters` module that can be executed before a resource is sent to a client and/or after the resource has been crawled. Filters are not essential to the regular work of the server. They were implemented as a way to easily allow pre and post-processing of resources when the scenario requires it.

Finally, at the bottom level of the architecture is the `persistence` module, containing persistence handlers. The main purpose of persistence handlers is to load and save information about the resources being processed. The handlers in this module provides a common interface to persistence operations, freeing the server of the duty to know if the resources are being stored in a file or in a database and how to deal with the particular details of each persistence alternative. The `persistence` module can also be used by filters (in fact, it can even be used in the `crawler` module if the user wants to).

To give a better idea about how these modules work together, one request round of the program is described bellow:

    1. Server starts
    2. Client starts
    3. Server receives a client request for connection. It starts a new thread to handle requests for this new client
    4. Client requests a new resource ID to crawl
    5. Server talks with persistence layer to obtain a resource ID not yet crawled
    6. Having a resource ID to send, server first applies pre-processing filters (if there are any filters to apply)
    7. Server sends the resource ID and filters results to client
    8. Client calls user code to do the actual crawling of the resource
    9. Client sends the results of the crawling process to server
    10. Server calls back post-processing filters (if there are any filters to call back)
    11. Server talks with persistence layer to save the status of the crawling process for that resource
    12. Back to step 4
    