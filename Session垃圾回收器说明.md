Session垃圾回收器在`security.properties`中有三个可配置项：

* **session.gc.open** 是否启用Session垃圾回收器
* **session.gc.script** Session垃圾回收器Lua脚本
* **session.gc.gcDelaySecond** Session垃圾回收器执行时间间隔

> 为什么需要垃圾回收？

因为本框架对Session存储进行了分区优化，没有直接利用Redis Key Expire机制，因此需要手动维护过期数据，避免内存泄露。

> 什么情况下需要关闭垃圾回收器？

理想情况下，在分布式集群中，只需要有一个服务开启垃圾回收器即可，并不需要每一个服务都开启，那样会影响性能。

具体哪个服务开启垃圾回收器，需要使用者根据具体部署方案，自行规划。

> 我需要关注垃圾回收器Lua脚本吗？

默认的Lua脚本，配合默认的`PrincipalFactory`实现类，会根据用户唯一id的首个字符进行分区，因此具体的分区个数，取决于用户唯一id的生成规则，假如用户唯一id首个字符包含0-9、a-z、A-Z，那么默认就是62个分区。

如果您需要对分区规则进行调整，或用户唯一id包含0-9、a-z、A-Z之外的字符，那么必须重写Lua脚本以及`PrincipalFactory`的`getPartition`方法。