1. $routeProvider.when('url', routeConfig.config('html', 'controller', {directives: [ __'directives/setting/table_maker'__ ,..], service:[], filter:[]} ))     

2. directives/setting/table_maker.js
```
define([ 'module'], function(){ 
   return [netstrawTableMaker', function($compile) {
        return {
           restrict : 'E' ,
           templateUrl : 'partials/directives/setting/table_maker.html' ,
           scope : { data : '=tData' },
           controller : ['$scope', '$element', '$attrs', function($scope, $element, $attrs){ }]
        }
   }]
})
```
3. applications_app.html  에서 __`<netstraw-table-maker t-data="appListTable"></netstraw-table-maker>`__  이렇게 쓰임
```
<div class = bodyLeft">
	<div class="commonLayout listContainer" ng-style="{height: isMachineAdmin ? 'calc(100% - 100px)' : '100% - 40px'}">
		<netstraw-table-maker t-data="appListTable"></netstraw-table-maker>
	</div>
</div>
```

4. t-data = "appListTable"




