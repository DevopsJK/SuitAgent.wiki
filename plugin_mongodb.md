# mongoDB插件说明

### 运行说明

无需配置，只要服务器安装了`mongoDB`，插件就会自动启动。

### 配置说明

- 配置文件位置：[conf/plugin/mongoDBPlugin.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/mongoDBPlugin.properties)
- 配置项
  - step：采集周期，单位秒。【不支持动态配置生效】
  - 授权配置说明：
  ```properties
  ################################################################################################
  # 若mongoDB需要配置授权访问权限，必须在此配置授权用户的用户名和密码信息
  
  # 注：配置的用户必须有 admin 数据库的 root 权限，不然无法执行db.serverStatus()进行指标采集，如：
  # db.createUser({user:"mon",pwd:"mon123456",roles:[{"role":"root","db":"admin"}]})
  
  # 授权配置说明：
  
  # 若所有的mongodb实例的授权用户都是一样的，则可以这样配置（配置后，没有指定端口号的实例，均自动使用以下授权配置）：
  # mongodb.auth.user = mon
  # mongodb.auth.pwd = mon123456
  
  # 若有不同端口的授权用户不一样，则可以这样配置（多个端口号直接配置多个，指定不同端口号即可）：
  # mongodb.auth.28017.user = mon1
  # mongodb.auth.28017.pwd = mon1Pwd
  
  # 注：以上两种授权配置可同时存在
  ################################################################################################
	```

### 监控采集说明

- `availability`：可用性
- 上报`db.serverStatus()`结果中，一切为数值的状态。（近400项监控指标）


