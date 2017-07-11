# RabbitMQ监控插件说明

### 运行说明

> RabbitMQ 的监控需要启用 [Management Plugin](http://www.rabbitmq.com/management.html) `rabbitmq-plugins enable rabbitmq_management`

需要配置[conf/authorization.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/oraclePlugin.properties)配置中的`RabbitMQ HTTP API`连接信息，自动进行监控。

**注意：**若非本机连接采集，请注意账号的权限是否允许非本机访问

### 配置说明

该插件有二个关联的配置文件：

- `conf/plugin/rabbitMQPlugin.properties`
  - step：采集周期，单位秒。【不支持动态配置生效】


- `conf/authorization.properties`
  - 连接`RabbitMQ HTTP API`服务配置信息的配置文件【支持动态配置生效，详情请见[SuitAgent 动态配置](https://github.com/DevopsJK/SuitAgent/wiki/dynamicConfig)】

### 监控采集指标说明

- `availability` ：是否成功连接到RabbitMQ API 服务

- Overview：

  - `publish-count`
  - `publish-rate`

  - `confirm-count`

  - `confirm-rate`

  - `return-unroutable-count`

  - `return-unroutable-rate`

  - `disk_reads-count`

  - `disk_reads-rate`

  - `disk_writes-count`
  - `disk_writes-rate`
  - `get-count`
  - `get-rate`
  - `get_no_ack-count`
  - `get_no_ack-rate`
  - `deliver-count`
  - `deliver-rate`
  - `deliver_no_ack-count`
  - `deliver_no_ack-rate`
  - `redeliver-count`
  - `redeliver-rate`
  - `ack-count`
  - `ack-rate`
  - `deliver_get-count`
  - `deliver_get-rate`

- 向每个vHost发送测试的消息并消费，测试是否通过的情况（除了 / vHost）
  - `vhost-test`：通过返回`1`，不通过返回`0`

- 当前节点的节点健康状况检查
  - `node-healthcheck`：健康返回`1`，不健康返回`0`

- 当前节点的节点信息监控数据
  - `fd_total`：已使用的文件描述符（fd）数量
  - `mem_used`：内存使用节数
  - `sockets_used`：用于 socket 的文件描述符数量
  - `run_queue`：等待运行的 Erlang 进程平均数量
  - `partitions`：此节点可见的网络分区（Network Partion）数量

- 队列监控数据
  - queues_count：队列数量
  - queues_consumers_count-total：所有队列消费者总数量
  - queues_consumer_utilisation：某队列消费者接收新消息的时间的比例
  - queues_messages：队列中的消息总数
  - queues_messages_unacknowledged：发送给客户端单但至今还未被确认的消息数量
  - queues_messages_unacknowledged_rate：每秒发送给客户端但至今还未被确认的消息数量
  - queues_messages_ready：准备发送给客户端的数量
  - queues_messages_ready_rate：每秒准备发送给客户端的数量
  - queues_messages_publish_count：发布的消息数量
  - queues_messages_publish_count_rate：每秒发布的消息数量
  - queues_messages_ack_count：发送给客户端并确认的消息数量
  - queues_messages_ack_count_rate：每秒发送给客户端并确认的消息数量
  - queues_messages_deliver_count：消费者接收并响应的消息数量
  - queues_messages_deliver_count_rate：每秒消费者接收并响应的消息数量



