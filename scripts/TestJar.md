# PURPOSE
Creates a small TestJar file that can be uploaded to the cluster.

The script performs the following operations:
* Get a minimal Ubuntu 16.04 Vagrant Box image & deploy that image
* Install Apache2, start it and overwrite the default index.html with something smaller
* Run 100x a simple GET request against that webserver
* Wait 20 seconds before completing the task - this should simulate a long task run (on a single virtual machine this will take approximately 33 minutes)

---
# LOCATION
The build script can be found at ```PROJECT_ROOT/scripts/create_test_jar.sh```

The source files can be found at ```PROJECT_ROOT/scripts/.TestJarData/```

---
# CONTENT
* ```TestConfig.java``` - contains the Vagrant / VM configs
* ```TestTasks.java``` - contains the actual tasks
* ```create_test_jar.sh``` - build script
