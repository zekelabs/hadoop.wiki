Apache PIG can be run in two modes 

##Local Mode
* All the files are installed & run on the local system
* There is no Hadoop & HDFS
* For learning & testing purpose

##MapReduce Mode
* We process & load data in HDFS
* In this mode, whenever you run PIG commands, mapreduce code is executed

Note: PIG commands are known as PIG latin statements

##Execution Mechanisms
* Interactive Mode - You execute PIG latin commands in pig shell
* Batch Mode - Here, you run pig scripts .i.e files with .pig extension
* Embedded Mode

###
--Loading textfile into PIG
A = load '/home/zekelabs/pigfile' using PigStorage(':');
-- Loop through all the elements & create B
B = foreach A generate $0 as id;
-- To print all the contents into console
dump B
