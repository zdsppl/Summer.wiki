
## 背景
X-Engine 引擎由于架构及实现的不同，其对内存和 CPU 的配置需求与 InnoDB 引擎是不兼容的。在部署时，需要根据线上实例规格，给出对应的 X-Engine 配置参数模板。
阿里云目前线上不同的 RDS 实例规格多达 168种（📎RDS_实例规格.xlsx）。其中CPU-内存-磁盘空间三个配置的相互关系如下图所示
![rds_cpu_memory_disk](./images/rds_cpu_memory_disk.png)
由于部分 RDS 实例的磁盘空间是弹性的，即没有初始购买空间限制。而最小规格的RDS实例磁盘空间从20GB起步，因此在现有规格 RDS 磁盘空间对 X-Engine 的运行稳定性没有限制。我们只考虑CPU和内存大小这两个规格参数，发现目前 RDS 实例，其内存配置和 CPU 配置有这样的三种关系
* （1）MemorySize (GB) = 2 * CPUCores
* （2）MemorySize = 4 * CPUCores
* （3）MemorySize = 8 * CPUCores
同系列实例中，越大的实例，单位 CPU 对应更大的内存空间。为了让用户能够从升级实例规格中感受到性能的提升，在 workload 不变，内存不变的情况下，应该减缓后台flush/compaction线程的增加速度，倾向于让更多的数据留在内存，减少 由 IO 操作增加造成的 CPU idle。更准确的调度，需要根据用户的实际 workload 来决定。
## 假想 workload
因为不清楚云上用户的具体 workload，以云客户在测试数据库时习惯使用的 sysbench 为假想 workload 进行设置。实际 workload 很有可能和如下的点读密集型 workload 是相似的。
* Workload 构成：sysbench 的读写混合分别有1份的delete_insert, distinct_ranges, index_updates, non_index_updates, order_ranges，和 10 份的 point_selects。点读占比在 95% 以上。
* 数据分布：sysbench 默认的 special 分布，定义了一些热点数据，反复访问，其他数据则较冷，属于一中试图模仿用户行为的分布。这种分布对 disk 压力较小，对内存大小比较敏感，属于有较强 skew 的分布，对 X-Engine 还是比较友好的。
* 局部性：每一条 sysbench statement 在生成时都会独立的获取一个随机数，所以实际上 statement 之间是没有时间局部性的，只有由 special 分布带来的空间局部性。也就是说读并不会更容易读到刚刚写入 memtable 的数据。
综上，默认配置可以考虑如下配置倾向：
memtable 稍微少一些，cache 大一些，更多 memory 给 cache。
row cache 稍微多一些，block cache 少一些，为点读服务。
线程数的配置按照集团现行习惯来。
因为读非常多，所以性能对flush/compaction是不敏感的。
## X-Engine内存及线程参数
### 入参变量定义：
* Q_MEM: 系统规格内存
* Q_CPU：系统规格CPU数
* A_MEM:  X-Engine 与 InnoDB 合计可以使用的内存量
* X_MEM: X-Engine引擎最大可用BP量
### 参数计算公式
注:内存计算单位均为MB
~
首先根据系统预留内存量以及InnoDB BP的配置参数计算出X-Engine可用的内存量X_MEM。之后再根据X_MEM计算各模块的参数。
* 物理机 或者 ECS_规格 >= 64GB  
A_MEM =Q_MEM
* 云盘 且内存规格<64G  
A_MEM = Q_MEM - min{Q_MEM* 0.65, ((Q_MEM/16384 + 1）* 2048}

有了可用内存A_MEM之后，MySQL进程最多可以使用全局内存的70%
X_MEM = A_MEM  * 0.7 

然后其他规格相关配置参数使用X_MEM和Q_CPU做入参进行计算：
![mysql_xengine_parameters](./images/rds_xengine_parameter.jpg)

## X-Engine所有参数的及介绍
#TODO
分组	配置参数	说明
### 性能
* xengine_arena_block_size	memtable向操作系统/jemalloc的外部内存管理系统申请新内存分配的单位
* xengine_batch_group_max_group_size	事务流水线线入队分组数
* xengine_batch_group_max_leader_wait_time_us	事务流水线最大等待时间
* xengine_batch_group_slot_array_size	事务流水线最大batch大小
### 内存	
* xengine_block_cache_size	读block缓存的大小
* xengine_row_cache_size	行缓存的大小
* xengine_write_buffer_size	单Memtable的最大大小
* xengine_block_size	磁盘上数据block大小
* xengine_db_write_buffer_size	所有subtable的Active Memtable的总计大小限制
* xengine_db_total_write_buffer_size	所有subtable的Active Memtable/Immutable memtable的总大小限制
* xengine_max_write_buffer_number	每个Subtable的能够保有的Memtable总数目
* xengine_max_write_buffer_number_to_maintain	在完成刷盘之后，每个SubTable能够保有的Immutable Metable数目
* xengine_scan_add_blocks_limit	每个请求在范围扫描时，可以加到BlockCache中的Block数目
* xengine_max_background_flushes	后台执行Memtable flush动作的线程数
### compaction	
* xengine_compact_cf	手动compaction
* xengine_compaction_delete_percent	extent中触发delete类型compaction的删除记录百分比
* xengine_flush_delete_percent	memtable中触发delete类型compaction的百分比阈值
* xengine_flush_delete_percent_trigger	？
* xengine_flush_delete_record_trigger	memtable中触发Delete类型compaction的delete记录条数阈值
* xengine_compaction_mode	compaction类型（minor/stream)
* xengine_compaction_type	minor compaciton类型 (0cpu,1fpga，2 check）
* xengine_base_background_compactions	默认后台compaction线程数，启动时默认启动此数目的compaction线程
* xengine_max_background_compactions	最大后台compaction线程数，在启动xengine_base_background_compactions个线程之后，依然有compaction任务堆积，则会最多启动xengine_max_background_compactions个线程。当compaction任务消解之后，线程数会降到xengine_base_background_compactions数目
* xengine_fpga_compaction_thread_num	fpga compaction发生时向FPGA设备投递任务的线程数

* xengine_disable_auto_compactions	关闭自动compaction
* xengine_level0_file_num_compaction_trigger	L0触发compaction的extent数目阈值
* xengine_level0_layer_num_compaction_trigger	L0触发compaction的层数阈值
* xengine_level1_extents_major_compaction_trigger	L1层触发Major compaction的extent数目阈值
* xengine_level2_usage_percent	L2层有效数据百分比，触发self major compaction的阈值
* xengine_level_compaction_dynamic_level_bytes	trigger未到达之前，按层size比例调度任务
* xengine_min_write_buffer_number_to_merge	将Immutable Memtable刷盘时，当Immutable memtable数目超过此限制时，即对多个Immutable Memtable执行归并排序之后，再一起刷盘

### 压缩	
* xengine_compression_options	压缩选项
* xengine_compression_per_level	X-Engine每个层级的compaction类型

### 管控操作（动态设置以触发后台操作）	
* xengine_force_flush_memtable_now	强制对所有的Active Memtable做一次Switch并刷盘
* xengine_pause_background_work	停止后台任务（flush/compaction/空间清理）
* xengine_shrink_n_extent_space	做空间回收时，一次清理
###配置目录	
* xengine_datadir	xengine数据目录位置
* xengine_wal_dir	xengine的redo日志目录位置

### 事务
* xengine_enable_2pc	是否在X-Engine引擎和MySQL Binlog之间执行两阶段提交
* xengine_unsafe_for_binlog	是否支持stmt/mixed格式binlog
* xengine_flush_log_at_trx_commit	事务提交前是否强制对Redo日志刷盘
* xengine_wal_recovery_mode	做Crash Recover时，对redo错误的处理模式
* xengine_max_total_wal_size	X-Engine最大容许的redo日志文件大小，当redo日志内容超过此限制时，则执行一次compact。此参数设置过大会导致启动恢复速度变慢，如果设置过小，则可能导致频繁的checkpoint，影响性能。
* xengine_dump_memtable_limit_size	为0时关闭增量checkpoint功能
* wal size满时，触发dump任务的memtable大小限制
* xengine_max_manifest_file_size	最大元信息redo日志文件的大小，当元信息日志内容超过此阈值时，则触发一次对元信息redo日志的compact和checkpoint，以保持元信息内容的恢复速度

### 锁	
* xengine_deadlock_detect	是否开启死锁检测
* xengine_lock_scanned_rows	是否对只读模式下扫描的行加锁
* xengine_max_row_locks	单SQL请求中，最大可以锁定的行数
* xengine_lock_wait_timeout	锁等待超时时间
* xengine_mutex_backtrace_threshold_ns	当一个线程持有mutex的时间超过此阈值时，则打印持有mutex的线程的堆栈
### 统计信息相关	
* xengine_dump_malloc_stats	是否打印内存分配信息
* xengine_stats_dump_period_sec	内部统计信息打印的时间周期
### 字符相关	
* xengine_strict_collation_check	是
* xengine_strict_collation_exceptions	


## 模板mysql配置文件

```
[mysqld_safe]

[client]
port                     = 8830
socket                   = /u01/beilou/local/8830/run/mysql.sock

[mysqld]
core-file

port                     = 8830
socket                   = /u01/beilou/local/8830/run/mysql.sock
pid-file                 = /u01/beilou/local/8830/run/mysqld.pid
basedir                  = /u01/beilou/local/8830/
datadir                  = /u01/beilou/local/8830/data

# tmp dir settings
tmpdir                   = /u01/beilou/local/8830/tmp/
slave-load-tmpdir        = /u01/beilou/local/8830/tmp/

# 
character-sets-dir       = /u01/beilou/local/8830/share/mysql/charsets/

default-storage-engine=xengine   
default-tmp-storage-engine=innodb

# skip options 
skip-name-resolve
skip-symbolic-links
skip-external-locking
skip-slave-start

# res settings
back_log                 = 1500
max_connections          = 8000
max_connect_errors       = 10000
connect-timeout          = 5
wait-timeout             = 28800
interactive-timeout      = 28800
slave-net-timeout        = 600
net_read_timeout         = 30
net_write_timeout        = 60
net_retry_count          = 10
net_buffer_length        = 16384
max_allowed_packet       = 64M

performance_schema       = ON
thread_stack             = 512K
thread_cache_size        = 256

# time zone
default-time-zone        = system
character-set-server     = utf8mb4

# tmp & heap 
tmp_table_size           = 512M
max_heap_table_size      = 512M

#skip-log-bin 
log_bin                  = binlog
sync_binlog              = 1000
binlog_order_commits     = 1
#replication
#relay-log               = relay-log
#relay_log_index         = relay-log.index
#relay-log-purge         = 1
#replicate-wild-ignore-table     = mysql.%
#replicate-wild-ignore-table     = test.%
#slave_skip_errors=all


# slow query log
long-query-time          = 1
# general query log
general_log              = OFF
general_log_file         = /u01/beilou/local/8830/log/mysql.log
log-error                = /u01/beilou/local/8830/log/mysql.err

################## X-Enginge config
#data  dir
xengine_datadir=/u01/beilou/local/8830/data/xengine/sst
xengine_wal_dir=/u01/beilou/local/8830/data/xengine/redo

#memory & cache
xengine_db_write_buffer_size=100G
xengine_db_total_write_buffer_size=100G
xengine_block_cache_size=100G
xengine_row_cache_size=10G
xengine_block_size=16384
xengine_max_total_wal_size=2G
xengine_dump_memtable_limit_size=67108864

#write buffer
xengine_write_buffer_size=256M
xengine_max_write_buffer_number=1000
xengine_max_write_buffer_number_to_maintain=1000


#data durability property
xengine_flush_log_at_trx_commit=1
xengine_enable_2pc=1

#transaction pipline performance
#default 8
xengine_batch_group_slot_array_size=5
#default 8
xengine_batch_group_max_group_size=15
#default 50
xengine_batch_group_max_leader_wait_time_us=50
  
#compaciton
xengine_min_write_buffer_number_to_merge=1
xengine_level0_file_num_compaction_trigger=64
xengine_level0_layer_num_compaction_trigger=8
xengine_level1_extents_major_compaction_trigger=1000
xengine_disable_auto_compactions=false
xengine_level2_usage_percent=70
xengine_flush_delete_percent=70
xengine_compaction_delete_percent=50
xengine_flush_delete_percent_trigger=700000
xengine_flush_delete_record_trigger=700000
xengine_scan_add_blocks_limit=100
xengine_compression_per_level=kNoCompression

# mysql:Notes, XEngine INFO
log_error_verbosity=3

##################  Innodb config
innodb_log_group_home_dir       = /u01/beilou/local/8830/data
innodb_data_home_dir            = /u01/beilou/local/8830/data

innodb_buffer_pool_size         = 32G
innodb_buffer_pool_instances    = 8
innodb_data_file_path           = ibdata:2G:autoextend
innodb_log_file_size            = 2G
innodb_log_files_in_group       = 2

transaction_isolation           = READ-COMMITTED 
innodb_file_per_table
innodb_open_files               = 4000
innodb_max_dirty_pages_pct      = 90
innodb_use_native_aio = 1
innodb_stats_persistent = 1
innodb_spin_wait_delay = 30
innodb_adaptive_hash_index = 0
innodb_flush_log_at_trx_commit  = 0
innodb_log_buffer_size          = 64M
innodb_lock_wait_timeout        = 50
innodb_doublewrite=0
innodb_thread_concurrency=0
innodb_adaptive_flushing = 1
innodb_flush_neighbors = 0
innodb_read_io_threads = 4
innodb_write_io_threads = 4
innodb_io_capacity = 4000
innodb_purge_threads = 1
innodb_adaptive_hash_index = 1
innodb_flush_method = O_DIRECT_NO_FSYNC
innodb_change_buffering = all
innodb_monitor_enable = '%'
##################### End of Innodb

[mysqldump]
quick
max_allowed_packet              = 64M

[mysql]
disable-auto-rehash
default-character-set           = utf8mb4
connect-timeout                 = 3


[mysqlhotcopy]
interactive-timeout
```