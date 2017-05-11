# Prerequisites
*  [sbt](http://www.scala-sbt.org/download.html)
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) (OpenJDK might work, but we used the Oracle JDK 8)
* [MariaDB](https://mariadb.org/) >= 10.1.0
* [Vagrant](https://www.vagrantup.com/) >= 1.9.3
* a hypervisor, for example [VirtualBox](https://www.virtualbox.org/)
* sourcecode of the Cluster (if you have found this wiki than you also have found the sourcecode)

# Installation
1. create a new database, which will be used by the cluster
2. navigate to ```project_root/src/main/resource```, make a copy of ```db.conf.example```, rename it to ```db.conf``` and edit the```db.conf```to provide the data for your database
3. navigate to the project root, type ```sbt assembly``` and get a cup of coffee (this may take a few minutes)
3. navigate to ```project_root/target/scala-*.*/``` (where \*.\* is your Scala version) - there should be a ```Clustering.jar``` file

That's it! The cluster can now be started (read [here](basics/3-how-to-start-the-cluster)) and tasks can be sent to it (read [here](basics/2-how-to-write-tasks-for-the-cluster) and [here](basics/4-how-to-execute-tasks-in-the-cluster))
