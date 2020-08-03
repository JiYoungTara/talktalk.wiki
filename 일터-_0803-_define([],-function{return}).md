## routes.js 의 $routeProvider.when()
- .when( 'url', 'html', 'controller', {directives :[] , services : [] , filters: []} ) 

```
$routeProvider.when('/home_ori', routeConfig.config('../partials/home_ori.html', 'controllers/home_ori',
		{
			directives: ['directives/netstraw_preference', 'directives/netstraw_onchartselect',
				'directives/netstraw_loading', 'directives/home_application_list_item', 'directives/alert_popup_view', 'directives/neteum_title_legend',
				'directives/alert_message_view'],
			services: ['services/provider', 'services/home_data', 'services/ns_line_chart',
				'services/ns_chart_data_provider'],
			filters: ['filters/to_trusted', 'filters/decodeURIComponent', 'filters/human_readable_number', 'filters/human_readable_unit']
		}
	));	
```


## Controller 일 때의 define
```
define( [ '먼저 로드되어야할 모듈들..'] ,  
        function('먼저로드된 모듈들을 파라메터로 받음'){
            ...            
            return _controller;
           }
)
```

##  Directives 일 때의 define
```
define([], function(){
   return ['homeApplicationListItem', 
        function(){
              return {
                    restrict : 'E'
                    replace : 'true'
                    templateUrl : 'partials/directives/home_application_list_item.html'
                    scope : { data : '=hData'} 
               }
          }
})
```

## Service 일 때의 define
```
define(['a2js', 'NSProxy'], 
       function(a2js, NSProxy){
             var DataProvider = function(args){
                   this.NSProxy = new NSProxy(args);
             }
             return DataProvider
       }
)
```

## modules 일 때 (ex: a2js.js 모듈일 때 )
```
var a2js = function(){ 
       return this;
}

a2js.prototype = {}
```