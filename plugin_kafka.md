# Kafka插件说明

### 运行说明

无需配置，可自动发现

### 配置说明

- conf/plugin/kafkaPlugin.propertiess
  - 支持JMX的自定义属性监控，该配置文件已内置了一些自定义的监控属性，若想添加或修改，可参考配置文件内的说明。
  - step：采集周期，单位秒。【不支持动态配置生效】
  - `basePropertiesKey`：自定义监控配置的扫描key前缀。【支持动态配置生效】
  - jmxServerName：监听的JMX服务名，不用修改，保持默认就好。
  - pluginActivateType：插件的启动类型。有三个值可选：【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。

### 监控采集说明

- （19.7版本以后）在应用指标上：

  - - 若应用有使用**kafka**，则会包括以下监控指标

      | 消费者                       | 说明                                     |
      | ---------------------------- | :--------------------------------------- |
      | `kafka-record-consumed-rate` | *每秒消费数率*                           |
      | `kafka-record-lag-max`       | *时间窗口中任何分区的记录数量的最大延迟* |
      |                              |                                          |
      | **生产者**                   | **说明**                                 |
      | `kafka-record-send-rate`     | *每秒发送速率*                           |
      | `kafka-record-size-max`      | *最大消息大小*                           |
      | ` kafka-requests-in-flight`  | *等待回复的请求数量*                     |

- 参见[JMX监控](https://github.com/DevopsJK/SuitAgent/wiki/jmx#jmx监控的属性由以下三部分组成)

- | 指标                                       | 含义                                       | 说明                                       |
  | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
  | BrokerState.Value                        | Broker数量                                 |                                          |
  | Message_Rate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 消息个数速率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}        |                                          |
  | Byte_In_Rate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 消息流入大小（字节）速率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}  |                                          |
  | Request_Rate_{Produce \|Consumer \| Follower} _ {FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 请求速率{Produce \|Consumer \| Follower} - {15分钟 \| 5分钟 \| 1分钟 \| 平均} |                                          |
  | Byte_Out_Rate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 消息流出大小（字节）速率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}  |                                          |
  | UnderReplicatedPartitions                | 正在做复制的partition的数量                       | 正常值为0                                    |
  | ActiveControllerCount                    | 当前的broker是否为controller                   | 集群中只有一个broker的这个值为1                      |
  | LeaderElectionRate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 选举Leader（Calls）速率-15分钟 \| 5分钟 \| 1分钟 \| 平均} | 如果有Broker挂了，此值非0                         |
  | LeaderElectionTime_Max                   | 选举Leader（Calls）延迟（毫秒）-最大值                | 如果有Broker挂了，此值非0                         |
  | LeaderElectionTime_Min                   | 选举Leader（Calls）延迟（毫秒）-最小值                | 如果有Broker挂了，此值非0                         |
  | LeaderElectionTime_Mean                  | 选举Leader（Calls）延迟（毫秒）-平均值                | 如果有Broker挂了，此值非0                         |
  | UncleanLeaderElectionRate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | unclean的Leader选举（elections）速率-{15分钟 \| 5分钟 \| 1分钟 \| 平均} | 正常值为0                                    |
  | LogFlushRate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | 日志刷新速率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}        | 如果有Broker挂了，此值非0                         |
  | LogFlushTime_Max                         | 日志刷新延迟（毫秒）-最大值                           | 如果有Broker挂了，此值非0                         |
  | LogFlushTime_Min                         | 日志刷新延迟（毫秒）-最小值                           | 如果有Broker挂了，此值非0                         |
  | LogFlushTime_Mean                        | 日志刷新延迟（毫秒）-平均值                           | 如果有Broker挂了，此值非0                         |
  | PartitionCount                           | 分区总数                                     |                                          |
  | LeaderCount                              | leader副本数                                |                                          |
  | IsrShrinks_Rate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | ISR收缩比率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}       | 如果一个broker挂掉了，一些partition的ISR会收缩。当那个broker重新起来时，一旦它的replica完全跟上，ISR会扩大(expand)。除此之外，正常情况下，此值和下面的扩大速率都是0 |
  | IsrExpands_Rate_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | ISR扩大比率-{15分钟 \| 5分钟 \| 1分钟 \| 平均}       | 参见ISR的收缩速率                               |
  | Max_Lag_Messages_Btw_Follower_And_Leader_Replicas | follower落后leader replica的最大的消息数量         |                                          |
  | Lag_Messages_Per_Follower_Replica        | 每个follower replica落后的消息速率                |                                          |
  | Requests_Waiting_In_The_Producer_Purgatory | 等待producer purgatory的请求数(如果ack=-1，应为非0值) |                                          |
  | Requests_Waiting_In_The_Fetch_Purgatory  | 等待fetch purgatory的请求数(依赖于consumer的fetch.wait.max.ms的设置) |                                          |
  | Request_ {Produce \|Consumer \| Follower} _ Total_Time_{Max \| Min \| Avg} | 一个请求-{Produce \|Consumer \| Follower}-耗费的所有时间的-{最大值 \| 最下值 \| 平均值} | 包括了queue, local, remote和response send time |
  | Request_ {Produce \|Consumer \| Follower} _ Waits_Time_In_RequestQueue_{Max \| Min \| Avg} | 请求-{Produce \|Consumer \| Follower}-在请求队列中的等待时间的-{最大值 \| 最下值 \| 平均值} |                                          |
  | Request_ {Produce \|Consumer \| Follower} _ Processed_At_Leader_{Max \| Min \| Avg} | 请求-{Produce \|Consumer \| Follower}-在leader处理请求花的时间的-{最大值 \| 最下值 \| 平均值} |                                          |
  | Time_ {Produce \|Consumer \| Follower} _ Waits_For_Follower_{Max \| Min \| Avg} | 请求-{Produce \|Consumer \| Follower}-等待follower花费的时间的-{最大值 \| 最下值 \| 平均值} | 如果ack=-1，应为非0值                           |
  | Time_ {Produce \|Consumer \| Follower} _ Waits_In_Response_Queue_{Max \| Min \| Avg} | 请求-{Produce \|Consumer \| Follower}-在响应队列中的等待时间的-{最大值 \| 最下值 \| 平均值} |                                          |
  | Time_ {Produce \|Consumer \| Follower} _ Send_Response_{Max \| Min \| Avg} | 发送-{Produce \|Consumer \| Follower}-响应花费的时间的-{最大值 \| 最下值 \| 平均值} |                                          |
  | Consumer_Lags_Behind_Producer            | consumer落后producer的消息数量                  | 若`JMX`中无`kafka.consumer`类型MBean，将采集不到此值  |
  | Network_Idle_Avg                         | 网络空闲的平均时间                                | 0到1之间数字表示，大于0.3最合适                       |
  | Network_Idle_Avg_{FifteenMinuteRate \| FiveMinuteRate \| OneMinuteRate \| AvgRate} | Request线程空闲的平均时间-{15分钟 \| 5分钟 \| 1分钟 \| 平均} | 0到1之间数字表示，大于0.3最合适                       |
  | Connection_Count                         | 当前活动的连接数                                 | 若`JMX`中无`kafka.consumer`类型MBean，将采集不到此值  |

  ​

