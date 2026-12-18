---
title: DevOps & Cloud - Linux Basics
date: 2026-12-12T00:00:00+09:00
draft: false
---
# Linux 설치, 기본 명령어

## Linux 설치

VM Disk File ≈ Hard Disk (OS, App, Data, etc)  
↳ Capacity 설정시  

- Single file: 느림 + 이중화X   
- Multiple files: 빠름 (Disk File 여러개에 분산 저장 ≈ GPU)

VM에 Linux 마운트: Virtual Machine Settings → CD/DVD (IDE) →  사용할 Linux ISO image file (웹에서 다운로드) 선택

VM 초기설정시 마우스 입력이 Linux로 들어가서 본PC마우스가 안보임 → Ctrl + Alt 로 나올 수 있음 (창 맨 아래에 적혀있음)

※네트워크와 호스트 이름 설정  

- search domains: FQDN (Fully Qualified Domain Name)이 아닌 이름을 입력했을때 자동으로 뒤에 붙어서 조회를 시도학 도메인 접미사 목록  
- 호스트 이름 뒤에 [example.com](http://example.com) 붙이는 이유: 예시나 테스트 목적으로 안전하게 사용할 수 있도록 국제 표준으로 예약된 도메인

※root 비밀번호 → root가 비밀번호로 SSH 로그인하도록 허용: 보안상 하면 안됨 (∵시스템 전체를 장악당할 위험 &amp; 누가 어떤 작업을 했는지 추적하기 어려움)

Terminal에서 다음으로 설정 인터넷 설정 확인  

- ip route  
- cat /etc/resolv.conf  
- ping -c 3 DNS\_ip  
- nslookup www.\~\~

※CentOS 기본 환경 구성 ([https://raw.githubusercontent.com/ncs10322/ansible/main/setup.sh)](https://raw.githubusercontent.com/ncs10322/ansible/main/setup.sh)  
▷ 보안관련: SELinux &amp; firewalld  

- SELinux (SEcurity Linux) 모드: Red Hat 계열 Linux가 사용하는 보안 기능. 활성화시 패킷 차단 가능성이 있음 → permissive로 변경시 SELinux가 동작은 하지만 정책을 사용하지 않음 (차단X)  
- firewalld = Red Hat에서 사용하는 방화벽. 켜져 있을시 포트를 직접 열어줘야함  
※ SELinux, firewalld 모두 실제환경에서는 비활성화 시켜서는 안됨

▷ 패키지 Packages  

- httpd (HTTP Daemon): Apache web server package ※이미 인터넷 설정을 해놨고 사용도 가능한데 굳이 다운해야하는이유? 정확히 무슨 차이가 있는지?  
- gnome-tweaks &amp; gnome-extensions-app: 기타 설정 패키지들 (편의성)

▷ 절전모드 및 화면잠금 기능 해지  

- created symlink /etc/systemd/system/sleep.target → /dev/null.  
- created symlink /etc/systemd/system/suspend.target → /dev/null.  
- created symlink /etc/systemd/system/hibernate.target → /dev/null.  
- created symlink /etc/systemd/system/hybrid-sleep.target → /dev/null.

▷ .vimrc 파일 생성: vi 편집기 환경구성용  

▷ 등등등... 정리? ※

VM Cloning  
Cloning target은 반드시 꺼져 있는 상태이어야 함  
Clone Type

|  |  |  |  |  |
| -------- | -------------------------------------------------------------- | -------------------------------- | --- | --- |
|  | Linked Clone | Full Clone |  |  |
| Function | reference to the original VM<br>(≈ Linux Symbolic Link / 바로가기) | complete copy of the original VM |  |  |
| Pros | 복제시간이 빠르고 용량이 작음 | 원본이 손상돼도 사용가능 |  |  |
| Cons | 원본 손상시 사용 불가능 | 원본과 용량도 동일 |  |  |

복제 완료후 (full clone시) 이름 &amp; IP 조정  

- 호스트네임 변경: hostnamectl set-hostname "사용할 호스트네임"  
설정파일은 즉시 변경되지만 (cat /etc/hostname으로 확인시 바꾼 hostname 출력됨) 사용중인 터미널에는 즉시 반영되지 않음 (∵ 메모리에 이미 이전 hostname으로 올라가 있기 때문. 터미널 재실행하면 변경된 이름으로 보임)  
※- IP 주소 변경: nm-connection-editor &amp; (설정 변경, 저장 후 닫기) → nmcli connection up ens33 → systemctl restart NetworkManager  
혹은 아래 코드 사용  
nmcli connection modify ens33 ipv4.addresses "사용할 IP" \\ &amp;&amp; nmcli connection up ens33 &amp;&amp; systemctl restart NetworkManager

네트워크 테스트 Network Test: 마스터와 노드(복제)가 통신하는지 확인

SSH 키 생성 및 배포  
ansible: 제작된 코드 배포시 SSH 통신을 통해 배포 → 매번 패스워드 입력이 번거롭기 때문에 일종의 'key-pair' 개념을 위해 마스터에서 SSH키를 생성 후 배포  
terminal에서: ssh-keygen  
ls .ssh 디렉토리 아래: id\_rsa (비밀 키: 암호화된 데이터를 복구할때 사용), id\_rsa.pub (공개 키: 암호화할때 사용)  
02:46:55

Linux 기본 명령어

![image.png](/images/image.png)

|  | Command | Full Form | Options | Function |
| ------- | ------- | ----------------------- | --------------- | ----------------- |
| 디렉토리 관련 | pwd | Print Working Directory |  | 현재 작업 디렉토리 위치 출력 |
|  | cd | Change Directory | directory\_name | 해당 디렉토리로 이동 |
|  |  |  | \~ | 홈 디렉토리로 이동 (생략가능) |
|  |  |  | / | 루트 디렉토리로 이동 |
|  |  |  | - | 이전 디렉토리로 이동 |
|  |  |  | .. | 상위 디렉토리로 이동 |
|  | ls | LiSt |  |  |

## Terminal 단축키

Ctrl + l : 화면정리  
Shift + Insert : 붙여넣기 (Ctrl + V: 그래픽 기반 붙여넣기 → 지원되지 않음)

## 기타 정보

default(ip): 0.0.0.0/0 = 0.0.0.0 \~ 255.255.255.255 (ip주소 전체)

# Ansible

## 설치

## 모듈 Modules 4일차 02:08:56 참고해서 정리할것

### 'ping' module

### 'shell' &amp; 'command' modules

|  | shell | command |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 명령 처리 과정 | 1. **Python 프로세스 실행:** 동일하게 Python이 모듈 코드를 실행합니다.<br>2. **쉘 호출 준비:** Python은 문자열을 쪼개지 않고, 실행 대상을 `/bin/sh`로 고정한 뒤 인자로 `['-c', 'ls -l /tmp > out.txt']`를 준비합니다.<br>3. **1차 시스템 콜 (**`/bin/sh` **생성):** Python이 커널에 `execve`를 요청하여 `sh`**라는 쉘 프로세스를 먼저 띄웁니다.**<br>4. **쉘의 문법 해석 (Parsing):** 실행된 `/bin/sh`가 넘겨받은 문자열을 읽으면서 `>` 기호를 발견합니다. 쉘은 이를 파일 출력 리다이렉션으로 인식하고 `out.txt` 파일을 미리 열어 표준 출력(stdout)을 그쪽으로 연결(Redirection)해 둡니다.<br>5. **2차 시스템 콜 (**`ls` **생성):** 준비가 끝난 `/bin/sh`가 다시 커널에 `execve`를 요청해 `/usr/bin/ls -l /tmp`를 실행합니다.<br>6. **실행 결과:** `ls`의 출력이 화면(Python)이 아닌 `out.txt` 파일로 정상 저장됩니다. | 1. **Python 프로세스 실행:** SSH로 접속한 노드의 Python 인터프리터가 Ansible 모듈 코드를 실행합니다.<br>2. **자체 문자열 분리 (**`shlex.split`**):** Python 코드가 입력받은 문자열을 공백 기준으로 단순 분리하여 리스트로 만듭니다.<br>- 결과: `['ls', '-l', '/tmp', '>', 'out.txt']`<br>3. **경로 탐색 (**`PATH`**):** Python이 노드의 환경변수 `PATH`에서 `ls`라는 이름의 바이너리 파일(`/usr/bin/ls`)을 직접 찾습니다.<br>4. **시스템 콜 호출 (**`fork` **&amp;** `execve`**):** Python 프로세스가 자기 자신을 복제(`fork`)한 뒤, 커널의 `execve` 시스템 콜을 호출해 `/usr/bin/ls` 프로그램을 메모리에 덮어씌웁니다. 이때 나머지 리스트 요소들은 단순 텍스트 인자로 전달됩니다.<br>5. **실행 결과:** `ls` 프로그램 입장에서는 `>`나 `out.txt`가 쉘의 리다이렉션 기호가 아니라, **단순히 조회해야 할 파일/폴더 이름**으로 전달됩니다. 결국 \*"그런 파일이나 디렉터리가 없습니다 (`>`)"\*라는 에러가 발생합니다. |
|  | 해석을 진행하지 않고 /bin/sh 프로세스에 넘겨서 쉘이 해석하게 함 | Ansible의 Python Script가 직접 문자열을 쪼갠 뒤 OS Kernel로 넘김 |

※ 명령 처리 과정 다시 정리할것 (4일차 01:12:09 참고)  
※ shell이 더 편한것 같은데 굳이 command를 사용하는 이유?

### 'user' module

4일차 01:48:53

## 'yum' &amp; 'service' modules

state값 유형 ※ 설치, 삭제 / 시작, 재시작, 중지, enabled값 유형, 활성화, 비활성화 (4일차 01:46:58 \~ 47:44)

### 'copy' &amp; 'fetch' modules

src, dest

### 'lineinfile' module

## 배포

### 인벤토리 Inventory

정적 인벤토리

| 형식 | INI | YAML |
| --- | --- | ---- |
|  |  |  |
|  |  |  |

동적 인벤토리

### 앤서블 구성 파일 관리

## 앤서블 플레이북 Ansible Playbook 4일차 04:11:25

※추가 공부할것: search domains, fqdn