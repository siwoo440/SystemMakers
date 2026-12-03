---

# SystemMakers

SystemMakers는 팀별 채널과 1:1 개인 대화에서 메시지와 파일을 주고받는 웹 채팅입니다. 회원가입 후 서버를 만들거나 초대 링크로 참여할 수 있습니다. 운영 사이트에서는 왼쪽 위 사람 아이콘으로 개인 대화를 열고, 왼쪽 아래 톱니에서 서버를 관리합니다.

---

## 실행과 접속

브라우저에서 운영 사이트에 바로 접속할 수 있습니다. [SystemMakers 운영 사이트 열기](https://projectsys.ddns.net/)

| 접속하는 곳 | 화면을 여는 방법 |
|---|---|
| Windows 서버 PC | 아래 두 서버를 실행한 뒤 [채팅](http://127.0.0.6:8088/Team006/index.html)을 엽니다. 게스트는 [로그인](http://127.0.0.6:8088/Team006/index.html#login-window)과 [회원가입](http://127.0.0.6:8088/Team006/index.html#signup-window) 화면도 바로 열 수 있습니다. |
| 같은 Wi-Fi의 다른 기기 | 웹과 Ratchet을 서버 PC의 Wi-Fi 주소로 실행합니다. 서버 PC에서 `./scripts/show-lan-url.ps1`을 실행해 표시된 웹 주소를 공유합니다. [같은 Wi-Fi 설정](docs/LOCAL-SETUP.md#같은-wi-fi에서-개발용으로-공유) |
| 직접 운영할 NAS | UGREEN DH4300 Plus에 Docker로 배포하고, 다른 Wi-Fi 또는 이동통신망에서 운영용 HTTPS 주소를 확인합니다. [배포와 외부 접속 확인](docs/NAS-DEPLOYMENT.md) |

Windows에서는 PHP 8.3, MySQL 8.4, PHP 확장과 Composer 의존성을 준비합니다. 새 DB에는 기본 스키마와 마이그레이션 001~007을 순서대로 적용합니다. 기존 DB는 먼저 백업하고 미적용 변경을 확인합니다. [개인 설정과 DB 준비](docs/LOCAL-SETUP.md) · [Ratchet 설치](docs/REALTIME.md)

MySQL을 실행한 뒤 저장소 루트에서 PowerShell 창을 두 개 열고 각 창에서 한 줄씩 실행합니다.

```powershell
.\scripts\start-dev.ps1 # 첫 번째 창에서 PHP 웹 서버 시작
.\scripts\start-realtime.ps1 # 두 번째 창에서 Ratchet 알림 서버 시작
```

ZIP 안의 `index.html`을 직접 열면 PHP가 실행되지 않아 로그인과 채팅을 사용할 수 없습니다. 다른 사람이 같은 대화에 참여하려면 서버를 실행한 사람이 공유한 웹 주소를 브라우저에서 열어야 합니다. `127.0.0.6`은 접속하는 기기 자신을 가리킵니다.

---

## 메시지 한 건이 전달되는 과정

1. 보낸 사람의 브라우저가 메시지 본문을 PHP API로 전송합니다. PHP는 세션과 CSRF 토큰을 검사하고, 해당 채널의 서버 소속 또는 개인 대화 참여 권한을 확인한 뒤 MySQL에 저장합니다.
2. 상대방이 같은 대화를 열고 있으면 Ratchet이 새 메시지 ID를 확인하고 WebSocket으로 변경을 알립니다. 상대방의 브라우저는 PHP API에서 본문과 첨부 정보를 조회해 화면에 표시합니다.
3. 실시간 구독 중에도 15초 간격으로 새 기록을 확인합니다. 연결이 끊기면 정상 조회 간격이 2초로 바뀌고, 조회 오류가 계속되면 재시도 간격이 늘어납니다. [실시간 연결과 권한](docs/REALTIME.md)

---

## 기능과 권한

아래 버튼 이름과 조작 방법은 이 저장소의 `main` 기준입니다. [운영 화면 13장](#운영-사이트-화면)

| 기능 | 사용 방법과 권한 |
|---|---|
| 서버와 채널 | 왼쪽 `+`로 서버를 만들면 ‘일반’ 채널이 함께 만들어집니다. **서버 설정**에서 초대 코드로 참여하거나 목록을 갱신합니다. 소유자에게는 초대 관리와 삭제가, 일반 회원에게는 탈퇴가 제공됩니다. 소유자와 관리자는 채널을 관리할 수 있습니다. |
| 초대 링크 | 로그인한 회원이 유효한 링크를 열면 해당 서버로 이동합니다. 게스트는 로그인 후 참여합니다. |
| 개인 대화와 친구 | **사람 목록 보기**에서 상대 이름, 최근 메시지, 저장 시각을 확인합니다. 이름이나 요약으로 검색하고, 읽지 않은 대화는 `!`로 확인합니다. 오른쪽 패널의 친구 이름을 눌러 개인 대화를 시작할 수도 있습니다. 차단 시 두 당사자의 신규 전송이 중단됩니다. |
| 메시지와 파일 | 채널과 개인 대화 모두 Enter로 전송하고 Shift+Enter로 줄을 바꿉니다. 채널의 그림 아이콘은 PNG·JPEG·WebP 파일 선택, 웃는 얼굴은 이모티콘 입력에 사용합니다. 텍스트는 최대 2,000자, 테스트용 첨부는 파일당 200 MB입니다. 검증을 통과한 PNG·JPEG·WebP는 채팅 안에서 미리 보고, 모든 첨부에는 원본 다운로드 링크가 표시됩니다. |
| 계정과 프로필 | 사용자명·이메일·비밀번호로 가입하고 이메일로 로그인합니다. 내 프로필에서 사용자명, 상태 메시지, 사진과 차단 목록을 관리합니다. |
| 좁은 화면 | 1050px 이하에서는 오른쪽 사람 아이콘이 친구 목록을 엽니다. 650px 이하에서는 왼쪽 메뉴 아이콘이 서버·채널 목록을 엽니다. 모바일에서는 한 번에 목록 하나를 열고, 바깥을 누르거나 Esc로 닫습니다. |

---

## 코드와 검사

채팅 화면은 어두운 바탕과 보라색 강조를 사용합니다. `index.html`에서 화면 구조를, `frontend/app.css`와 화면별 CSS에서 색상과 배치를 확인할 수 있습니다. [화면별 CSS](docs/UI-DIRECTION.md#색상과-조작-기준)

PHP 요청의 진입점, 메시지 저장·조회, 실시간 구독과 관련 테스트는 [코드 안내](docs/INDEX.md)에 모았습니다. 요청 필드와 오류 응답은 [API 명세](docs/API.md), 테이블 관계와 삭제 규칙은 [DB 구조](docs/DATABASE.md)에서 확인할 수 있습니다.

`main` 푸시와 PR에서는 화면·세션, 백업 실패 시 사본 보존, Linux AMD64·ARM64의 HTTPS·WSS·권한·DB 복원을 검사합니다. 실제 NAS의 인증서, 외부망 양방향 채팅과 휴대폰 검증은 배포 후 확인할 항목입니다. [자동 검사](.github/workflows/docker.yml) · [남은 작업과 최적화 측정 결과](docs/DEVELOPMENT-DIRECTION.md)

---

## 팀 역할

- `신**` — WebSocket·Ratchet과 JavaScript
- `제**` — PHP 백엔드·MySQL·회원 인증·메시지와 파일 API
- `황**` — 로그인과 채팅 화면 등 웹사이트 디자인

---

## 화면 살펴보기

2026년 12월 3일 운영 사이트에서 직접 촬영한 화면 13장입니다. 공개 이미지에서는 회원 이름, 대화 내용, 첨부 파일명을 가렸습니다. [운영 화면 13장 ZIP 내려받기](docs/assets/ui/systemmakers-ui-screenshots.zip?raw=true)

---

### 운영 사이트 화면

로그인 후 일반 채널을 열면 왼쪽에는 서버와 채널, 가운데에는 대화와 파일 첨부 클립, 오른쪽에는 친구 목록과 요청 알림 벨이 보입니다.

![운영 사이트에서 로그인 후 연 일반 채널과 친구 목록](docs/assets/ui/production-channel.jpg)

---

### 게스트와 회원 인증

게스트에게는 로그인 안내가 표시됩니다. 왼쪽 아래 로그인 아이콘을 누르면 이메일·비밀번호 입력 창이 열리고, 같은 창에서 회원가입으로 전환할 수 있습니다.

![운영 사이트의 게스트 메인 화면](docs/assets/ui/production-guest.jpg)

| 로그인 | 회원가입 |
|---|---|
| ![이메일과 비밀번호를 입력하는 로그인 창](docs/assets/ui/production-login.jpg) | ![사용자명·이메일·비밀번호를 입력하는 회원가입 창](docs/assets/ui/production-register.jpg) |

---

### 친구 요청

친구 패널의 벨을 누르면 받은 요청과 보낸 요청을 확인하고 사용자명으로 친구를 검색할 수 있습니다.

![받은 요청·보낸 요청과 친구 추가 검색이 보이는 창](docs/assets/ui/production-friend-requests.jpg)

---

### 서버와 채널 관리

왼쪽 아래 톱니에서 서버를 만들거나 초대로 참여할 수 있습니다. 채널 만들기는 서버 안의 텍스트 채널 목록에서 엽니다.

| 서버 메뉴 | 서버 만들기 |
|---|---|
| ![왼쪽 아래 톱니로 연 서버 메뉴](docs/assets/ui/production-server-menu.jpg) | ![서버 이름을 입력하는 서버 만들기 창](docs/assets/ui/production-server-create.jpg) |

| 초대로 서버 참여 | 채널 만들기 |
|---|---|
| ![초대 코드로 서버에 참여하는 창](docs/assets/ui/production-server-join.jpg) | ![채널 이름을 입력하는 채널 만들기 창](docs/assets/ui/production-channel-create.jpg) |

---

### 모바일 화면

폭 390px에서 촬영했습니다. 왼쪽 위 메뉴는 서버·채널 목록을, 오른쪽 위 사람 아이콘은 친구 목록을 엽니다.

| 게스트 기본 화면 | 회원의 일반 채널 |
|---|---|
| <img src="docs/assets/ui/production-mobile.jpg" width="245" alt="게스트에게 보이는 모바일 로그인 안내"> | <img src="docs/assets/ui/production-member-mobile.jpg" width="245" alt="회원이 모바일에서 연 일반 채널"> |

| 게스트의 왼쪽 서버·채널 목록 | 게스트의 오른쪽 친구 목록 |
|---|---|
| <img src="docs/assets/ui/production-mobile-panels.jpg" width="245" alt="모바일의 왼쪽 서버와 채널 목록"> | <img src="docs/assets/ui/production-mobile-friends.jpg" width="245" alt="모바일의 오른쪽 친구 목록과 로그인 안내"> |
