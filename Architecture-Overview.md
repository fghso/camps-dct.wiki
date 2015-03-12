The data collection code is built as a simple client-server program. Every resource that needs to be collected is identified in the program by an ID. For example, the resources could be web pages, wich are identified by their URL, or they could be users in a social network, wich are identified by their user ID code. The server side is responsible for distribute resource IDs among clients and maintain the collection status of every resource. The clients are responsible for calling the code written by the user to do the actual crawling of the resources sent by the server. 

To allow extensions and customizations, the server side of the program was designed in layers. 

At the top level is the request handling code (`serverlib.py`). The server starts a new thread for each new client, encapsulating a loop where all transactions between server and client are dealt with. Managment operations (like remove clients and shut down server) are also performed by this code in response to requests made by the manager (`manager.py`).

The next layer is the filters layer. Filters (`filters.py`) are segments of code that can be executed before a resource is sent to a client and/or after the resource have been crawled. Filters are not essential to the regular work of the server. They were implemented as way to easily allow pre and post-processing of resources when the scenario requires it.

Finally, at the bottom level is the persistence layer (`persistence.py`), whose main purpose is to load and save information about the resources beign processed. This layer provides a common interface to persistence operations, freeing the server of the necessity to know if the resources are beign stored in a file or in a database and how to deal with the particular details of each persistence alternative. The persistence layer can also be used with filters (in fact, it could even be used in the crawler, at the client side, if the user wants to).

To give an idea on how these things go togheter, one request round of the program is described bellow:

    1. Server starts
    2. Client starts
    3. Server receives client request for connection. It starts a new thread to handle requests for this new client
    4. Client requests a new resource ID to crawl
    5. Server talks with persistence layer to obtain a resouce ID not yet crawled
    6. Having a resource ID to send, server first applies pre-processing filters (if there are any filters to apply)
    7. Server sends the resource ID and filters results to client
    8. Client calls user code to do the actual crawling of the resource
    9. Client sends the results of the crawling process to server
    10. Server calls back post-processing filters (if there are any filters to call back)
    11. Server talks with persistence layer to save the status of the crawling process for that resource
    12. Back to step 4
