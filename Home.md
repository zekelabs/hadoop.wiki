# Hadoop Fundamentals

1. HDFS - Distributed Storage
2. YARN - Distributed Execution
3. MapReduce - Functionality

HDFS

Cluster - Group of machines, each machine is known as node

Each cluster have one name node & many data nodes.

Name node manages entire cluster's file system.
   - How to reach the file .i.e directory structure
   - Meta data of the file like author, file name, size, permissions etc.
 
Data node is where data is actually stored.
   - Data physically stored here

Example - Huge log file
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
 
 











