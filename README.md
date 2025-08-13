# 💾 Veeam Backup & Replication 실습 프로젝트

> Windows Server 2022 환경에 Veeam Backup & Replication Community Edition을 설치하고, Ubuntu 22.04 VM을 대상으로 백업 및 복구 테스트를 진행한 프로젝트입니다.

---

## 📘 프로젝트 개요

본 프로젝트는 Windows Server 2022에 Veeam을 설치하고, VMware Workstation 환경에서 운영 중인 Ubuntu 22.04 가상 머신을 대상으로 백업과 복구 실습을 수행했습니다.  
특히, 홈 디렉터리 삭제 후 복구를 통해 데이터 복원 가능 여부를 검증하고, 파일 수준 복구의 한계와 실제 운영 환경에서 고려해야 할 사항을 확인했습니다.

---

## 🖥️ 시스템 구성

| 항목        | 내용                                   |
|-------------|--------------------------------------|
| 백업 서버   | Windows Server 2022 (Veeam B&R 설치)  |
| 대상 서버   | Ubuntu 22.04 (VMware Workstation)     |
| 백업 방식   | Entire Computer 백업 및 파일 수준 복구  |
| 연결 방식   | SSH + Veeam Linux Agent               |
| 관리 도구   | Veeam B&R Console, CLI (veeamconfig) |

---

## 🛠️ 주요 작업 및 테스트

- Windows Server 2022에 Veeam Backup & Replication 설치  
- Ubuntu 22.04 VM에 Veeam Linux Agent 설치 및 연동  
- Protection Group 생성 및 대상 서버 등록  
- 백업 잡(Job) 생성, 전체 및 증분 백업 수행  
- 홈 디렉터리 `rm -rf /home` 삭제 후 Veeam 파일 수준 복구 테스트  
- 복구 시 덮어쓰기(Overwrite) 기능 테스트 및 동작 확인  
- Instant Recovery 기능 VMware Workstation 환경에서 테스트  

---

## ⚠️ 파일 수준 복구 시 주의 사항

파일 수준 복구는 백업 시점에 존재하는 파일을 덮어쓰는 방식으로 동작합니다.  
따라서, 패키지 설치나 시스템 구성 변경과 같이 연관된 여러 파일과 설정이 복합적으로 변경된 경우에는,  
복구 이후에도 기존에 설치된 소프트웨어가 완전히 제거되거나 이전 상태로 완전 복원이 되지 않을 수 있습니다.

> 예를 들어, nginx 패키지 설치 전 상태로 복구를 시도해도, 패키지가 설치된 상태라면 복구된 파일 외에 패키지 관련 다른 파일이나 설정은 남아 있을 수 있음을 확인.

따라서, 시스템 전체를 원상복구해야 할 경우에는 전체 이미지 복구(Entire VM Restore)나 OS 재설치 후 복원이 필요.

---

## 🐞 트러블슈팅 및 문제 해결

- `veeamconfig mode not set` 오류 발생 시 `managed` 모드로 전환하여 해결  
- 복구 시 `worker unexpectedly failed flrworker` 에러 발생 시 SSH 연결과 인증 확인 및 재시작으로 해결  

---

## 🖼️ 스크린샷 

### 백업 잡 성공 화면  
![Backup Job Success](images/backup_job.png)

### Protection Group 연결  
![Protection Group](images/protection_group.png)

### 홈 디렉터리 복구 완료 화면  
![Recovery Home](images/recovery_home.png)

---

## ✍ 느낀 점

- Veeam의 백업 및 복구 원리 이해 및 실제 운영 환경에서의 적용 가능성 체험  
- 파일 수준 복구의 한계와 전체 시스템 복구 필요성에 대한 현실적 이해  
- VMware Workstation 환경에서 Instant Recovery를 통한 빠른 복구 경험  

---


