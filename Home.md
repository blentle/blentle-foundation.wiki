### 1. 一次内存泄漏的排查

> * 项目结构：后端：duubo做业务划分及高可用的服务框架部署，Mybatis做sql mapping，前端SpringMVC控制参数转发。
> * 场景：beta环境19个dubbo服务，每个服务4个实例分别部署在8台4核32G的DELL机上，前一天压测对于GoodsService，get商品快照操作，Jmeter模拟50个并发，一次1000个请求，正常返回，不涉及到数据库，快照存储到Hbase里，所以相应平均30ms. 问题出现了，第二天测试组3个测试同事，同时做相同的动作，请求数量6000W次后GoodService所在的4台服务器同时抛出Java heap space.
前端GoodsController rpc的时候直接返回timeout .重启这四个goodsService, 两个同事用jprofiler连上其中一台goodsService,查看JVM内存回收情况,通过一段时间的监视后,发现了老年代的内存回收是有点儿问题。

