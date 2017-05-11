## Internal Structure:
![Hierarchy](/uploads/b61a3eae7bd67f244fcd8e9c31b925a1/Hierarchy.png)
#### Explanation:
###### 1. /
This is the "root" node. Every actor has a parent actor - top level actors have this one as parent.

###### 2. APIActor
This Actor provides an API / HTTP endpoint that can be used for multiple things:
* Upload new ```.jar``` files that contain tasks.
* List all (previous) task runs and provide a detailed report for each run
* Show the current (live) actor hierarchy
Please check the 'Cluster api' section of the wiki for more information.

###### 3. DBActor
This Actor is responsible for the persistence / this actor is the connection between the cluster and the database.

###### 4. ExecutorDirectoryServiceActor
This Actor keeps track of all physical nodes. If a new executor is required, than this actor is being queried and responses with the address of a physical node. This address can be used to create a new remote ExecutorActor (see TaskActor for further details)

###### 5. GlobalStatusActor
This Actor keeps track of the *health* status (CPU load, RAM load, ...) of all attached nodes. Useful for loadbalancing of the executors and a good hint for the overall cluster load.

###### 6. InstanceActor
This Actor keeps track of all uploaded task runs / ```.jar``` files. For every uploaded file it creates a new DistributorActor.
If an VMProxyActor requests a new task than it sends its request together with information about what version is deployed on the VM - the InstanceActor then searches for a suitable instance (one with a matching version) an forwards the request.

If one of its children dies than this means that the task run is completed and all tasks have been processed.

###### 7. DistributorActor
Sometimes tasks might affect other tasks (e.g. if one task changes a global configuration than the concurrent execution of this task might affect other tasks that are being executed on the same machine), which is why a separation between tasks that should be run on a ```SINGLE_INSTANCE``` and tasks that can safely be executed together with other tasks in a ```GROUP``` is necessary.

Every DistributorActor can have many instances of SingleInstanceActors / GroupActors as its children.

If a DistributorActor has no more children, than this means that all tasks that belong to a specific task run have been processed - in this case the actor kills itsself.

###### 8. SingleInstanceActor / GroupActor
Those actors have two different purposes:
   * They act as an identifier - a SingleInstanceActor will always only be responsible for tasks that should be run on a single instance, while a GroupActor will always only be responsible for tasks that can be safely executed in parallel.
   * They are the core of the whole task-dependency-management (see [this](/basics/how-to-execute-tasks-in-the-cluster#3-annotate-methods-and-classes-with-clustering) for further information about how the task dependency works)

Each SingleInstanceActor / GroupActor contains two lists:
   * A list that contains all children of type TaskActor (all tasks that are part of the current level in the dependency tree)
   * A list that contains all children of type SingleInstanceActor / GroupActor (the next level in the dependency tree)

If a SingleInstanceActor / GroupActor receives a ```GetTask``` request it will forward it to all its TaskActors if there are any - if not, than this means that the current level in the dependency tree is done. In this case the request is forwarded to all its (SingleInstanceActor / GroupActor) children.

If a SingleInstanceActor / GroupActor has no more children (neither TaskActor nor SingleInstanceActor / GroupActor) than this means that all tasks have been processed - in this case the actor kills itsself.

###### 9. TaskActor
There is one actor of this kind for every task. If it is free (its task is currently to being executed) it will offer itsself if it receives a ```GetTask``` request from a VMProxyActor. If the sender is happy with this task than the TaskActor will request the address of a physical node from the ExecutorDirectoryServiceActor in order to create a new remote ExecutorActor. After that the task is passed to the ExecutorActor which itsself executes the task against the target VMProxyActor.

###### 10. NodeMasterActor
This is the parent of all NodeActors. Everytime a new physical node that is capable of hosting a virtual machine joins the cluster than this physical node is registered by the NodeMasterActor and a new NodeActor will be created on it.

###### 11. NodeActor
There is one NodeActor on every physical node in the cluster. The NodeActor is responsible for the management of all virtual machines that run on its physical node - it will request information about what should be deployed from the InstanceActor and will configure & create virtual machines according to the deploy information.

In our cluster a virtual machine instance consists of the actual virtual machine (managed by [Vagrant](https://www.vagrantup.com/)), a VMActor and a VMProxyActor.

###### 12. VMActor
This actor is responsible for managing its virtual machine. It is the (managing) interface between the cluster and the VM.

###### 13. VMProxyActor
This actor is responsible for the communication with the virtual machine.

If you write code that should be executed in the cluster you cannot know things like the ip address of the target vm, its port configuration (multiple virtual machines on one host can result in ports conflicts) and other parameters. The good news is - you do not need to take care of those things! You simply write the task and the VMProxyActor will *translate* your request to the virtual machine in a way that all those missing / unknown parameters are filled out correctly!

It gets even better: You can write tasks in a way that they can be executed locally in your prefered IDE. Once you upload them to the cluster the cluster will automatically change the task in a way that all requests that are being made in the task will first be transported to the physical target node before they are actually executed. This makes writing cluster-runnable tasks very easy!
