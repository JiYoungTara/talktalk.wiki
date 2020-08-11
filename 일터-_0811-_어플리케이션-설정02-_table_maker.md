1. $routeProvider.when('url', routeConfig.config('html', 'controller', {directives: [ __'directives/setting/table_maker'__ ,..], service:[ __'service/setting/application/application'__], filter:[]} ))     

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
3. applications_app.html  에서 __netstraw-table-maker t-data="appListTable__  이렇게 쓰임
```
<div class = bodyLeft">
	<div class="commonLayout listContainer" ng-style="{height: isMachineAdmin ? 'calc(100% - 100px)' : '100% - 40px'}">
		<netstraw-table-maker t-data="appListTable"></netstraw-table-maker>
	</div>
</div>
```

4. t-data = "appListTable"  이 부분은 controller에서 아래와 같이 처리되고 __clickAppListItem.bind(settingAppApplication)__  이 부분이 데이터를 처리 
```
$scope.appListTable = {
    listSetCount: 10000,
    style: {
        height: '100%',
        max_height: '100%',
        border: 'none',
        margin: '5px 0'
    },
    noDataString: '[[.table.no_data.application]]',
    key: ['color_base_id', 'color_base', 'aid', 'name', 'enabled', 'data'],
    head: [
        {label: '[[.table.label.id]]', key: 'color_base_id', sortable: true, colWidth: undefined, type: 'colored_circle'},
        {label: '[[.table.label.name]]', key: 'name', sortable: true, colWidth: undefined, type: 'string'},
        {label: '[[.table.label.enabled]]', key: 'enabled', sortable: false, colWidth: undefined, type: 'enabled', cellWidth: '60px'}
    ],
    identifier: ['aid'],
    selected: {},
    data: [],
    sortData: {
        name: '',
        order: false,
        icon: false
    },
    used: {
        color: true,
        checkbox: false,
        enabled: true
    },
    method: {
        clickRow: clickAppListItem.bind(settingAppApplication)
    }
};
```

5. settingAppApplication 은 1에서 service 로 받은 application.js  값을  function _controller(settingAppAppliction){} 파라메터로 받음 
```
return ['settingAppApplication', {
    provider: new NSDataProvider(),
    target: {},
    selected: {
        application: undefined,
        tier: undefined,
        node: undefined
    },
    getInfoData: function(type, callback) {
        if (!type) {
            return;
        }
        var providerData = getTargetObjForInfoData(this.target, type);
        var details = getDetailsForInfoData(type);
        this.provider.sendProtocol({
            category: 'admin',
            opcode: type,
            command: 'get',
            data: providerData,
            option: {
                details: details
            }
        }, {
            ret: {
                success: function(data) {
                    if (callback && typeof callback === 'function') {
                        callback(data);
                    }
                    data = null;
                },
                error: function(e) {
                    console.log(e);
                    e = null;
                }
            }
        }, 'POST');
    },
}]   
```


