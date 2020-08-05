#### 1. server/conf/vi netfunnel_ts.properties 에서 보면 admin.http.port = 10003으로 지정이 되어있고      
 -> admin.http.rootdocument = htdocs/admin.web  루트다큐먼트를 지정하고 있다. (이곳이 시작점) 
    
#### 2. 192.168.89.131:10003 으로 들어가면 admin.wdb 의 index.html 로 들어가게 된다.

#### A2Js.ready(function(){ $.cachedScript('/js/login.js').done(function){ }) } 이런식으로 js를 부르고 실행시킨다. 
