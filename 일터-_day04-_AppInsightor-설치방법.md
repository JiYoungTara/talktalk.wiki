### NetFunnel | Appinsightor  기본 설치 방법

1. 컴퓨터에서 테스트 하려면 가상머신을 깔아야함 --> VM ware | VirtualBox

2. 서버는 리눅스 환경에서 동작함 --> CentOS7 버전으로 다운로드 및 가상머신에 연결

3. 파일설치
- $  yum install autoconf.noarch
- $  yum install automake.noarch
- $  yum install libtool.x86_64
- $  yum install zlib-devel.x86_64
- $  yum install boost-devel.x86_64
- $  yum install openssl-devel.x86_64
- $  yum install rpm-build.x86_64
- $  yum install git.x86_64
- $  yum install gcc-c++.x86_64

4. git clone 해야함 --> liba2xx.git  & appinsightor.git | netfunnel.git

5. liba2xx설치 
- ./autogen.sh 
- ./configure
- make
- make install 

5-1. Appinsightor는 mongo-c-driver 설치 해야함. ( netfunnel 은 db 필요없음)
- appinsightor_path /lib 
- ./configure 
- make 
- make install 

6. 서버 컴파일
- cd appinsightor_path
- ./autogen.sh
- ./configure --with-liba2xx=liba2xx_path --with-mongoc=mongo-c-driver_path
- make

7. 설치가 끝난 후 방화벽을 풀어줘야만 진입가능
- iptables --L  list로 확인후 
- iptables --F  false로 방화벽을 풀어줌 

### 공통사항 이후 Netfunnel 설치방법 (Transaction Server 접속)
1. 라이센스 발급 
- ./t_netfunnel license
- vi netfunnel.ts.properties
- ./netfunnel_ts --start

2. 



### 공통사항 이후 Appinsightor  설치방법
1. 서버 설정 및 실행
- appinsightor_path/server/conf/appinsightor.as.properties 안에 정보들이 있음.
 --> vi appinsightor_path/server/conf/appinsightor.as.properties 으로 들어가서 admin.http.port 번호 등을 수정 및 확인
- cd appinsightor_path/server/bin
 --> ./appinsightor_as --start



