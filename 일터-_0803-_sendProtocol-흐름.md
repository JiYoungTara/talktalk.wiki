### 1. home.js에서 var sendItemDataAndChartData = function(){} 이 함수 내에서  
```  
nsChartDataProvider.sendProtocol('admin', 'application', 'get_tree', {detail: 'aid,tid,nid,name..'), null, null, function(treeDatas){
     nsChartDataProvider.sendProtocol('statistics', 'application', 'get_app', {detail: 'request_count,as_count ..'), homeData.data.apmRange, {aid:'*'}, function(apmDatas){
           makeApplicationList(apmDatas, treeDatas);
     })
})
```

### 2. nsChartDataProvider 는 home.js 의 controller에서 파라미터로 받는 값.
```
function _controller($rootScope, $scope, $filter, $location, $timeout, homeData, provider, nsLineChart, nsChartDataProvider, commonVariable){}
```

### 3. route.js에서 $routeProvider.when()으로 directives, services, filter 를 정의함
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
### 4. ns_chart_data_provider 는 