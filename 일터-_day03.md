### 네 이놈 LINUX

그나마,,, 가상머신 설치도,, 쫌 친해진것 같긴하다...
그리고 아주 쬐끔 리눅스랑 친해진 것 같긴하다...;; 

리눅스 GUI 환경도 처음 써보고,, GUI 에서 Terminal을 사용하면 그냥 centOS를 최소 설치로 깔아서 하는 콘솔과 같이 사용할 수 있다는 것도 알았고,,
Terminal 에서 root로 가는 법도 알았고,,;; centOS는 최소 설치 하면 안된다는 것도 알았다.. ;; 설치해야되는게 너무 많은데,, 내가 그걸 할수가 없다는 사실도 깨달음

```shutdown -1 도 할 줄 알고 reboot도 할줄 안다. 

그리고 cd 를 이용해서 디렉토리를 찾아서  -> vi 편집기로 파일을 열고 i 키로 수정하기를 누른 뒤<br>  -> esc 로 나와서  -> :w :q 로 종료하는 것도 해봤다.```

```centOS 화면이 너무 작아서 폰트 사이즈 조절과 화면크기 조절을 해보려고 
/etc/default/grub
vga=795
을 시도해보았지만,, ㅋㅋㅋ 안됐다. PermissionDenied가 됬음..; 
그리고 root로 권한을 얻기 위해 su - 를 눌렀는데 Authentication failure 에러가 떠서 <br> -> sudo passwd root 를 하고 새로운 비밀번호를 생성했다.
(비밀번호가 제각각인건 함정..;; 기억이 가물가물해짐..) ```


```그리고 가상머신에서 사용가능한 console cmder ? 인 ConEmu를 다운받아서 해봤다. cmder에서도 root로 들어가는 것도 해보고 cd $HOME 으로 들어갈 수 있음 
cmder를 여러개 띄울 수 있는 것도 신기. 하나의 창에서 왼쪽 배열 오른쪽 배열로해서 두개를 한번에 띄우는 것도 신기. ```


''' 아,, 모르겟다..ㅠㅠㅠ AppInsightor 도 설치하고,, 어제는 NetFunnel도 설치해봤는데.,,, 뭐가 몬지 모르겟다.. ㅠㅠ 일단 appinsightor는 어렵다..ㅠㅠㅠ '''


### yum update 실패로 인한 (제일 시간을 많이 쏟았던) :  리눅스 IP 설정/ 변경
 - /etc/sysconfig/network-scripts
-> ifcfg-ens33
-> vi /etc/sysconfig/network-scripts/ifcfg-ens33
-> BOOTPROTO=none | ONBOOT=yes | IPADDR=192.168.100.80 | GATEWAY=

그래도 안됐다... 몇 시간 하는데도 제자리.. 결국... 다른 분들의 이야기에 의해서 접었다......;;;; 

yum clean all 도 해보고, systemctl stop NetworkManager 도 해보고, systemctl start NetworkManger도 해봤지만 모두 소용없음.

### rm | cat | more | tail 도 사용해봄 


