# Docker容器的方式运行SuitAgent

### 功能描述

SuitAgent支持以Docker Container的方式运行（version >= 16.6）。有如下特性：

- 能正常采集宿主机的一切硬件资源监控
- 所有Docker容器的资源指标监控（见[Docker插件](https://github.com/DevopsJK/SuitAgent/wiki/plugin_docker)）
- 自动探测发现和监控运行在其他容器内的应用指标（目前仅支持Java jmx应用）。



## 使用方法：

- 镜像构建以及运行直接[移步这里](https://github.com/DevopsJK/SuitAgent/tree/master/Docker)


## 相关功能参数设置

- 缓存有效时间设置：
	- 参数名称：DOCKET_CACHE_TIME
	- 设置方法：系统环境变量或系统运行参数，优先级：系统变量 > 系统环境变量
	- 默认值：360秒（6分钟）

## 注意事项：

对于容器内运行的Java应用，为能准确区分和上报应用的名称，所以对运行应用的容器（如业务Java应用）有要求，就是必须通过`docker run`命令的`-e`参数指定运行的应用名，例如 `docker run -e "appName=myApp"`。否则的话，SuitAgent是不会采集它的指标数据，因为无法确定和区分目标应用的应用名。