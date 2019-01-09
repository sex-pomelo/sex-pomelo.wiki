 * [connector Config](Config#connectorConfig)，master相关功能配置
 * [rpc config](Config#rpc_config)，rpc相关功能配置
 * [master Config](Config#masterConfig)，master相关功能配置
 * [session Config](Config#sessionConfig)，session相关功能配置
 * [backend SessionConfig](Config#backendSessionConfig)，backendSession相关功能配置
 * [channel Config](Config#channelConfig)，channel相关功能配置
 * [server Config](Config#serverConfig)，server相关功能配置
 * [monitor Config](Config#monitorConfig)，monitor相关功能配置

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

