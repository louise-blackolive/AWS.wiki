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
[centos@ip-10-0-1-210 ~]$ sysbench oltp_read_write --table_size=50000000 --threads=2 --max-time=300  --db-driver=mysql --mysql-host=global-aurora-mysql56-instance-1.cwy629cxvxr9.ap-northeast-2.rds.amazonaws.com --mysql-db=benchmark --mysql-user=sookim --mysql-password=zmffkdnemxla1! run


WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.17 (using bundled LuaJIT 2.1.0-beta2)


Running the test with following options:
Number of threads: 2
Initializing random number generator from current time


Initializing worker threads...

Threads started!

SQL statistics:
    queries performed:
        read:                            497574
        write:                           142164
        other:                           71082
        total:                           710820
    transactions:                        35541  (118.47 per sec.)
    queries:                             710820 (2369.32 per sec.)
    ignored errors:                      0      (0.00 per sec.)
    reconnects:                          0      (0.00 per sec.)

General statistics:
    total time:                          300.0083s
    total number of events:              35541

Latency (ms):
         min:                                   10.53
         avg:                                   16.88
         max:                                  223.22
         95th percentile:                       22.28
         sum:                               599886.92

Threads fairness:
    events (avg/stddev):           17770.5000/96.50
    execution time (avg/stddev):   299.9435/0.00
