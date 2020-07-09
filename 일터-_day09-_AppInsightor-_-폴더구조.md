2020.07/09

## Appinsightor 위치 
- Appinsightor 설치방법을 통해 가상머신(VM Ware)의 root 디렉토리 안에 appinsightor | appinsightor-server 폴더를 만듬 
- appinsightor 는 아직 잘 모르겠고
- appinsightor-server 에서 이것저것 많이 하므로 이 폴더 구조를 살펴보고자 한다.


## appinsightor-server \ server 폴더구조
1. bin
> appinsightor_as | appingishtor_eum | appinsightor_as.pid | appingishtor_eum.pid 
>> appinsightor_as --start 하는 실행프로그램과 pid 값이 존재 

2. conf
> custom_plan | mmdb | ssl | appinsightor_as.properties | appingishtor_eum.properties 
>> sql문장들 모음 | geoLite.db | netfunnel.co.kr.key | appinsightor_as의 config 파일 | _eum의 config 파일

3. data
>  appinsightor.as   | appingishtor.eum  
>> db , statics
>>> service.db , system.db | a.sdb - application , d.sdb - day  , t.sdb - tier  (as에만 n.sdb - node 가 존재) 

4. logs
> access.eum.log | adminlog.as.log | adminlog.eum.log | appinsightor.as.log | appinsightor.eum.log 

5. msvc
> 확장자 .vcxproj 로 된 파일들이 존재. (MS - visual studio 빌드할 때 자동생성되는 것 )

6. sbin
> linux | windows | Makefile 
>> a2xx_common_shell.sh , a2xx_performance.sh | a2xx_common_shell.bat , a2xx_performance.bat | Makefile.am 

7. src
> .cc / . h / .o / .cc 의 확장자를 가진 파일들이 존재 ( C언어를 분할 컴파일한 파일들)

8. util
> .sh / .in 확장자들을 가진 폴더로 start() 와 stop() 등을 구성하는 것으로 보임 (잘 모르겠음)

9. **htdocs** - web과 관련 (모든 소스가 여기에 있다고 생각하면됨. 가장 중요해서 마지막에 넣음)
> as.web | eum.web | languages
>> htdocs 폴더구조는 새로운 page 에서 작업해야겠음 


