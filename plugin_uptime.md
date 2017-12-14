# Uptime插件说明

> 可设置SuitAgent为开机启动，然后监控配置此插件指标，可进行机器重启的监控告警。

### 运行说明

无需配置，只要服务器有`/proc/uptime`文件，插件就会自动启动。

### 配置说明

- 配置文件位置：[conf/plugin/uptimePlugin.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/uptimePlugin.properties)
- 配置项
  - step：采集周期，单位秒。【不支持动态配置生效】

### 监控采集说明

- `availability`：可用性
- `uptime`：系统启动时间，单位为秒


