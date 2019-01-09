[rpc config](Config#rpc_config)，rpc相关功能配置


#rpc_config
 * rpc server(remote) config(通过 appUtil.js  loadDefaultComponents 查看加载的组件)
   * **bufferMsg**,是否开启rpc缓存（开启后会批量发送）
```javascript
 app.set('remoteConfig',
     {
         bufferMsg : false,
         interval: 30,
         rpcDebugLog:true
     });
```
 * rpc client(proxy) config
```javascript
 app.set('proxyConfig',  
     {
         bufferMsg : false,
         keepalive : 10000,   // ms
         interval: 50,
         timeout: 30000       // ms      
     });
```

