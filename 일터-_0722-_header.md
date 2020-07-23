### Header

header 부분은 app.js 의 _cotroller 부분에서 처리한다.

**1. route.js : 주소값을 받고 html과 controller 를 실행시킨다.**
```
$routeProvider.when('/home',     
   routeConfig.config('../partials/home.html', 'controller/home'){    
     directiveds: []    
     services : []    
     filters : []
  })
```
**2. 그런데 header 부분은 controller/home 부분의 영향보다는 index.html 에서 data-main ="js/main" 에서 define한 app.js 의 영향을 받는다.**

**3. app.js : define으로 header를 부르고 -> app.controller 안의 $scope.watch 가 header값을 보도록한다. -> $scope 해당값을 header.js의 값으로 넣는다.**
```
define( [ 'jquery', 'route_config', './js/service/app/header.js' ...] , function( ...) {
   var app = angualr.module('myApp', ['ngRoute','ngAnimate','gridster'])

   app.controller('CommonController', function($scope, $http, $location, $interval, header ....){
      $scope.watch( function(){return header}, function(headerData){
          $scope.menuClick = headerData.menuClick; 
      })
  })
 } ) 
```