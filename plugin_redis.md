# Redis插件说明

### 运行说明

自动检测宿主机上的Redis服务，并自动监控。**若Redis配置有密码，请配置相关端口的配置文件信息：**

`conf/plugin/redisPlugin.properties`：

	```properties
	#【Redis配置了密码的必看，没配置密码的可忽略】PS：Redis默认情况下无密码配置，密码的配置参数为requirepass
	#
	# 若Redis启动时的配置文件有配置密码，请将有密码的配置文件的的信息配置在此，否则将会无法采集监控数据。
	#
	# 配置格式：
	#
	# redis.conf.{Port} = {FilePath}
	#
	# 如若6379端口的Redis启动时配置了密码，则写入如下的配置即可：
	#
	# redis.conf.6379 = /etc/redis/redis.conf
	#
	# 若有其他端口的，按照上述方法进行配置，更改端口号和配置文件路径即可
	#
	
	
	
	############################### 指定Redis客户端（redis-cli）位置 ###################################################
	# 若有需要（程序无法自动获取（系统PATH或本机已运行的redis实例中）客户端执行文件位置时），通过此配置指定Redis客户端执行文件的位置。
	# redis.cli.path = /bin/redis-cli
	
	
	
	############# 远程Redis探测监控,多个值用英文逗号分隔,[tags] 为可选配置，用于指定自定义的上报tag于监控的地址上 ###############
	# 格式：（suffix为可选后缀）
	# address<suffix> = ip:port[tags]
	#
	# 【行默认tag】：每一行的第一个地址的tag为该行的 【行默认tag】，若第一个地址没有自定义tag，则该行无【行默认tag】
	# 每一行的tag值规律：ip:port 形式的：将会打上【行默认tag】；ip:port[] 形式的，代表该IP无tag，ip:port[tag=tagValue] 形式的，代表该地址将使用定义的tag，不使用【行默认tag】
	#
	#
	# 例如(192.168.46.24 将不会打上自定义tag，192.168.46.25 将会打上【行默认tag】):
	
	# address = 192.168.46.22:6379[tag1=tag1Value;tag2=tag2Value],192.168.46.24:6379[],192.168.46.25:6379
	# address.1 = 192.168.46.27:6379[tag1=tag1Value;tag2=tag2Value]
	#
	
	```

若Redis没有配置密码，可不用配置。

### 配置说明

- 配置文件位置：[conf/plugin/redisPlugin.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/redisPlugin.properties)

- 配置项

  - step：采集周期，单位秒。【不支持动态配置生效】
  - redis.conf.{Port}：运行端口的配置文件


### 监控采集项说明

| 指标                                  | 指标说明                                     |
| :---------------------------------- | :--------------------------------------- |
| availability                        | redis服务器Ping操作可用性                        |
| uptime_in_days                      | 运行天数                                     |
| connected_clients                   | 已连接客户端的数量                                |
| connected_clients_relative          | 已连接客户端的数量相对值                             |
| client_longest_output_list          | 当前的客户端连接中，最长的输出列表                        |
| client_biggest_input_buf            | 当前连接的客户端中，最大的输入缓存                        |
| blocked_clients                     | 正在等待阻塞命令（BLOP、BRPOP、BRPOPLPUSH）的客户端的数量   |
| blocked_clients_relative            | 正在等待阻塞命令（BLOP、BRPOP、BRPOPLPUSH）的客户端的数量的相对值 |
| used_memory                         | Redis分配器分配给Redis的内存                      |
| used_memory_rss                     | 操作系统分配给Redis的内存。也就是Redis占用的内存大小          |
| used_memory_peak                    | Redis的内存消耗峰值                             |
| used_memory_lua                     | Lua引擎所使用的内存大小                            |
| mem_fragmentation_ratio             | `used_memory_rss`和`used_memory`之间的比率,内存碎片比率 |
| rdb_changes_since_last_save         | 距离最后一次成功创建持久化文件之后，改变了多少个键值               |
| rdb_last_bgsave_status              | 一个标志值，记录了最后一次创建RDB文件的结果是成功还是失败           |
| rdb_last_bgsave_time_sec            | 最后一次创建RDB文件耗费的秒数                         |
| aof_last_rewrite_time_sec           | 最后一次AOF重写操作的耗时                           |
| aof_last_bgrewrite_status           | 一个标志值，记录了最后一次重写AOF文件的结果是成功还是失败           |
| aof_current_size                    | AOF文件目前的大小(AOF持久化功能处于开启状态)               |
| aof_buffer_length                   | AOF缓冲区的大小(AOF持久化功能处于开启状态)                |
| aof_rewrite_buffer_length           | AOF重写缓冲区的大小(AOF持久化功能处于开启状态)              |
| aof_pending_bio_fsync               | 在后台I/0队列里面，等待执行的fsync数量(AOF持久化功能处于开启状态)  |
| aof_delayed_fsync                   | 被延迟执行的fsync数量(AOF持久化功能处于开启状态)            |
| total_connections_received          | 服务器已经接受的连接请求数量                           |
| total_connections_received_relative | 服务器已经接受的连接请求数量的相对值                       |
| total_commands_processed            | 服务器已经执行的命令数量                             |
| total_commands_processed_relative   | 服务器已经执行的命令数量的相对值                         |
| instantaneous_ops_per_sec           | 服务器每秒中执行的命令数量                            |
| rejected_connections                | 因为最大客户端数量限制而被拒绝的连接请求数量                   |
| rejected_connections_relative       | 因为最大客户端数量限制而被拒绝的连接请求数量的相对值               |
| expired_keys                        | 因为过期而被自动删除的数据库键数量                        |
| expired_keys_relative               | 因为过期而被自动删除的数据库键数量的相对量                    |
| evicted_keys                        | 因为最大内存容量限制而被驱逐（evict）的键数量                |
| evicted_keys_relative               | 因为最大内存容量限制而被驱逐（evict）的键数量的相对量            |
| keyspace_hits                       | 查找数据库键成功的次数                              |
| keyspace_hits_relative              | 查找数据库键成功的次数的相对量                          |
| keyspace_misses                     | 查找数据库键失败的次数                              |
| keyspace_misses_relative            | 查找数据库键失败的次数的相对量                          |
| keyspace_hit_ratio                  | 命中率百分比 hits / (hits + misses) * 100      |
| pubsub_channels                     | 目前被订阅的频道数量                               |
| pubsub_channels_relative            | 目前被订阅的频道数量的相对值                           |
| pubsub_patterns                     | 目前被订阅的模式数量                               |
| pubsub_patterns_relative            | 目前被订阅的模式数量的相对值                           |
| latest_fork_usec                    | 最近一次fork()操作耗费的时间(毫秒)                    |
| role                                | 在主从复制中，充当的角色。1:master                    |
| role_relative                       | 角色相对值，正常为0，非0代表有主从角色的转换                  |
| connected_slaves                    | 连接的从库数量                                  |
| master_link_status                  | 复制连接当前的状态 1:正常 0：断开(如果当前服务器是从服务器)        |
| master_last_io_seconds_ago          | 距离最近一次与主服务器进行通信已经过去了多少秒(如果当前服务器是从服务器)    |
| master_link_down_since_seconds      | 主从服务器连接断开了多少秒(如果主从服务器之间的连接处于断线状态)        |
| keyspace_keys                       | (数据库信息在tag中)该数据库一共有多少键值                  |
| keyspace_expires                    | (数据库信息在tag中)该数据库设置有生存时间的键个数              |
| keyspace_avg_ttl                    | (数据库信息在tag中)该数据库估算设置生存时间键的平均寿命           |


