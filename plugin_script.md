# 自定义脚本插件说明

### 运行说明

只要配置了`scriptPlugin.properties`中的脚本地址配置，就会启动监控。

### 配置说明

- 配置文件位置：[conf/plugin/scriptPlugin.properties](https://github.com/DevopsJK/SuitAgent/blob/master/src/main/resources_ext/conf/plugin/scriptPlugin.properties)

- 配置项

  - step：插件最小采集周期，单位秒。【不支持动态配置生效】

    ```properties
    step = 30

    # 支持脚本类型：python、shell（Linux）
    # type：[必须] [python 或 shell] 执行脚本类型，python或shell
    # stepCycle：[可选] [默认1] 脚本执行周期，正整数。最后的执行周期为 step * stepCycle (秒)。
    # path：[必须] 执行脚本的绝对路径
    # metric：[必须] 该脚本执行后的结果采集后上报的指标名称
    # result：[必须] [number] 该脚本执行返回结果方式。number：输出一个数字
    # tags：[可选] 自定义上报的tag，多个tag用||分隔，格式为：key1->value1||key2->value2
    # counterType：[可选] [GAUGE 或 COUNTER] [默认GAUGE] 数据采集类型。GAUGE：上传什么样的值，就原封不动的存储 COUNTER：存储和展现的时候，会被计算为speed，即（当前值 - 上次值）/ 时间间隔

    # 例如：
    script.1 = type=shell,stepCycle=1,path=/root/test.sh,metric=Script_Test_1,result=number,tags=key1->value1
    script.2 = type=python,stepCycle=2,path=/root/test2.py,metric=Script_Test_2,result=number,tags=key2->value2

    # test1.sh脚本内容 ： echo 1
    # test2.py脚本内容 ： print(1)


    ```

    ​


### 监控采集说明

- `availability`：插件启动可用性，若为false，则表示某个脚本执行失败
- 其他监控值为脚本自定义的采集值。见上面的配置说明

