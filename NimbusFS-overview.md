[NimbusFS home](http://nimbusfs.org)

# Contents
<p><a href="#arch">Architecture overview</a></p>
<p><a href="#network">Network basics</a></p>
<p><a href="#ddht">DDHT block storage and replication</a></p>
<p><a href="#metadata">Metadata</a></p>
<p><a href="#client">Client operations</a></p>


<a id="arch"></a>
## Architecture overview

NimbusFS is a really distributed networked file system, designed to run over thousands of storage nodes in WAN environment, without any point of failure. Base set of requirements was:

* Be [RAIN](http://www.nasuni.com/blog/108-rain_how_the_cloud_protects_your_data) concept compatible 
* Should have Eventual consistency of data based on CAP theorem
* Should introduce data versioning and snapshots
* Storage network should be self-organized graph with many to many model
* No central servers, like metadata, config or any other servers required
* Each node in network should provide same services as any other node 
* DHT based storage with O(1) lookups
* Encrypted node-node connections
* Replication of data should be a part of storage network
* 100% client isolation, no intercommunication or sharing between clients data sets
* Client can override network replica set and increase replica count for selected set of data
* X.509 based authentication, block chipher encryption on client-side
* Metadata should be a part of client data and also encrypted and replicated
 
<a id="network"></a>
### Network basics

NimbusFS is a application which runs on the top of Fabnet network. Fabnet is a network controller code which organizes connected graph of nodes with primary and redundant links. There is no need to specify this links, network organizes itself based on connectivity factor (default is 4) and delay times between nodes. Typical network can look like this

![Fabnet network topology](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/fabnet_topology.png)

Each node keep it's connection with minimum 4 (default) peers as a connection pool and track this links reliability periodically. 

> Fabnet works with instances called *Operations*, they are a plugins to Fabnet core which have access to network resources and can communicate through Fabnet cloud. For storage services DDHT operations are used, but there is possibility to have another Operations mixed in, for example *Computing operations* can co-exist and perform distributed computing using Fabnet layer to synchronize algorithm and *DDHT Operations* for data pipelining. 

<a id="ddht"></a>
### DDHT block storage and replication

There is no file concept in NimbusFS storage network, it's operates with data blocks. Data block can contain any type of information and it is addressed by a hash key in DHT. 
>DDHT is a Dynamic Distributed Hash table technology, very similar to classic key/value hash table but 
>keys are in selected range and distributed over nodes. Based on hash function you can trust that 
>there is impossible to have key conflict across your distributed hash table. 
>More on [Wikipedia](http://en.wikipedia.org/wiki/Distributed_hash_table)

NimbusFS DHT size is 2^160, so theoretically, it can store 2^160 data blocks. Let's assume that average data block size is 64Mb (this is based on tests) and this gives us very huge theoretical filesystem size _2^160 * 0.064 = ~9.35*10^46 Tb_ of data. However, in real world scenario amount of data in one single filesystem will be smaller by practical reasons (there is no so much information on the Earth right now). 

DHT in NimbusFS is dynamic, during network startup DHT range goes to first node in network

![First node](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/full_dht_range.png)

then, when second node arrives, after handshake they split full range in two

![Second node arrives](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/dht_two_nodes.png)

When next node comes, range goes to be split one more time in two

![Third node arrives](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/dht_three_nodes.png)

So, after whole network setup is done, whole range splits between all nodes in network equally. Each data block which is placed into storage network have a key id which assigns it to node which holds this range. 

>Block key calculated as _hashfunc(node_id + timestamp)_

When block arrives into storage network, it goes to be replicated based on network replica count. In this case, replica block keys a generated in such way to be equidistant between each other to place blocks copies to another storage network nodes. 

![Block and replicas](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/block_replicas.png)

But what happens if we one of nodes goes down ? In this case, range which assigned to node will be merged with other node range in direction to 0. After this, node which takes that range start serving largest range in network. When node comes back, largest range in DHT split in two and it gets it's range back. If there were any new data placements into that range, this blocks will be copied to returning node.
> This process is called *resumption*. During it, timestamps and keys compared, and if there is newer block with same key, it overwrites old one

Here is drawing of how ranges merges when Node3 goes down

![Merge ranges](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/dht_merge_range.png)

As there are replicas of initial data block, users of filesystem will not see any service interruption, theirs data will be served as usual. 

>There are two settings about replica count - one is *network replica count* which is network-wide (default 3) and *client replica count* which can be set by client for selected number of files/folders. In case of network replicas, NimbusFS can check existent replica count for each block and restore number of redundant copies in case of missing ones. This process can be configured to start periodically or automatically on range changes, in this case only range which is changed goes to replica restore. 

<a id="metadata"></a>
### Metadata

Each filesystem requires metadata - a structure where information about files stores. NimbusFS handles metadata information for each client isolated and there is not possible to access other client metadata. Metadata is key for whole client information, because only there exists mapping between actual filename and data block key id's and versioning information. 

![Metadata](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/meta_structure.png)

In NimbusFS metadata is a special kind of key-value database, which stores in the same storage network as other data. The only difference between regular block is that key id for metadata derived from internal client identification, used to initially get client metadata during connection. So here is a great benefit over traditional MDT/OST separation - no need to have dedicated metadata servers which means no potential failure, replication mechanism works for metadata blocks also, clients are very well isolated between each other.  

Metadata also stores version information in journal-style form. All metadata operations are logged and it is possible to undo/redo changes with metadata information. 

As metadata is only key to filesystem data, it should be easy located by client code. In this case each client metadata block key id is a result of hash function over customer CN attribute in X.509 certificate used during authorization (default). 

<a id="client"></a>
## Client

NumbusFS requires that some portion of filesystem job performs in client portion of code. This includes:

* Metadata operations
* Encryption
* Data cache

Default NimbusFS client provides a library which can be used directly in software or filesystem can be exported through internal Webdav server. 


![Client architecture](https://github.com/makcuk/makcuk.github.com/blob/master/wiki_img/client_network.png)

#### Network and Authentification
All clients of Nimbus Filesystem should have their own certificate, which allows them to access network. Such certificates are signed by network clients key and connection can be established only with valid, signed and not expired certificate. 

Certificates are located in key store device in PKCS#12 format, which requires a pin-code for access. This pin-code requires to be entered once NimbusFS client code establishes first connection to network. If there are no valid certificate, client software will offer certificate generation. Process is fully compatible with x.509 PKI process, when key pair and certificate request generated on client machine, and signed by CA. In case of NimbusFS, current CA implementation requires that CN= filled by a special token id. Contact your system administrator or service operator to obtain such token id. 
* Current implementation uses USB flash drives as a container for key chain. After initial format during first network connect, that flash drive become a key chain storage plus additional FAT filesystem.

#### Filesystem operations
First of all, as there was mentioned in upper section about network, Fabnet with DDHT stores only blocks. That's why, client software translates incoming files into blocks, sends into storage network and vice-versa.
When file arrives to client for uploading it splits into blocks and each block goes through *Security Provider* which performs optional encryption (for GUI client with Webdav, encryption is always _On_). Depending of settings it's possible to select different ciphers for encryption, default is AES-CBC. Key for encryption is derived from user certificate (see source code).
>There is effort for supporting GOST ciphers for some countries with special versions of USB Tokens, stay tuned

After encryption, blocks are placed to outgoing queue. There are settings for number of outgoing sessions and upload manager takes this into account during uploading to network. In network, each block is assigned a key id in DDHT key space and placed to selected node. See Fabnet operations.

#### Cache

When files placed to client cache, all access to them served from this cache, but when there is no file locally, it goes to Download manager, which performs search through DDHT and finds all blocks for selected file. Search requests can return primary block id's or replicas, there is no matter which one will be taken by Download manager. After blocks download complete, Security manager performs decryption of each block. If decryption failed, this produce errors. 

>Setting cache size limit to 0 will produce such configuration, which can act as local encrypted drive with cloud synchronization.