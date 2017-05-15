# Prerequisites
*  [sbt](http://www.scala-sbt.org/download.html)
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) (OpenJDK or Oracle JDK 8)
* [MariaDB](https://mariadb.org/) >= 10.1.0
* [Vagrant](https://www.vagrantup.com/) >= 1.9.3
* a hypervisor, for example [VirtualBox](https://www.virtualbox.org/) (every hypervisor that is supported by Vagrant should work, we used VirtualBox 5.1.22)
* sourcecode of the Cluster (if you have found this wiki than you also have found the sourcecode)

---

# Installation
1. create a new database, which will be used by the cluster
2. navigate to `project_root/src/main/resources`, make a copy of `db.conf.example`, rename it to `db.conf` and edit the `db.conf` to provide the data for your database^1
3. navigate to the project root, type `sbt assembly` and get a cup of coffee (this may take a few minutes)
3. navigate to `project_root/target/scala-*.*/` (where `*.*` is your Scala version) - there should be a `Clustering.jar` file

That's it! The cluster can now be started (read [here](basics/3-how-to-start-the-cluster)) and tasks can be sent to it (read [here](basics/2-how-to-write-tasks-for-the-cluster) and [here](basics/4-how-to-execute-tasks-in-the-cluster))

---

# Usage
In order to run the Master you will need a [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) and a configured [MariaDB](https://mariadb.org/).

In order to run the Client you will only need a [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

---

^1 or add your `db.conf` when starting the cluster master node as parameter `--db db.conf`.
Check out the *'Basic usage'* section ([How to start the cluster](basics/3-how-to-start-the-cluster)).
