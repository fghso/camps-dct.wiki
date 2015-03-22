While server is running some management operations can be done through the script `manager.py`. Type `python manager.py -h` to see usage instructions and a summary of all available operations. Bellow is a more detailed description of each operation supported:

1. Remove clients
    
    This operation can be used to disconnect clients in a safe manner or remove from the server's list clients that are already disconnected. In the first case, when a remove request is made the server waits for the client to make contact to signal it for finalization. This way, the client has a chance to complete its current work before execution interruption. It is possible to specify multiple clients at once to be removed, just giving multiple IDs (or hostnames) separated by spaces. When a hostname is given, all clients from that host are removed. It is possible to give a range of IDs of clients that have to be removed too. The range is specified in the form *minID:maxID* (e.g, 2:6 will remove clients with IDs 2 to 6, inclusive). Besides, there are also two keywords that can be used: *disconnected* and *all*. As the names implies, the first keyword removes all disconnected clients and the second keyword removes all clients. IDs, hostnames, ranges and keywords can be used togheter in the command line, separated by spaces.
<br /><br />
2. Reset resources status
	
    Turn all resources in the specified status category into AVAILABLE. For safety, only resources in categories FAILED and ERROR can be reseted while there are clients connected. There must be no client connected to be possible to reset resources in categories SUCCEEDED and INPROGRESS.
<br /><br />
3. Shut down server
	
    Interrupt all data collection process in a safe manner. When a shut down request is made the server waits for each client to make contact to signal it for finalization. This way, all clients have a chance to complete their current work before execution interruption. After all clients have been finished the server shuts down all filters, then the persistence handler and, at last, itself.
<br /><br />
4. Show collection status

    * Basic status (*default*): Show some basic status information about all connected clients as well as a brief information about the whole collection process. If no command line option is choosen when running the manager, this is the option that is used by default.
    * Raw status: Show all status information sent by the server without much concern about information presentation. This option is specially usefull when investigating any possible problems in the collection process.
    * Extended status: Show more complete status information about all connected clients as well as some statistics about the whole collection process (current session and global).
    