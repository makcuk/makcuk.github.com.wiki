## Architecture overview

NimbusFS is a really distributed networked file system, designed to run over thousands of storage nodes in WAN environment, without any point of failure. Base set of requirements was:

* Storage network should be self-organized graph with many to many model
* No central servers, like metadata, config or any other servers required
* Each node in network should provide same services as any other node 
* DHT based storage with O(1) lookups
* Encrypted node-node connections
* Replication of data should be a part of storage network
* Client can override network replica set and increase replica count for selected set of data
* X.509 based authentication, block chipher encryption on client-side
* Metadata should be a part of client data and also encrypted and replicated
 
### Network 

NimbusFS is a application which runs on the top of Fabnet network. Fabnet is a network controller code which organizes connected graph of nodes with primary and redundant links. There is no need to specify this links, network organizes itself based on connectivity factor (default is 3) and delay times between nodes. Typical network can look like this

![Fabnet network topology](http://nimbusfs.org/wiki_img/fabnet_topology.png)

## Comparing with classic distributed filesystems