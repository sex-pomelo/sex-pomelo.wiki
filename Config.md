 * [connector Config](Config#connectorConfig)，master相关功能配置
 * [rpc config](Config#rpc_config)，rpc相关功能配置
 * [master Config](Config#masterConfig)，master相关功能配置
 * [session Config](Config#sessionConfig)，session相关功能配置
 * [backend SessionConfig](Config#backendSessionConfig)，backendSession相关功能配置
 * [channel Config](Config#channelConfig)，channel相关功能配置
 * [server Config](Config#serverConfig)，server相关功能配置
 * [monitor Config](Config#monitorConfig)，monitor相关功能配置
 * [App Config](Config#config.js)，App helper class config
 * [Route Config](Config#route.json)，App route config

# connectorConfig
 * **connector**, 使用那种传输协议
 * **transports**, 传输协议配置
 * **disconnectOnTimeout**, 超时是否断掉

```javascript
app.set('connectorConfig',
    {
        connector : pomelo.connectors.hybridconnector,   
        transports: {
            "close timeout" :30,
            "heartbeat interval" : 10,
            "heartbeat timeout" : 30
        },
        disconnectOnTimeout:true,
        heartbeat : 30,
        timeout   : 30
    });
```

# rpc_config
## rpc server(remote) config(通过 appUtil.js  loadDefaultComponents 查看加载的组件)
   * **bufferMsg**,是否开启rpc缓存（开启后会批量发送）
   * **rpcDebugLog**,是否开启rpcDebug Log
```javascript
 app.set('remoteConfig',
     {
         bufferMsg : false,
         interval: 30,
         rpcDebugLog:true
     });
```
## rpc client(proxy) config
```javascript
 app.set('proxyConfig',  
     {
         bufferMsg : false,
         keepalive : 10000,   // ms
         interval: 50,
         timeout: 30000       // ms      
     });
```

# channelConfig
```javascript
{
  prefix:"",
  store:null
  broadcastFilter:null
}

```
# config.js
 * add from 2.2.26

  The app helper config file. If you use App helper as app entry point, you can through this file, load `plugin`,`configs`,`components`,`filters`,`route`.  [[Detail...|App helper class config]]

``` config.js
module.exports = appInfo => {
  const config ={
    name: 'chatofpomelo-websocket',
    connectorConfig:{
      connectors: 'hybridconnector',
      // transports:{
      //   "close timeout" :30,
      //   "heartbeat interval" : 10,
      //   "heartbeat timeout" : 30
      // },
      //heartbeat : 30,
      //timeout   : 60,
      //useDict: false,
      disconnectOnTimeout: true
    },
    // plugins: [
    //   {
    //     package: '@sex-pomelo/pomelo-i18n',
    //     name: 'i18n',
    //     serverType: '!master',
    //     cfg: {
    //       i18n:{
    //         path: 'app/locale',
    //         locale: ['en-US','zh-CN'],
    //         default: 'en-US'
    //       }
    //     }
    //   }
    // ],
    // configs: [
    //   {name: 'mssqlcfg', cfg:'mssql.json', serverType: '!master'},
    //   {name: 'rediscfg', cfg:'redis.json', serverType: '!master'},
    // ],
    // components: [
    // ],
    filters:[
      {
        package: 'app/servers/chat/filter/abuseFilter',
        serverType: 'chat',
        argv: ['ssss']
      },
      {
        package: 'timeout',
        serverType: '!master',
        argv: [3000,500]
      }
    ],
    route:{
      cfg: 'route.json',
      serverType: 'connector',
      checkInterval: 10000,
      routeFunc: {
        nor: 'app/util/routeUtil'
      }
    }
  };
  return { 
    ... config
  };
};
```
# route.json
 * add from 2.2.26

`route.json`
``` js
{
  "route":{
    "nor": ["chat"]
  },
  "ignoreSer":"!chat"
}
```



