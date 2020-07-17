### 주소창에 eum.netfunnel.co.kr 로 들어오면 index.html 으로 이동
 1. index.html : `<script data-main"js/main" src="lib/requiresjs/require.js">`을 불러들임   
 1-1. require.js를 통해서 data-main 의 main.js를 불러들인다. 

### main.js
 2. requirejs.config({ baseUrl : "js" , path : { jquery : ../lib/jquery , angualr : ../lib/angular  .....} }) 통해서 baseUrl | path를 지정.   
 2-1.  requirejs ([ 'juery', 'angular', ***'app',*** ***'routes'***] , function (text, $, angualr){ $(document).ready(function(){ angualr.bootstrap(document, ['myApp']); };} ]  
 2-2. requirejs 의 배열들의 모듈을 로드하고 콜백함수를 실행시킨다.  

### app.js   
 3.  define([ 불러올 모듈들] , function(){ var app = angular.module('myApp', []); app.controller('CommonController', function(){});  return app; } )   
 3-1. define 함수로 배열의 모듈들을 불러오고 내장함수를 실행시켜서 app = angular.modue('myApp') 이것과 app.controller를 지정함   
 3-2. define 내장함수의 리턴값으로 app 을 보냄.

### route.js
 4. define() 함수로 배열의 모듈들을 불러오고, 내장함수의 리턴값으로 app.config 함수를 사용해서 $routeProvider.when('address','.html','controller') 함수로 ng-view  값에 해당값을 넣음   
 4-1. 모듈을 불러올 때 app.js에서 리턴값으로 보낸 app 값을 내장함수의 파라미터로 전달.   
 4-2. app.config (function($httpProvider){ $httpProvider.defualts.headers.get = {}; } ) 를 이용해서 routProvider.when 값들을 사용해서 ng-view 에 넣음
```
define(['app','route_config'] ,    
    function(app, routeConfig){     
        return app.config(function($routeProvider){     
            $routeProvider.when('/login', routeConfig.config(
                 '../partial/login.html', 'controllers/login',    
                 { directives : ['directives/language_select', 'directives/slide_alert'],    
                   service : [],    
                   filter : [] 
                  } );   //routeConfig.config()  
            } //    
     } // function(app, routeConfig)
  ) //define()


## 질문사항 
- route가 뭔지 모르겠다..;; 
