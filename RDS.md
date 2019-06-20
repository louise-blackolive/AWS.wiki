# Aurora Global Database & Cross-Region Replica Benchmark Text

## Sysbench Install
### Sysbench Github
https://github.com/akopytov/sysbench#linux

## Prepare
[centos@ip-10-0-1-210 ~]$ sysbench oltp_read_write --table_size=50000000 --db-driver=mysql --mysql-db=benchmark --mysql-host=global-aurora-mysql56-instance-1.cwy629cxvxr9.ap-northeast-2.rds.amazonaws.com --mysql-user=sookim --mysql-password=zmffkdnemxla1! prepare

sysbench 1.0.17 (using bundled LuaJIT 2.1.0-beta2)

Creating table 'sbtest1'...
Inserting 50000000 records into 'sbtest1'
Creating a secondary index on 'sbtest1'...

## OLTP Run
[centos@ip-10-0-1-210 ~]$ sysbench oltp_read_write --threads=2 --events=50000 --max-time=300  --db-driver=mysql --mysql-host=global-aurora-mysql56-instance-1.cwy629cxvxr9.ap-northeast-2.rds.amazonaws.com --mysql-db=benchmark --mysql-user=sookim --mysql-password=zmffkdnemxla1! run

WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.17 (using bundled LuaJIT 2.1.0-beta2)

Running the test with following options:
Number of threads: 2
Initializing random number generator from current time


Initializing worker threads...

Threads started!

SQL statistics:
    queries performed:
        read:                            615496
        write:                           175845
        other:                           87923
        total:                           879264
    transactions:                        43959  (146.52 per sec.)
    queries:                             879264 (2930.77 per sec.)
    ignored errors:                      5      (0.02 per sec.)
    reconnects:                          0      (0.00 per sec.)

General statistics:
    total time:                          300.0096s
    total number of events:              43959

Latency (ms):
         min:                                   10.31
         avg:                                   13.65
         max:                                   50.37
         95th percentile:                       15.83
         sum:                               599862.28

Threads fairness:
    events (avg/stddev):           21979.5000/2.50
    execution time (avg/stddev):   299.9311/0.00