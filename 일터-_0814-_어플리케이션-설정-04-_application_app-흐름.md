1. viewPage(PAGE_BLANK, PAGE_APP_SELECTED, PAGE_BLANK);  : 이 함수실행
2. $scope.$on('includeContentLoaded', function(){})   : 을 실행
```
$scope.$on('includeContentLoaded', function(ev, url){
     settingAppApplictaino.getListData ('applictaion', function(data){
            var idx = 0;
            var dataArr = [];
            for (var i = 0; i < data.application.length; i++){
                  dataArr.push ({ aid : data.applicationp[i].aid , name : data.application[i].name, data : data.application[i] });
                  if( sessionStorageApplicationID ==== data.application[i].aid) { idx = i; }
            }
            if(dataArr.length){ $scope.appListTable.clickRow (dataArr[idx]) }
            $scope.$apply();
     })
})
```

3. settingAppApplictaino.getListData ('applictaion', function(data){})  :  서비스의  application.js > getListData  호출
```
return ['settingAppApplication', {
    provider: new NSDataProvider(),
    target: {},
    selected: { application: undefined, tier: undefined, node: undefined },
    getNFData : function(callback){}
    getListData : function (type, callback){  this.provider.sendProtocol ({protocol}, {ret}, 'POST') }
}]
```

4. this.provider.sendProtocol  :  NSproxy.sendProtocol 과 같음 (this.provider = NSProxy)

```
sendProtocol : function (protocol, args, requestMethod, flag){
     var param = this.makeJSON(protocol)
     if(requestMethod === 'POST'){
          return a2js.prototype.getAjax(
                   nfl, 
                   { success: function (data, code, date){},  error:function(data){} } , 
                   undefined, 
                   undefined, 
                   undefined, 
                   'POST', 
                   String(param) 
           )
     }
}

```

5. a2js.prototype.getAjax   : 
- 함수를 호출했던 콜백함수에 데이터를 전달함.
```
getAjax : function (url, ret, headers, withCredentials, autoLogin, type, postData){
     return $.ajax(url , {
                   type : (type? type :'GET'),
                   data : (type === 'POST' ? postData : ''),
                   success : function (data, status, jqXHR){ 
                          var _data = null ;  
                          _data = data; 
                          ret.success(_data.data, _data.code, jqXHR.getResponseHeader('date')) 
                   }
     })
            
}
```

6. 다시 ns_proxy.js 의  sendProtocol  로 가서    
- if(requestMethod === "POST") { return a2js.protoytype.getAjax(nfl , { success : function (){} } } 이곳 success일 때의 callback함수를 실행시켜줌.     
- 함수를 호출했던 콜백함수에 데이터를 전달함. callback 함수로 data를 실어보냄 
```
if(requestMethod ==='POST'){
     return a2js.prototype.getAjax( nfl, {
                success : function (data, code, date){
                     if(args){ if(args.ret.success) { args.ret.success(data, code, serverCurrentTime) } }   
                 }
     }

}

```

7. 서비스에 있는 getListdata  로 가서 success 일 때 위의 데이터 값을 받음. 그리고 다시 callback에 데이터를 실어보냄
```
getListData: function(type, callback) {
    var providerData = getTargetObjForListData(this.target, type);
    var details = getDetailsForListData(type);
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
```
8. $scope.$on('$includeContentLoaded', function (ev, url){
       settingAppApplication.getListData('application', function(data){
             console.log(data )   // 여기서 드디어 a2js 에서까지 호출하고 a2js 의 ajax를 통해서 데이터를 받은 부분이됨. 
       })
}

         
         
       

***

** 참고로,, 나는 target이 궁금햇는데.. 왜 이것까지 한거지?... 뭔가 망삘.. 
