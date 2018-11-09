> [제타위키](https://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_%ED%86%B0%EC%BA%A37_%EC%BB%B4%ED%8C%8C%EC%9D%BC_%EC%84%A4%EC%B9%98) 방식

# CentOS 6 입니다

1. 다운로드
tomcat.apache.org 가서 왼쪽 메뉴 [Download] 에서 버전 선택

[jdk 버전별 tomcat 종속성](http://tomcat.apache.org/whichversion.html) : 

tomcat9 은 jdk 1.8 이상만 가능

tomcat8 은 jdk 1.7 이상 

tomcat7 은 jdk 1.6 이상

2. [Core] > tar.gz 링크복사

3. /usr/local 로 이동 후 다운로드

`cd /usr/local`

`wget http://apache.tt.co.kr/tomcat/tomcat-8/v8.5.24/bin/apache-tomcat-8.5.24.tar.gz`

4. 압축 해제 및 링크 연결

`tar xvf apache-tomcat-8.5.24.tar.gz`

`ln -s ./apache-tomcat-8.5.24 tomcat`

`rm -f apache-tomcat-8.5.24.tar.gz`

5. 서비스 구성

`touch /etc/init.d/tomcat`

`chmod 755 /etc/init.d/tomcat`

`vi  /etc/init.d/tomcat`

```
#!/bin/bash  
#JAVA_HOME=/usr/java/jdk
#export JAVA_HOME
#JRE_HOME=/usr/java/jre
#export JRE_HOME
#PATH=$JAVA_HOME/bin:$PATH  
#export PATH
CATALINA_HOME="/usr/local/tomcat"
NAME="$(basename $0)"
case $1 in  
start)  
sh $CATALINA_HOME/bin/startup.sh  
;;   
stop)     
sh $CATALINA_HOME/bin/shutdown.sh  
;;   
status)
if [ -f "/var/run/${NAME}.pid" ]; then
	read kpid < /var/run/${NAME}.pid
	if [ -d "/proc/${kpid}" ]; then
		echo "${NAME} (pid ${kpid}) is running..."
	fi
else
	pid="$(/usr/bin/pgrep -d , java)"
	if [ -z "$pid" ]; then
		echo "${NAME} is stopped"
	else
		echo "${NAME} (pid $pid) is running..."
	fi
fi
;;
restart)  
sh $CATALINA_HOME/bin/shutdown.sh  
sh $CATALINA_HOME/bin/startup.sh  
;;   
version)  
sh $CATALINA_HOME/bin/version.sh  
;;
*)
echo "Usage: $0 {start|stop|restart|status|version}"
;;
esac      
exit 0
```

6. 서비스 시작

`service tomcat start`


- [서비스 구성 다른 참조1](http://gafani.tistory.com/entry/CentOS7-systemd-%EC%97%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0)
- [서비스 구성 다른 참조2](http://blog.naver.com/PostView.nhn?blogId=ted1lee&logNo=220261637060&redirect=Dlog&widgetTypeCall=true)