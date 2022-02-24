# 3Vs of BigData
- Volume, Velocity, Variety, Veracity (truthfulness), Value (meaningful)
- Commodity h/w
- Distributed storage, Distributed processing
- process is moved to data rather than vice versa

# 5Ps of Data Science
- Purpose, People, Process, Platform, Programmability

# Data logging, monitoring
- minikube, K8s
- ELK, EFK
- Prometheus, AlertManager, Grafana
- Nagios
- Sqoop
- Flink
- NiFi
- Flume
- Kafka, Kafka streams

# Data ingestion, processing:
- HDFS
- Pig, Hive, Spark

# Data storage
- MySQL, HDFS, HBase, Cassandra, MongoDB, Impala
- ACID, CAP

# Security
- Kerberos - authentication protocols developed at MIT
- Knox (controls external access, its a http proxy gateway for hadoop services)
- Ranger (controls internal access of bigdata applications, its role and attribute based authorization)
- Sentry (new player, role base authentication and authorization)

# Bigdata Vendors
Opensource is free but Enterprises need bundled support. That's where vendors come in.
They basically provide the same opensource tech maybe enhanced and with tech support, warranty etc...
- Cloudera -  provides Cloudera Data Platform
- MapR - provides MapR Data Platform
- Hortonworks - 
- AWS, Google, Azure also obviously

# Batch data
- data comes in periodically (once a day or week)
- Eg. data from rdbms, archived files, clients sending periodically
- can be processed through a scheduler
- bulk loading to bigdata file system like HDFS, HBase, Cassandra etc..
- Tools: Sqoop, distcp

# Streaming data
- data comes in continuously
- Eg. from twitter, application log files, messaging system etc..
- need to be processed as soon as data comes
- fault tolerance and exactly once processing are important
- Tools: Flume, NiFi, Flink

- track realtime GPS data from vehicles - Storm
- analyze Sports data in realtime - Stream Sets

Activity: Solve these storage exercises
Storage Exercises

Example:
Archived Data	        10TB
Daily data Rate	        100GB
1 Year Data		36.5TB
With 20% growth		43.8TB
Total Data for the year	53.8TB
With Replication of 3	161.4TB
Machine capacity	8TB
Space available 	6TB (excluding os, mapreduce)
Total machines	Number	161.4 / 6 = 27 worker nodes + 2-3 name nodes = 30

Problems:
1.      ABC Corporation is starting on a CapEx project to set up a big data cluster to host their data warehouse. They have a current data warehouse of size 150 TB. The daily data rate is 200 GB and is supposed to increase by 10%  each year. They are currently using tape backup but want to eliminate that. Estimate the number of machines required for the cluster.

Hint: Update the numbers in the template to get the number of machines.

2.      XYZ Health Analytics is setting up a big data cluster to host their data analytics platform. They want to load 200 TB of archived data and also load daily data of 300 GB. The data is supposed to grow at 15% per year. They want to pack 10 machines into a rack. Estimate the number of machines and number of racks required.

3.      ABC Telecom is setting up a big data cluster to host their data analytics platform. They want to load 500 TB of archived data. They have 10 channel partners. They get 200 GB of data from each of their channel partners every month. They want to plan the cluster for 3 years with 20% growth per year. Estimate the number of machines required.

Hint: The cluster sizing template is for 1 year and uses 365 days. Modify it to use for 3 years with the 12 months in a year.

4.      An enterprise wants to take advantage of real-time big data technology for their data analytics. They have data centers in two cities and want to ensure data is replicated across these centers. They want to set up real time data processing using a No-SQL database. They have data coming in at 100 GB per day at each data center. Estimate the number of machines needed.

5.      A global financial enterprise has offices in three continents, North America, Europe and Asia. They want to set up real time data processing using a No-SQL database. They have 500 TB of data in North America, 200 TB in Europe and 100 TB in Asia. They want a proper fault-tolerant setup.  Suggest a proper big data setup with number of machines in each continent.

Hint: You may suggest replication of 3 within content and an extra copy outside the continent. Choose the continent for replication based on proximity.

 

 

Per machine storage: For the above activities, pick a per machine setup of 10 TB storage.

 

