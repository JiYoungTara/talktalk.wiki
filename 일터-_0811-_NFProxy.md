1. app.js
```
define( [
    'jquery',
    'angular',
    'route_config',
    'NSDataProvider'
   ], 
   function(){ 
      var app = angular.module('myApp', [], function (){}).service('header',['$locaton', '$timeout'])
      return app;
   } 
)
```

2. NSDataProvider 
```
define ([
    'a2js',
    'NSProxy',
    'NFProxy'    // 이 부분이 추가됨
    ], 
    function(){ 
        var nfServerInfo = { server:'eum.netfunnel.co.kr', protocol : 'http' , port: '10003'}
        window.NFCache = new NFProxy(nfserverInfo);
        return DataProvider 
    }
)