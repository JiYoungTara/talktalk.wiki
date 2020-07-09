## appinshtor-server\server\htdocs 
- as.web  | eum.web | languages 

### as.web 
- fixed | node_modules | template | index.html
1. fixed : css, font, img, lib 들을 모아둔 폴더 
2. node_modules : node 단위별로 무언가 하는 것 같은데,, 잘 모르겠음
3. **template** : js , json, html 들의 집합이라고 보면 됨. 가장 중요한 곳. 

#### template
- js | json | partials 의 폴더로 이루어짐.
1. js : controllers | directives | filters | modules | refs | registers | services | app.js | main.js | route_config.js| route.js 
2. json : json 파일들을 모아둠
3. partials : 각각의 페이지에 대한 html 들이 존재. 

### as.web 과 eum.web 의 폴더트리 구조는 같음 

### languages
- appinsightor.languages | en.language | ko.language
1. appinsightor.languages : language의 config와 같다.
2. en.language , ko.language :  영어일 때, 한국어일 때의 변경되야 하는 값들을 저장한 파일들
