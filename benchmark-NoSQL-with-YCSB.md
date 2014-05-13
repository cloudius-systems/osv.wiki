[YCSB](https://github.com/brianfrankcooper/YCSB/) is a popular benchmark tool for NoSQL.
It have ready adapters for different NoSQL DB like Cassandra, Mongo, Redis and others.
The following are instruction for using YCSB to test Cassandra on OSv.

## Prerequisite
You will need both cassandra-cli and YCSB installed to test Cassandra

### cassandra-cli
```sudo yum install cassandra12```

### YCSB
[install](https://github.com/brianfrankcooper/YCSB#getting-started)

## Test Bed
### Running Cassandra
running Cassandra on OSv
```capstan run cloudius/osv-cassandra -n bridge```

### Configure Cassandra
YCSB do not have a function to configure each NoSQL DB Prerequisites.
For Cassandra, the following need be executed:

```cassandra-cli -h 192.168.122.89```
(use proper ip of your Cassandra server, 192.168.122.89 is the default IP for KVM with network bridge)
```
create keyspace usertable;
use usertable;
create column family data;
exit;
```

## Benchmark
Each benchmark have two phases:

1. upload the test data to DB
2. execute transactions 

### Loading test data 
```
./bin/ycsb load cassandra-10 -p hosts="192.168.122.89" -P workloads/workloada > workloada_load_res.txt
```

### Running the benchmark
```
 ./bin/ycsb run cassandra-10 -threads 10 -p hosts="192.168.122.89" -P workloads/workloada > workloada_run_res.txt
```
The results will be available at *workloada_run_res.txt*:
```
$ head workloada_res.txtYCSB Client 0.1
Command line: -db com.yahoo.ycsb.db.CassandraClient10 -p hosts=192.168.122.89 -P workloads/workloadc -s -threads 10 -target 100 -t
[OVERALL], RunTime(ms), 10139.0
[OVERALL], Throughput(ops/sec), 98.62905611993293
[READ], Operations, 1000
[READ], AverageLatency(us), 1003.36
[READ], MinLatency(us), 412
[READ], MaxLatency(us), 25990
[READ], 95thPercentileLatency(ms), 1
[READ], 99thPercentileLatency(ms), 3
```

### More resources:
* Testing [Redis with YCSB](http://robertlehmann.de/img/redis.pdf)
* Using YCSB to [compare Cassandra, HBase and MongoDB](http://www.datastax.com/wp-content/uploads/2013/02/WP-Benchmarking-Top-NoSQL-Databases.pdf) 