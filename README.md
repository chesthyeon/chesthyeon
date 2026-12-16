# 유방현 | IT Infrastructure Engineer

정보통신공학 전공과 현장 운영 경험을 바탕으로 전산 전반을 책임지는 엔지니어입니다.
서버·네트워크·보안 운영과 장애 대응, AWS 아키텍처 설계, Python 운영 자동화까지 두루 다룹니다.

[![Email](https://img.shields.io/badge/Email-yubanghyeon%40gmail.com-0969DA?style=flat-square&labelColor=24292F&logo=gmail&logoColor=white)](mailto:yubanghyeon@gmail.com)
[![solved.ac](https://img.shields.io/badge/solved.ac-supren-17CE3A?style=flat-square&labelColor=24292F)](https://solved.ac/supren)
[![AWS SAA Notes](https://img.shields.io/badge/Study-AWS%20SAA--C03-FF9900?style=flat-square&labelColor=24292F)](https://github.com/chesthyeon/saa-cheatsheet)
[![Baekjoon](https://img.shields.io/badge/Study-Baekjoon-0076C0?style=flat-square&labelColor=24292F)](https://github.com/chesthyeon/baekjoon-solutions)

## 🏢 Experience

### 자본시장연구원 · 전산 담당
`2026.12 ~ 현재`
- **인프라 운영**: 서버 운영·관리, 사내 네트워크 관리
- **정보보안**: 방화벽 정책 관리, 백신·엔드포인트 보안, 보안 관리 전반
- **사용자 지원**: PC 설치·유지보수 (OS 재설치, 장애 대응)
- **개발**: 사내 업무용 시스템·도구 개발

### 한국경제신문 · 편집부 CTS 전산팀
`2025.10 ~ 2026.10`
- 일간지 마감 시간 내 무중단 제작을 위한 신문 제작 시스템(CTS) 실시간 장애 1차 대응
- Windows Server 장애조치 클러스터(WSFC) 상태 점검 및 노드·리소스 관리
- 대외 거래처 연동용 FTP 서버 구축 (Passive Mode·NAT·방화벽 정책 구성)
- **주요 성과**
  - **출력 오류 해결**: 로컬에서 재현되지 않던 RIP 이미지 처리 오류의 원인(핫폴더 직접 입력)을 추적해 경로 분리. 이후 재발 없음
  - **제작 공정 자동화**: 순서대로 수동 실행하던 제작 프로그램들을 Python 스크립트로 일괄 자동화
  - **외주 프로그램 내재화**: 반복 오류가 나던 외주 지방선거 집계 프로그램을 Python으로 직접 개발해 대체

### ㈜스마트로 · 플랫폼개발실 인턴
`2023.04 ~ 2023.08`
- Flutter 기반 Android 키오스크 앱(SmilePOS) 개발 및 서버 API 명세 기반 연동

### 동국대학교 정보처 · IT 헬프데스크 (국가근로장학생)
`2016 · 2021 ~ 2022`
- PC 하드웨어 수리, OS 재설치, 강의실 PC 환경 구축·유지보수, 학내 기술 지원

## 📜 Certifications

| 자격증 | 발급 기관 | 취득 |
|---|---|---|
| AWS Certified Solutions Architect – Associate (SAA-C03) | Amazon Web Services | 2026.04 |
| COS Pro Java 1급 | YBM IT | 2024.10 |
| SQLD | 한국데이터산업진흥원 | 2023.04 |
| 정보처리기사 | 한국산업인력공단 | 2022.11 |
| 네트워크관리사 2급 | 한국정보통신자격협회 | 2014.11 |

## 🛠 Skills

| 분야 | 기술 |
|---|---|
| **Server / OS** | Windows Server (WSFC, AD, 파일·FTP 서버), Linux (Ubuntu, CentOS) |
| **Cloud** | AWS (VPC, EC2, ALB, Auto Scaling, RDS, S3, IAM, CloudWatch, CloudFormation) |
| **Network / Security** | TCP/IP, 방화벽·NAT 정책, VPC 서브넷·라우팅 설계, Security Group·Network ACL, 엔드포인트 보안 |
| **Database** | MS SQL Server, MySQL, Redis |
| **Automation / DevOps** | Python, PowerShell, Docker, GitHub Actions |
| **Development** | Java, Spring Boot, Flutter |

## 📁 Projects

### [RoomE: 실시간 소셜 플랫폼](https://github.com/chesthyeon/WEB2_3_CUBE_BE)
`2025.02 ~ 2025.03` · 5인 팀 · **PO · AWS 인프라 · CI/CD** · 🏆 프로그래머스 데브코스 우수상 · 인기상
- 부하 테스트 중 실시간 알림 지연을 SQL 배치 처리·Redis 캐싱·WebSocket 연결 관리 개선으로 해결 → **알림 응답 15초 → 1초 이내** (서버 증설 없음)
- Docker + GitHub Actions로 배포 자동화 → **배포 시간 30분 → 5분**, 배포 오류 감소

### [AWS 3-Tier 아키텍처 설계·구축](https://github.com/chesthyeon/AWS-3-Tier-)
`2021.03 ~ 2021.06` · 4인 팀 · **인프라 설계·구축** · Cloud4C Academy
- VPC 설계(Public/Private 서브넷 분리, 라우팅 테이블) 및 2개 AZ 분산 + ALB·Auto Scaling·RDS Multi-AZ 자동 페일오버 구성
- Security Group·Network ACL 계층별 접근 제어 및 Bastion Host 기반 Private 서브넷 관리
- **트러블슈팅**: RDS 연결 실패(SG 규칙), Private 서브넷 접근 불가(NACL·키 페어), LB 연결 실패(HTTP 허용 정책) 원인 규명 및 해결

<details>
<summary><b>학부 프로젝트 더 보기 (OCR 키오스크 · WildEarth NFT)</b></summary>
<br/>

#### [OCR 키오스크: 디지털 취약계층을 위한 주문 시스템](https://github.com/chesthyeon/Text-Recognition-kiosk)
`2022` · 동국대 팀 프로젝트 · **팀장 · 백엔드**
- 종이에 적은 메뉴를 카메라로 인식해 바로 주문하는 키오스크 (Spring Boot + Naver Clova OCR)
- DB 인덱싱·캐싱으로 조회 성능 개선

#### [WildEarth NFT: 멸종 위기 동물 NFT 플랫폼](https://github.com/chesthyeon/WildEarth_NFT)
`2022` · 동국대 캡스톤 디자인 · **팀장 · 풀스택** · A+
- Klaytn 스마트 컨트랙트(Solidity)로 NFT 민팅·판매·구매 구현, React + Caver-js 연동, IPFS 저장

</details>

## 🏆 Awards & Education

**수상**
- 프로그래머스 데브코스 최종 프로젝트 **우수상 · 인기상** (`2025.03`)
- 동국대학교 프로그래밍 경진대회 **은상** (`2021.11`)
- 티맥스 IT 희망학교 **멘토상** (`2016.12`)

**학력 · 교육**
- **동국대학교** 정보통신공학과 졸업 (`2024.08`)
- **프로그래머스 데브코스**: 클라우드 기반 백엔드 엔지니어링 2기 (`2024.10 ~ 2025.03`, 800시간)
- **Cloud4C Academy**: AWS 기반 3-Tier 아키텍처 과정 (`2021.03 ~ 2021.06`)

<details>
<summary><b>동아리 · 교육 봉사 활동 더 보기</b></summary>
<br/>

- 알고리즘 스터디 동아리 창단·회장 (`2021 ~ 2022`)
- SW 교육 강사: 네이버 1784 스쿨혁명 (`2023`), HI-SW 봉사단 (`2022`)

</details>
