## Detailed Steps for Hadoop Installation

1. Install Ubuntu on VM on Machine directly
2. Download Hadoop from here http://www-us.apache.org/dist/hadoop/common/hadoop-2.7.3/
3. Install Java 8 in Ubuntu
   - sudo add-apt-repository ppa:webupd8team/java
   - sudo apt update; sudo apt install oracle-java8-installer
   - To confirm installation java -version
4. Go to the place where Hadoop package is present 
   - tar -xvf hadoop-2.7.3.tar.gz or use archive to untar it.
   - cd hadoop-2.7.3  to go in hadoop directory
      Output looks like
      bin  etc  include  lib	libexec  LICENSE.txt  logs  NOTICE.txt	README.txt  sbin  share
   - cd bin. This is the place where all hadoop executables are present. 
      container-executor  hadoop  hadoop.cmd	hdfs  hdfs.cmd	mapred	mapred.cmd  rcc  test-container-executor  yarn	yarn.cmd
   - To check if installation is fine

`zekelabs@ubuntu:~/Downloads/hadoop-2.7.3/bin$ ./hadoop`
`Usage: hadoop [--config confdir] [COMMAND | CLASSNAME]`
  `CLASSNAME            run the class named CLASSNAME`
 `or`
  `where COMMAND is one of:`
  `fs                   run a generic filesystem user client`
  `version              print the version`
  `jar <jar>            run a jar file`
                       `note: please use "yarn jar" to launch`
                             `YARN applications, not this command.`
  `checknative [-a|-h]  check native hadoop and compression libraries availability`
  `distcp <srcurl> <desturl> copy file or directories recursively`
  `archive -archiveName NAME -p <parent path> <src>* <dest> create a hadoop archive`
  `classpath            prints the class path needed to get the`
  `credential           interact with credential providers`
                       `Hadoop jar and the required libraries`
  `daemonlog            get/set the log level for each daemon`
  `trace                view and modify Hadoop tracing settings`

`Most commands print help when invoked w/o parameters.`


 ###bin
 This directory will contain all hadoop, yarn & mapred commands.

 ###sbin
 All startup images to start hdfs, yarn

 ###share
 This contain example mapreduce

#In etc/hadoop/hadoop-env.sh
export JAVA_HOME='/usr/lib/jvm/java-8-oracle'
export HADOOP_CONF_DIR='/home/vasanthi/Downloads/hadoop-2.7.3/etc/hadoop'


