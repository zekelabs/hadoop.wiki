# Hadoop Fundamentals

1. HDFS - Distributed Storage
2. YARN - Distributed Execution
3. MapReduce - Functionality

## HDFS

Cluster - Group of machines, each machine is known as node

Each cluster have one name node & many data nodes.

Name node manages entire cluster's file system.
   - How to reach the file .i.e directory structure
   - Meta data of the file like author, file name, size, permissions etc.
 
Data node is where data is actually stored.
   - Data physically stored here

_Example - Huge log file, find number of 'hello' in that_

1. Entire file is broken down into 128 MB blocks.
2. 128 MB because, IO/hard-disk access is optimized for this size of memory read/write
3. For example, lets assume we now have 8 blocks.
4. And, cluster is made up of 4 data-node & one name-node.
5. Each data-node will contain 2 blocks. And, name-node will contain block location of each file.

    Information in name-node
    File-Name  |  Block-Number  |  Data-Node-Number


Data Corruption can happen because of low cost infra
1. Any block may get corrupted
2. Node can get corrupted
3. Multiple nodes can get corrupted

To handle this, what hadoop provides is redundancy framework  to make system highly available.Each block is replicated & 
stored in different data node. Name-node should contain the backup node information so that it can re-route in case of failure.
 
## MapReduce
It provides definition of the action that has to be done on each data node ( Mapper )& merging the results in one node ( Reducer )
Map - Process each block
Reduce - Take all results to one node and combine them.
MapReduce abstracts programmer from all complications. The two functions that we have to define are - map() & reduce()

As per above example,
1. Mapper will find 'hello' in each block. Each node can have multiple blocks.
2. After executing of mapper, each block will generate results.
3. Result of each block is bought to one data-node, where it is merged/reduced by Reducer algorithm.
 
As long as you can break the solution of the problem into mapper & reducer, you can parallelize  it.

## YARN - Yet Another Resource Negotiator
1. YARN manages resources of Hadoop cluster. Multiple MapReduce Jobs can be running in Hadoop cluster. YARN manages multiple map-reduce jobs running on the cluster.
2. YARN monitors for failure & assigns new node when others fail.
3. It finds where & how to execute map-reduce

 








