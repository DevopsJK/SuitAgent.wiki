# Mysql插件说明

### 运行说明

需要配置[conf/authorization.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/authorization.properties)配置中的Mysql连接信息，然后会根据配置的连接信息，以及插件的启动类型，进行监控。

### 配置说明

该插件有两个关联的配置文件：

- [conf/plugin/mysqlPlugin.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/mysqlPlugin.properties)
  - step：采集周期，单位秒。【不支持动态配置生效】
  - pluginActivateType：插件的启动类型。有三个值可选：。【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。

- [conf/authorization.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/authorization.properties)
  - 连接mysql服务配置信息的配置文件。【支持动态配置生效，详情请见[SuitAgent 动态配置](https://github.com/DevopsJK/SuitAgent/wiki/dynamicConfig)】

    ```properties
    # Mysql 插件授权配置
    # 配置格式为:多个值用^隔开
    # url={url},user={user},pswd={pswd}^url={url},user={user},pswd={pswd}
    # 例如
    #
    # Mysql.jdbc.auth = url=jdbc:mysql://127.0.0.1:3306,user=xxx,pswd=xxx^url=jdbc:mysql://127.0.0.1:3306,user=xxx,pswd=xxx
    #
    ```


### 监控采集指标

- 执行SQL ： `SHOW /*!50001 GLOBAL */ STATUS` ，采集所有结果为数字的指标

- 执行SQL：`SHOW /*!50001 GLOBAL */ VARIABLES`，采集所有结果为数字的指标

- 相对指标（本次值-上次值）：

  - ```
    Slow_queries_Relative
    Com_delete_Relative
    Com_update_Relative
    Com_insert_Relative
    Com_commit_Relative
    Com_select_Relative
    Bytes_received_Relative
    Bytes_sent_Relative
    Com_rollback_Relative
    Threads_connected_Relative
    Created_tmp_tables_Relative
    Table_locks_waited_Relative
    Innodb_row_lock_waits_Relative
    ```

- 速率指标

  - ```
    Slow_queries_Counter
    Com_delete_Counter
    Com_update_Counter
    Com_insert_Counter
    Com_commit_Counter
    Com_select_Counter
    Bytes_received_Counter
    Bytes_sent_Counter
    Com_rollback_Counter
    Threads_connected_Counter
    Created_tmp_tables_Counter
    Table_locks_waited_Counter
    Innodb_row_lock_waits_Counter
    ```

- slave指标：

  - `Slave_IO_Running`：Connecting 或 No的状态上报0，否则上报1
  - `Slave_SQL_Running`：Yes的状态上报1，否则上报0
  - `Seconds_Behind_Master`：获取不到值就上报0，否则上报采集到的值
  - `Connect_Retry`：直接上报采集的值`

- 自定义的配指标：配置文件 [mysqlPluginMetricsConf.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/mysqlPluginMetricsConf.properties)中配置的监控SQL指标

