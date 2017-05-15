Basic usage:
```
user@clustering:~> java -jar Clustering.jar --help
Cluster 0.1 alpha
Usage: Cluster [master|client] [options]

  --debug                  Start in debug mode
  --verbose                Verbose mode
  -p, --port <value>       Use Port [Default: 2550]
  --help                   prints this usage text
Command: master [options]
run as master
  --db <db.conf>           db config file
  -i, --input <task jar>   jar file that contains the tasks
Command: client [options]
run as cluster client
  -s, --seed-node <seed-node-ip:seed-node-port>
                           manually choose seed node ip
  --without-vm             client should not provide VMs
  --without-executor       client should not provide Executors

```

The ```Clustering.jar``` file can be executed in two different modes: *MASTER* and *CLIENT*.

## Running the Cluster *MASTER* node
The *MASTER* node is the core of the clustering system. It is the main entry point for all *CLIENTS* (it is the *seed-node*) and is responsible for managing the tasks (and their dependencies), the persistence (the database) and the executors (small units that run the actual tasks). You can unplug / kill / erase / set on fire every physical node except for the *MASTER* node - if the master is gone, than the cluster is gone.

In order to execute the provided tasks you do not necessarily need any *CLIENT* nodes - by default the master will (if the machine has enough resources) start as many virtual machines as possible and will create executors that run the tasks against the virtual maschines. 

The master can be started with the ```master``` command line argument.
If you want you can provide a jar file that contains tasks + target configuration (see [How to execute tasks in the cluster](/basics/how-to-execute-tasks-in-the-cluster#4-create-a-target-configuration)) as command line argument.

Example: 
* ```java -jar Clustering.jar master``` starts the master - you still need to provide a jar file that contains the tasks
* ```java -jar Clustering.jar master -i PATH/TO/FILE``` starts the master and includes a jar file that contains the tasks. You still can add more jars through the API - those jar files will be executed on a 'first-come-first-serve' base

## Running the Cluster *CLIENT* nodes
By default the *MASTER* node creates a few virtual machines and runs tasks against them. In order to speed-up such a task-run you can add as many physical nodes to the cluster as you want & have. In theory a client with the same computation power as the master will speed-up such a run by the factor of 2!

In order to start a client node you have to provide the ```client``` command line argument together with the ip-address and port of the *MASTER* node (the seed-node).
Example: ```java -jar Clustering.jar client -s 192.168.0.1:2550```

Sometimes there might be a use case for a client that *only* hosts virtual machines *or* executors. Theoretically you could include IoT devices or your smartphone into the cluster - usually there are not enough resources on such devices to host virtual machines, but they still can be used to perform the actual tasks :stuck_out_tongue_winking_eye: 

For such a use case there are two optional command line arguments:
* ```--without-vm``` will prevent the client from starting / hosting virtual machines
* ```--without-executor``` will prevent the client from hosting executors; in this mode the client will only host virtual machines

Note: a combination of both flags makes no sense and is prohibited / will prevent the *CLIENT* from being started.