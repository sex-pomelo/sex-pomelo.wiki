**_适用于版本 > 2.3.0_**  

原有缺省Master当 MASTER进程异常后，会导致整个服务器群中断，从 2.3.x 开始使用 redis 来实现 master的功能，如果你要进行高可用配置，只需要配置 使用 redis 的 哨兵机制即可（利用redis的哨兵机制实现master的高可用）。
 * 优点
   * Master的高可用（通过redis的哨兵机制实现）；
   * Master的逻辑，结构更加简单，独立；
 * 缺点：
   * 需要熟悉一下子 redis
   * 在通过 pomelo-cli 执行相关命令时，时间会慢一些（ 因为各个服务进程通过定时从redis里获取要执行的命令的，发送命令后可能要等几秒钟，相应的服务器在定时间隔到了后才从redis里读取是否有新的命令）；

## 变化
 * 增加monitorConfig.json配置文件，对redis连接相关参数进行配置（原有的 ~~master.json~~ 废除）
### monitorConfig.json
 * **monitor**, 使用的监视器类型（目前只能是redismonitor）；
 * **redisNodes**, redis 节点配置;
   * **nodes** 节点数组，当数组长度为1时，redis使用普通模式；否则使用哨兵模式
   * **name** 哨兵模式时必须设置，
 * **period** 获取更新的服务器列表的周期，ms，缺省 5000 ms
 * **expire** 服务器存活判断时间,ms，缺省 15000 ms
 * **updateInfoPeriod**, 服务器信息更新时间，ms，缺省 60000 ms,
 * **updateInfoExpire**, 服务器信息超期时间，ms，缺省 180000 ms,
 * **maxServerInfoBatch** 每次最多获取服务器数量
 * **keyPre** redis键前缀
 * **memInfo** 是否在服务器信息里加入内存信息
 * **password** redis密码

#### 普通模式
``` javascript
{
  "development":{
   "monitor":"redismonitor",
   "redisNodes":{
     "nodes":[{"host": "127.0.0.1","port": 6479}],
   },
   "period":5000,
   "expire":20000,
   "updateInfoPeriod":60000,
   "updateInfoExpire":180000,
   "maxServerInfoBatch": 1000,
   "keyPre":"sexp",
   "memInfo":true
 },
 "production":{
 }
}
```
#### 高可用模式
``` javascript
{
 "development":{
   "monitor" : "redismonitor",
   "redisNodes":{
     "nodes":[{"host": "192.168.2.163","port": 26379},{"host": "192.168.2.163","port": 26380},{"host": "192.168.2.163","port": 26381}]
     "name":"mymaster",
   },
   "period": 5000,
   "expire": 20000,
   "updateInfoPeriod":60000,
   "updateInfoExpire":180000,
   "maxServerInfoBatch": 1000,
   "keyPre":"sexp",
   "memInfo":false
  },
 "production":{
 }
}
```
