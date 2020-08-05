### git으로 내려받은 netfuunnel 컴파일 
1. git 을 이용해서 netfunnel2를 다운받는다.
2. 이때는 소스들 밖에 없기 때문에 complie 해줘야 한다
   1. netfunnel 폴더에 보면 autogen.sh 가 있다. -> ./autogen.sh 로 실행시킨다.
   2. netfunnel 폴더에 보면 configure  가 있다. -> ./configure 로 실행시킨다.
   3. make -j4  명령어를 실행시킨다.
   4. make 를 하고
   5. make install 을 한다. -> make install은,, 고객들에게 소스파일을 보여줄수 없어서 실행파일만 있게 해놓는것..?; 이라고 들은것같다.;;
3. 이렇게 컴파일하면 server 안에 bin 폴더 및 .o 를 가진 파일들도 생긴다.
4. server -> bin -> ./netfunnel_ts --start 로 실행가능.  ( _ts | _ss | _ic | _tool  등이 있다. ts가 가장 기본)

### license 실행시키기
- start 시켰는데도 작동이 안된다고 하면 logs 폴더안에 netfunnel.ts.log를 찾아본다. (라이센스가 없다면 라이센스 키가 올바르지 않다고 에러가 발생됐을 것)
- netfunnel 폴더안의 test 폴더로 이동해서 ll |grep "t_netfunnel" 를 해서 목록을 본다.
- t_netfunnel 라는 파일이 있는지 확인  -> ./t_netfunnel license  로 실행시킨다. 
 1. key string 값 : rkqehfdlrkqtnsdl (갑돌이갑순이) 
 2. input license file? pjy.license (파일이름) 
 3. create new file? yes
 4. input command : n (new)
 5. input type : 1 (service)
 6. input expire : y (yes)
 7. input edition : 2 (enterprise)
 8. expire date : 20/12/31 
 9. service index : 4 (index 번호 )
 10. action of service : 9 (90개의 액션값을 만들겠다. x10을 해주는거라 최대 90까지 가능)
 11. current user limit : 99 (99 x 1000 개의 값을 만들겠다.)
 12. product serial number : pjy01 (string값으로 정해)
 13. input command : n ( new)  해서 위와같이 똑같이 작성  -> 두번째 service 생성한 것 
 14. input command : s (save)를 하고 q (quit)을 하면 내가 n (new)를 통해 만든 서비스 갯수가 추가된 라이센스를 만들 수 있음
- netfunnle 폴더 안에 test.license 파일이 생성된다. 
- mv test.license conf 명령어를 사용해서 conf 폴더로 이 파일을 이동시킨다.
- vi netfunnel.ts.properties  를 이용해서 편집기에 들어가서 netfunnle.ts.license.file = conf/test.license  -> 라이센스 파일을 conf에 있는 test.license로 사용하겠다고 지정
