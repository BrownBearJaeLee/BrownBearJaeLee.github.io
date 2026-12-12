---
title: DevOps & Cloud - Linux Basics
date: 2026-12-12T00:00:00+09:00
draft: false
---
# 1일차 (26.12.05): Linux 설치, 기본 명령어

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

SELinux 모드: Red Hat 계열 Linux가 사용하는 보안 기능. 활성화시 패킷 차단 가능성이 있음  
02:17:00

## Linux 기본 명령어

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

※추가 공부할것: search domains, fqdn