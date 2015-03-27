If you have [Fabric](http://www.fabfile.org/) installed, you can use it to start new clients both locally and remotely. All you have to do is to run the task `start_n_clients` (alias `snc`), specifiyng the number of clients to start, the working directory, the path to `client.py` (relative to working directory) and the path to the XML configuration file (also relative to working directory). 

In the case of local execution, you have to run the task `local_command` (alias `lcmd`) first. In the case of remote execution, you have to specify the hosts where to run the task, what can be done either in the command line or setting hosts values inside the fabfile. 

All `snc` parameters have a default value that can be modified inside the fabfile. Suposing you change the default values to ones corresponding to your enviroment, initializing new clients could be as simple as running 

    fab lcmd snc:n=5
    
to start 5 new clients in the local machine, and running

    fab snc:n=5,hosts="machine1;machine2"
    
to start 5 new clients on remote hosts *machine1* and *machine2*. 

The `snc` task uses Python's [`subprocess`](https://docs.python.org/2/library/subprocess.html) module to start new clients locally, so it works on both Linux and Windows enviroments. The remote execution code, however, assumes that remote hosts have `bash` available and uses shell commands to start new clients. This way, it was designed (and tested) only for remote Linux boxes.

Fabric uses SSH to communicate with remote machines and has many features that are worth to know, including support to key-based authentication and roles definition. Consult [Fabric's documentation](http://docs.fabfile.org/en/1.10/) to become familiar with all options available and be able to customize the fabfile to your needs.
