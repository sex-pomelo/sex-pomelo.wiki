- [How to use](#how-to-use)
  * [Implement You App class from BaseApp.](#implement-you-app-class-from-baseapp)
    + [call flow](#call-flow)
- [config.js](#configjs)
  * [App Set](#app-set)
    + [name](#name)
    + [connectorConfig](#connectorconfig)
  * [plugins](#plugins)
  * [configs](#configs)
  * [components](#components)
  * [filters](#filters)
- [Route](#route)
  * [config.route](#configroute)
  * [Route config](#route-config)

App helper class, through config.js control load `plugin`,`configs`,`components`,`filters`,`route`.
 * Configuration control load `plugin`,`configs`,`components`,`filters`,`route`.
 * Reduce unnecessary JS requires.
 * More developer-friendly.
 * Routing dynamic loading, [ **only load new serverType and route function** ].

# How to use
 Simply extents you app class from BaseApp.

## Implement You App class from BaseApp.
``` js
// app.js

const pomelo = require('@sex-pomelo/sex-pomelo');
const BaseApp = require('@sex-pomelo/sex-pomelo/base').BaseApp;

class MyApp extends BaseApp{
  constructor(){
    super( pomelo );
  }

  /** Hook,call before config.js load
  */
  preLoadCfg(){
  }
  
  /** Hook, call before app.start, You can write other init code here 
  */
  preStart(){
    const { app } = this;
    // app configure
    app.configure('production|development', function() {
      app.enable('systemMonitor');
    });
  }
  
  /** Hook, call after app.start
  */
  postStart() {

  }
};

new MyApp();
```
### call flow
 1. BaseApp create App, `pomelo.createApp`;
 1. BaseApp call `MyApp::preLoadCfg()`;
 1. BaseApp load config.js;
    * BaseApp set App config;
    * BaseApp setup `plugin` by config.plugins
    * BaseApp setup `config` by config.configs
    * BaseApp setup `filters` by config.filters
    * BaseApp setup `Component` by config.components
    * BaseApp setup `Route` by config.route
 1. BaseApp call `MyApp::preStart()`
 1. BaseApp start pomelo app `app.start()`
 1. BaseApp call `MyApp::postStart()`

# config.js
 This file configure `plugin`,`configs`,`components`,`filters`,`route`.
 * serverType, Filter the type of service to configure the application.
   - "connector", used only for `connector` server.
   - "connector|chat", used for `connector` and `chat` server. 
   - "!master", used for all server, except `master`.
   - "!master|connector", used for all server, except (`master` and `connector`). 

``` js
// config.js
module.exports = appInfo => {
  const config ={
    name: 'chatofpomelo-websocket',
    connectorConfig:{
      connectors: 'hybridconnector',
       transports:{
         "close timeout" :30,
         "heartbeat interval" : 10,
         "heartbeat timeout" : 30
       },
      heartbeat : 30,
      timeout   : 60,
      useDict: false,
      disconnectOnTimeout: true
    },
    plugins: [
     {
       package: '@sex-pomelo/pomelo-i18n',
       name: 'i18n',
       serverType: '!master',
       cfg: {
         i18n:{
           path: 'app/locale',
           locale: ['en-US','zh-CN'],
           default: 'en-US'
         }
       }
     }
    ],
    configs: [
       {name: 'mssqlcfg', cfg:'mssql.json', serverType: '!master'},
       {name: 'rediscfg', cfg:'redis.json', serverType: '!master'},
    ],
    components: [
    ],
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

  return { ... config};
};

```
## App Set
### name
 The App name.

### connectorConfig
 The network connector Config.

``` js
connectorConfig:{
      connectors: 'hybridconnector',
      transports:{
         "close timeout" :30,
         "heartbeat interval" : 10,
         "heartbeat timeout" : 30
       },
      heartbeat : 30,
      timeout   : 60,
      useDict: false,
      disconnectOnTimeout: true
    }
```

## plugins
 Array for used [pomelo plugin](https://github.com/sex-pomelo/sex-pomelo/wiki/plugin).
``` js
plugins: [
      {
        package: '@sex-pomelo/pomelo-i18n',   // plugin package
        name: 'i18n',                         // plugin name, **Optinal**
        serverType: '!master',                // used for serverType
        cfg: {                                // plugin's config
          i18n:{
            path: 'app/locale',
            locale: ['en-US','zh-CN'],
            default: 'en-US'
          }
        }
      }
    ],
```
## configs
Array for used Config. Use `pomelo.app.loadConfig( <name>, <cfg>) `.
``` js
configs: [
      {
       name: 'mssqlcfg',     // config name
       cfg:'mssql.json',     // config filename
       serverType: '!master' // config use for server
      }
    ]
```

## components
Array for used [pomelo component](https://github.com/sex-pomelo/sex-pomelo/wiki/Adding-a-component).
``` js
components: [
      {
        name: 'agentProxy',        // component name, load from app/compments/<name>
        serverType: gameSerGroup,
        serverIdNick: 'serId',  // component need serverId parame, as serId name pass to component 
        cfg: { serType: 2 }
      }
]
```
 * name, component name, load from `app/compments/<name>`
 * serverType, User for server
 * cfg, component config
 * serverIdNick, {string}, serverId parame nick. If compment need serverId param, set this as serverId name
 * serverTypeNick,{string}, serverType parame nick. If compment need serverType param, set this as serverType name

 example, compment `comp1( { serId:serverId })`, need serverId param but config name is serID, can set `serverIdNick: 'serId'` .


## filters
Array for used [pomelo filter](https://github.com/sex-pomelo/sex-pomelo/wiki/Adding-a-Filter).
``` js
filters:[
      {
        package: 'app/servers/chat/filter/abuseFilter',  // filter path
        serverType: 'chat',                              // used for server
        argv: ['ssss']                                   // filter param
      },
      {
        package: 'timeout',                              // pomelo built-in filter name
        serverType: '!master',                                
        argv: [3000,500]
      }
    ]
```
 * package, support custom filter or pomelo built-in filter

# Route
 Configure the route. 
 * config.route,  configure the route use for server.
 * route.json, configure the routing dynamic loading.

## config.route
``` js
route:{
      cfg: 'route.json',                // Route config json
      serverType: 'connector',          // routing dynamic loading server type
      checkInterval: 10000,             // check route json change timer( ms)
      routeFunc: {                      // route function 
        nor: 'app/util/routeUtil'       // nor route function
      }
    }
```

## Route config
``` json
{
  "route":{
    "nor": ["chat"]
  },
  "ignoreSer":"!chat"
}

* route, the route function cover server type;
* ignoreSer, the ignore server type;

```

