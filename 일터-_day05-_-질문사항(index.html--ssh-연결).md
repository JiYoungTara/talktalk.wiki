## index.html 질문사항
- id="foremove"  : 팝업창 관련 내용인가?
- ng-view : 여기에 끼워지는거 같은데 ,,     
- 폴더이동
-> lib/require/require.js로 갈 수 있는 이유는 빽단에서 as.web > fixed |template 을 같은 레벨로 보고 있음. (그래서 index.html 에서 fixed의 있는 lib로 이동할 때 그냥 바로 lib 라고 쓸 수 있음) 
## ssh 연결
- vscode 로 연결할 때 또는 comemu로 연결할 때 eum.netfunnel.co.kr(192.168.89.129 였나? ) 가 (192.168.89.131)으로 바뀌어서 password를 입력하라고 하는데 1111 의 비밀번호가 먹히지 않는다. 비밀번호를 지정해 준 적이 없는데 왜 안되는건가?   
--> conEmu 에서는 ssh root@192.168.89.131 로해서 들어가야함. 기존의 192.168.89.129를 host파일에서 root로 설정해줬기 때문에 root를 안 붙였던거.   
--> 메모장으로 host 파일을 관리자 권한으로 열어서 131로만 변경해주면 되는거였음   
---> 그리고 가상머신 환경설정에서 네트워크 > IPv4 > Manual > Address | NetMask | Gateway 설정해줘야함.    
---> 그렇지 않으면 DHCP는 동적할당이기 때문에 변경이 가능해서 서버주소가 바뀜. 


## route 연결 / 