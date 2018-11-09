[ref](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)

## 기존에 Java 가 있는지 확인

`java -version`

## 우분투 패키지 인덱스 udpdate

`sudo apt update`

## jdk8 설치

`sudo apt install openjdk-8-jdk`

---
# 오라클 jdk 설치

## 우분투 패키지 저장소 추가

`sudo add-apt-repository ppa:webupd8team/java`

Enter 입력으로 진행

## 우분투 패키지 인덱스 udpdate

`sudo apt update`

## jdk8 설치

`sudo apt install oracle-java8-installer`

다운로드후 라이센스 수락하면 됨

---
# 여러 버전 관리

`sudo update-alternatives --config java`

번호로 원하는 버전 선택

`sudo update-alternatives --config javac`

