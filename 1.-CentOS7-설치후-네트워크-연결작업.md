## 버전확인
`grep . /etc/*-release`

## 네트워크 설정
- `$ ip addr` 하면 eth0 또는 ens33, enp0s3 암튼 e로 시작하는 것 나옴
- `$ cd /etc/sysconfig/network-scripts/`
- `$ ls -al ifcfg*` 하면 위의 이름중 하나가 나온다
- `$ vi ifcfg-eth0` (ens33 등) 해당 파일 수정
- DHCP 사용하려면 `ONBOOT=no` 부분을 `ONBOOT=yes` 로 바꾸면 된다 
- `dhclient -r eth0`  (ens33 등)
- `dhclient eth0` (ens33 등)

## DHCP 사용시(전체 파일내용)
```
>TYPE=Ethernet
BOOTPROTO=dhcp
DEFROUTE=yes
PEERDNS=yes
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens33
UUID=00d46a0e-f07e-44b7-933b-32ff5a1a04e2
DEVICE=ens33
ONBOOT=yes
```

## 정적 IP 설정 (위에 내용에 아래만 수정 및 추가)
```
>BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.0.101
GATEWAY=192.168.0.1
NETMASK=255.255.255.0
DNS1=8.8.8.8
DNS2=8.8.4.4
```

## 리부팅
`shutdown -r now`

## 네트워크 확인
- `$ yum check-update` 로 네트워크 확인한다. (또는 curl ipinfo.io 등)

## ssh 서버 설치
- `$ yum install -y openssh-server`
- `$ service sshd start` 또는 CentOS7 `systemctl start sshd` 후 
- `$ chkconfig sshd on` 또는 CentOS7 `systemctl enable sshd.service`
- `$ systemctl status sshd` 로 확인
- `$ vi /etc/ssh/sshd_config` 파일내 `PermitRootLogin no` 설정

## `ifconfig` 또는 `netstat` 등 명령어 사용하려면
- `$ yum install -y net-tools` 설치

## `lsof` 도 설치
- '$ yum install -y lsof`

## yum 업데이트 
- `$ yum update -y` 로 패키지를 최신버전으로 업데이트
- [자동설정](/admin/tech/issue/111#yb-header-yum-%EC%9E%90%EB%8F%99-update)

## 시간대 설정
- `$ ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime`

## 보안업데이트 확인
```
# yum list-security --security (CentOS7 은 설치됨)
# yum updateinfo list security all
# yum list-security --security
# yum update --security
# vi /etc/ssh/sshd_config
 PermitRootLogin no
```

## hostname 설정
- `hostnamectl status` 로 확인
- `hostnamectl set-hostname aaa.com` 로 설정