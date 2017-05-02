## Q: What happens if I somehow disconnect a client hosting a virtual machine from the cluster in a very ungraceful way?
A: The master node will recognize the unreachability of the node and will stop all executors that currently perform  tasks on the node. All affected tasks will be resetted. Don't worry, apart from a increased runtime there is nothing that you need to be afraid of :wink: 

## Q: What happens if I somehow disconnect a client hosting a executor from the cluster in a very ungraceful way?
A: The master node will recognize the unreachability of the node and will reset all affected tasks.

## Q: What happens if I somehow disconnect the master node from the cluster?
A: Well it depends whether or not the device is still running - if so, than the tasks will still be (locally) executed (of course only if there is a virtual machine on the master node). If you somehow manage to restore the network connection than clients can again join the cluster.

## Q: And what happens if the master node is not running anymore?
A: Well then you are f*cked :shit: 