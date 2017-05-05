# How to execute tasks in the cluster?
## 1) Create the Clustering.jar dependency file
   * Navigate to the project root
   * Type ```sbt assembly ```, which will create the Clustering.jar dependency file in ```PROJECT_ROOT/target/scala-2.12/Clustering.jar```

## 2) Add the Clustering.jar dependency file to your project
Depending on what IDE you are using there are several possibilities to achieve this goal. Please use [Google](http://www.google.com) for further information.

## 3) Annotate methods and classes with @Clustering
The Clustering annotation consists of multiple different fields that can be used to change the behavior in the cluster:
   * ```String id``` - Task identifier; Concatenated with the package name this is the unique identifier
   * ```ClusterType clusterType``` - Task type; Defines whether the task should run on the target exclusively (```SINGLE_INSTANCE```) or if can be run with multiple other tasks on the same target (```GROUPING```); This is very useful if you have tests that might affect other tests.
   * ```Array[String] members``` - Task dependency tree:<br>
<img src="/uploads/dfe89d2ac681f5333c25e973eade6874/dependency_tree.svg" width="200"><br>
In this example all ```C``` tasks depend on ```B2``` and all ```B``` tasks depend on ```A```, which means that the tasks will be executed if and only if all of their ancestors were executed without an error.
The ```members``` arrays would look like the following:
      * A: ```members = ["A"]```
      * B1: ```members = ["A", "B"]```
      * B2: ```members = ["A", "B"]```
      * C1:```members = ["A", "B", "C"]```
      * C2:```members = ["A", "B", "C"]```
   * ```TrafficLoad expectedTraffic``` - Indicates whether this task will send much data over the network (```MAJOR```) or if it will not send that much traffic (```MINOR```). The Cluster will try to put the source of the data (the *executor*) and the target on the same machine in order to prevent a slow-down of the task execution due to network overhead.

## 4) Create a target configuration
The basic idea of this cluster is to provide a scalable and distributed environment that runs tasks against multiple instances of an application that run on multiple virtual machines - and those machines need to be configured. This can be done through a specific config class that needs to be present in the jar file that contains the tasks.
Simply add a class that implements the ```vm.VmEnvironment``` interface and implements its ```public VagrantEnvironmentConfig createEnvironment()```-method. For further details about what can be configured please see the example file (TODO)

## 5) Create a TaskJar.jar file
Depending on what IDE you are using there are several possibilities to achieve this goal. Please use [Google](http://www.google.com) for further information.
Note: there is no need to include the Clustering.jar dependency in the final TaskJar.jar file!

## 6) Upload the TaskJar.jar file to the Cluster
   * If the cluster is already running you can upload the file via a regular ```POST``` request that contains the file to ```http://SEEDNODE_ID:8080/api/upload```
   * In case the cluster is not running, you can include the file through the start argument ```-i PATH/TO/FILE```; Example: ```java -jar Clustering.jar master -i /home/user/TestJar.jar```