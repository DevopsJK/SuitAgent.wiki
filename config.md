# 配置说明

- FalconAgent配置文件(配置官方社区的FalconAgent)
  - {SuitAgentHome}/conf/falcon/agent.cfg.json
- SuitAgent配置文件
  - {SuitAgentHome}/conf/agent.properties
- 监控服务授权配置
  - {SuitAgentHome}/conf/authorization.properties
- 监控服务插件配置
  - {SuitAgentHome}/conf/plugin目录下




## 运行时指定参数

> `14.0版本`以后的版本支持的功能。

使用方法：

启动时，直接配置到`任一脚本命令`的后面，**该配置将覆盖配置文件中指定的配置**。如：

```shell
./bin/agent.sh start -Dagent.endpoint=xxx -Dyyy=yyy
```

目前支持的参数：

- `agent.endpoint` : 上报的`endpoint`
- `agent.thread.maxCount` : Agent最大的线程数 默认200
- `agent.port` ： agent的启动端口 默认4518
- `agent.flush.time` : agent自动发现服务的刷新周期,单位为秒。默认300秒。# 设置为0则代表不进行自动刷新
- `agent.mock.valid.time` : mock 的有效时间,默认10800秒
- `agent.web.enable` : 是否启动mock web服务。默认true
- `agent.web.port` ： mock web服务的http监听端口。默认4519
- `agent.jmx.localConnectSupport` ： JMX连接是否支持本地连接,默认不开启:false
- `agent.update.pack.url` : Agent升级包的指定下载url
- `CACHE_VALID_TIME` : 缓存有效时间，默认360，既6分钟

采集配置：采集时的运行时配置由各个插件提供，请移步各个插件的说明。