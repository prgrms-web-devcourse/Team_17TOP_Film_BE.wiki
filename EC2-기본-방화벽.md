# EC2 기본 방화벽 

## EC2 기본 방화벽 확인하기

EC2에 적용된 방화벽은 2개가 있다.

- ufw
- firewalld

# firewalld

## 동작확인

### 방법 1

둘 중 firewalld 방화벽은 기본으로 들어가 있는 방화벽이다. 돌아가는지 확인해보자

```bash
sudo firewall-cmd --state
``` 

위와 같이 명령어를 입력했을때 running 이라고 나오면 동작중이다.

### 방법 2

```bash
sudo systemctl status firewalld
```

active 라고 나오면 동작중이다.

## 포트열기

아래의 명령어로 포트를 열어주자

```bash
sudo firewall-cmd --permanent --zone=publid --add-port=[포트번호]/tcp
```

사용예는 다음과 같다.

```bash
sudo firewall-cmd --permanent --zone=publid --add-port=80/tcp
sudo firewall-cmd --permanent --zone=publid --add-port=443/tcp
sudo firewall-cmd --permanent --zone=publid --add-port=8080/tcp
```

포트를 열거나 닫고 난 후에는(설정을 바꿔준 후에는) 재실행을 해줘야한다.

## 재실행

```bash
sudo firewall-cmd --reload
```
