# 안전한 호스팅

나와 내 홈 네트워크만 플레이한다면 이 페이지는 건너뛰어도 됩니다. 서버가 인터넷에 공개되는 순간 모르는 사람들이 접근할 수 있게 되고, 그중 일부는 서버를 쓰러뜨리려 시도할 것입니다. 이 페이지는 서버를 계속 가동 상태로 유지하기 위한 내용입니다.

## tPoseidon이 처리하는 것과 처리하지 못하는 것

모든 tPoseidon 서버는 연결 가드(connection guard)를 실행합니다. 연결하는 각 주소를 감시하며 문제가 되는 연결을 차단합니다. 지나치게 많은 연결, 로그인하지 않는 연결, 정크 패킷 또는 과도한 크기의 패킷, 패킷 플러드(packet flood), 비밀번호 추측 등이 대상입니다. 이를 계속하는 주소는 일정 시간 차단됩니다. 일반 플레이어는 이를 전혀 눈치채지 못합니다.

이 가드는 볼류메트릭 DDoS(volumetric DDoS)를 막을 수 없습니다. 봇넷을 내 주소로 돌려 인터넷 회선을 쓰레기 트래픽으로 가득 채우는 공격입니다. 트래픽이 tPoseidon에 도달하기도 전에 피해를 줍니다. 피해가 회선 단에서 발생하기 때문에 PC의 어떤 프로그램으로도 이를 해결할 수 없습니다.

현실적인 해결책은 서버 앞단에 보호 장치를 두는 것뿐입니다.

* DDoS 필터링이 있는 호스트. 서버를 임대하는 많은 호스팅 업체가 네트워크 엣지에서 플러드를 필터링합니다. 가장 간단한 선택입니다.
* TCP 프록시 서비스. 트래픽을 받아 필터링한 뒤 정상적인 연결만 전달합니다. 실제 주소는 숨겨집니다. 아래의 "프록시 뒤에 있을 때"를 읽어보세요.

## 가정용 인터넷 연결을 이용해 호스팅하지 마세요

집 IP가 모든 플레이어의 클라이언트에 노출되므로 누구나 찾을 수 있습니다. 누군가 플러드를 일으키면 집 전체의 인터넷이 끊깁니다. 가정용 주소는 바뀌는 경우도 많아 플레이어들에게 문제가 생깁니다. 대신 작은 서버를 임대하세요. 커뮤니티 서버에는 사양이 높지 않은 머신이면 충분합니다.

## 클라이언트 포트만 여세요

| 포트 | 서버 |
| :--- | :--- |
| 9980 | 로비 (로그인) |
| 10006 | 채널 (캐릭터 선택) |
| 13336 | 시스템 (채팅, 친구, 파티, 길드) |
| 22006 | 게임 서버 1 |
| 23006 | 게임 서버 2 |
| 9990 | 아이템 샵 및 웹 포트 (아이템 샵이 켜져 있을 때만) |

이 값들은 기본값입니다. `tposeidon status`로 내 설정을 확인할 수 있습니다. 이 포트들에 들어오는 TCP를 허용하고 나머지는 모두 차단하세요. Windows 방화벽 및 라우터 설정 절차는 *Choosing who plays*를 참고하세요.

마스터 서버 포트(16646)는 열지 마세요. 마스터 서버와 서버 간 연결은 `127.0.0.1`에서만 수신 대기합니다.

## PostgreSQL을 로컬에 유지

데이터베이스는 PC 자체에서만 접근할 수 있어야 합니다.

* `postgresql.conf`에서 `listen_addresses = 'localhost'`를 유지하세요.
* `pg_hba.conf`에 `host ... 0.0.0.0/0` 줄을 추가하지 마세요.
* 방화벽에서 5432 포트를 절대 열지 마세요.
* `postgres` 관리자 계정에 긴 비밀번호를 사용하세요. tPoseidon 자체 계정은 자신의 데이터베이스만 건드릴 수 있습니다.
* 다른 PC에서 데이터베이스를 보려면 포트를 여는 대신 SSH 터널을 사용하세요.

## 웹 포트에 대한 HTTPS

웹 포트(기본값 9990)는 아이템 샵을 전달합니다. 또한 런처나 `tposeidon play --server`를 사용하는 플레이어의 로그인도 전달합니다. 플레이어의 비밀번호가 이 포트로 이동합니다. 일반 HTTP에서는 경로상의 누구나 이를 읽을 수 있습니다. 따라서 서버가 공개 상태일 때는 웹 포트를 HTTPS로 제공하세요.

1. 서버 PC가 읽을 수 있는 파일 형태로 도메인 인증서를 발급받으세요.
2. 환경 변수 `MT_WEBSHOP_URLS`에 https 주소를 지정하세요. 예: `https://play.example.org:9990`
3. 표준 ASP.NET Core 설정에 따라 환경 변수로 웹 서버에 인증서를 전달하세요. `ASPNETCORE_Kestrel__Certificates__Default__Path` = 인증서 파일 경로 `ASPNETCORE_Kestrel__Certificates__Default__Password` = 인증서 비밀번호
4. 서버를 재시작하세요.
5. 플레이어들에게 보안 주소를 안내하세요.
   * 서버 파일: `tposeidon server-file --web-url https://play.example.org:9990`
   * CLI 실행: `tposeidon play --server <address> --account <name> --web-url https://play.example.org:9990`
   * 직접 빌드한 런처: Connection 단계에서 보안 웹 주소 사용

로그인 패스는 웹 포트가 보는 주소에 묶입니다. 플레이어의 실제 주소를 숨기는 프록시를 쓰면 로비가 패스를 거부합니다.

## 연결 보호 설정

가드는 기본적으로 켜져 있습니다. 설정은 프로그램 옆에 있는 `tposeidon.json`의 `security` 섹션에 있습니다. tPoseidon은 이 파일을 저장할 때마다(setup 시점 및 매 시작 시점) 모든 기본값이 채워진 전체 섹션을 기록합니다. 따라서 그곳에서 모든 항목을 보고 변경할 수 있습니다.

설정을 변경한 뒤에는 서버를 재시작하세요: `tposeidon stop`, 이어서 `tposeidon start`. 사용할 수 없는 값(0인 한도, 또는 범위가 아닌 범위 값 등)이 있으면 `tposeidon start`가 거부하며 어떤 항목인지 알려줍니다. 기본값으로 되돌리려면 `security` 섹션을 제거하세요.

루프백(`127.0.0.1`)은 항상 허용되며 제한되지 않습니다. 관리자의 고정 IP나 자체 LAN처럼 신뢰하는 다른 주소는 `trustedAddresses`에 넣으세요. 네트워크 전체에는 `"10.0.0.0/8"` 같은 범위를 사용하세요.

### 한도

| 설정 | 기본값 | 동작 |
| :--- | :--- | :--- |
| `enabled` | `true` | 가드 전체를 켜거나 끕니다. |
| `trustedAddresses` | `[]` | 제한하거나 차단하지 않을 주소 또는 범위입니다. |
| `maxConnectionsPerAddress` | `32` | 한 주소가 한 서버에서 유지할 수 있는 열린 연결 수입니다. |
| `newConnectionsPerAddressBurst` | `20` | 한 주소가 한 번에 열 수 있는 새 연결 수입니다. |
| `newConnectionsPerAddressPerSecond` | `1` | 해당 허용량이 회복되는 속도입니다. |
| `maxConnections` | `4000` | 서버당 총 연결 수입니다. |
| `maxPendingHandshakes` | `512` | 아직 로그인하지 않은 서버당 연결 수입니다. |
| `handshakeTimeoutSeconds` | `30` | 이 시간 안에 유효한 데이터를 보내지 않는 연결은 닫힙니다. |
| `loginTimeoutSeconds` | `120` | 그때까지 로그인하지 않은 연결은 닫힙니다. |
| `idleTimeoutSeconds` | `600` | 이 시간 동안 무응답인 로그인된 채널 연결은 닫힙니다. 게임 연결에는 유휴 제한이 없습니다. `0`으로 설정하면 꺼집니다. |
| `partialFrameTimeoutSeconds` | `15` | 패킷을 절반만 보낸 상태로 이 시간 동안 방치된 연결은 닫힙니다. |
| `maxFrameBytes` | `16384` | 클라이언트가 보낼 수 있는 최대 패킷 크기입니다. 실제 패킷은 1 KB 미만입니다. |
| `packetBurst`, `packetsPerSecond` | `400`, `60` | 연결당 한 번에 보내는 패킷 수와 정상 상태 비율입니다. |
| `opcodeBurst`, `opcodePacketsPerSecond` | `60`, `10` | 단일 종류 패킷에 대한 동일한 한도입니다. |
| `opcodeAllowances` | 이동, NPC 대화, 채팅 | 플레이어가 자주 보내는 패킷 종류는 더 높은 한도를 받습니다. |

이 한도를 넘기거나 복호화되지 않는 패킷을 보내는 연결은 즉시 닫힙니다.

### 로그인

비밀번호가 연속으로 3번 틀리면 서버가 응답하기 전에 대기합니다: 1초, 다음 2초, 4초, 8초, 최대 16초(`loginFailuresBeforeDelay`, `loginDelayMaxSeconds`).

15분(`loginFailureWindowMinutes`) 이내에 한 계정에서 10회 실패(`accountLockoutFailures`)하거나 한 주소에서 30회 실패(`addressLockoutFailures`)하면 해당 계정 또는 주소가 15분(`lockoutMinutes`) 동안 잠깁니다. 잠긴 동안에는 비밀번호를 확인하지 않고 로그인을 거부합니다.

클라이언트에는 비밀번호가 틀렸을 때와 동일한 응답이 보입니다.

### 차단

한도를 어기면 주소에 스트라이크(strike)가 부여됩니다: 실수로 발생할 수 있는 일은 1, 실제 클라이언트가 절대 하지 않는 일은 5입니다.

60초(`strikeWindowSeconds`) 이내에 10 스트라이크(`strikesBeforeBan`)가 쌓이면 5분(`banMinutes`) 동안 주소를 차단합니다.

차단이 거듭될 때마다 최대 하루(`banMaxMinutes`)까지 두 배로 늘어납니다. 차단 없이 하루(`banForgetHours`)가 지나면 횟수가 초기화됩니다.

차단되면 모든 서버에서 해당 주소의 새 연결이 거부됩니다. 이미 게임에 접속해 있는 플레이어는 유지됩니다.

### 아이템 샵

샵에는 자체 한도가 있습니다: 주소당 한 번에 120개 요청 및 초당 20개 요청(`requestBurst`, `requestsPerSecond`), 최대 1 MB 요청 본문(`maxRequestBodyBytes`). 차단 목록과 허용 목록은 게임 서버와 공유합니다.

### 로그

각 사건은 해당 서버 로그에 짧은 한 줄로 기록됩니다. 주소 및 종류당 30초마다 최대 1회, 10초마다 20줄(`incidentLogIntervalSeconds`, `incidentLogLinesPerTenSeconds`)까지만 기록됩니다. 공격으로 디스크가 가득 차는 일을 막기 위함입니다. 줄이 생략될 때는 요약으로 몇 줄이 생략되었는지 알려줍니다.

## 주소 차단 및 허용

`tposeidon security` 명령은 각 서버의 가드가 보는 내용을 보여줍니다: 연결 수, 거부하거나 닫은 내역과 사유, 차단된 주소와 남은 차단 시간, 허용 목록, 최근 사건.

```text
tposeidon security ban 203.0.113.9
tposeidon security ban 203.0.113.0/24 --minutes 60 --reason "spam bots"
tposeidon security unban 203.0.113.9
tposeidon security allow 198.51.100.4 --reason "admin at home"
tposeidon security disallow 198.51.100.4
```

| 명령 | 동작 |
| :--- | :--- |
| `ban <address\|range>` | 모든 서버에서 주소 또는 범위를 차단합니다. `--minutes <n>`으로 시간을 제한할 수 있습니다. 없으면 해제할 때까지 유지됩니다. `--reason <text>`로 메모를 남깁니다. |
| `unban <address\|range>` | 해당 주소의 수동 및 자동 차단을 해제합니다. 스트라이크와 로그인 잠금 기록도 초기화합니다. |
| `allow <address\|range>` | 주소가 제한되거나 차단되지 않습니다. |
| `disallow <address\|range>` | 허용 목록에서 주소를 제거합니다. |

실행 중인 서버는 몇 초 안에 이를 반영합니다. 아무것도 재시작할 필요가 없습니다.

패널에서는 **Security**를 누르고 **Connection guard** 페이지를 여세요. 서버 목록, 차단된 주소(각각 Unban 버튼 포함), 주소 차단 입력란(1시간, 1일, 1주 또는 해제 시까지), 항상 허용 목록, 최근 사건이 표시됩니다.

목록은 `run/security/bans.json`에 보관됩니다.

## 프록시 뒤에 있을 때

플레이어가 TCP 프록시 서비스를 통해 접속하면 모든 연결이 플레이어가 아닌 프록시 주소에서 tPoseidon으로 들어옵니다. 그러면 가드는 뒤에 수백 명의 플레이어가 있는 소수의 주소만 보게 됩니다. 주소별 한도가 실제 플레이어에게까지 적용됩니다. tPoseidon은 프록시로부터 원래 주소를 읽지 않습니다. 두 가지 선택지가 있습니다.

* `maxConnectionsPerAddress`, `newConnectionsPerAddressBurst`, `maxPendingHandshakes`, `addressLockoutFailures`를 플레이어 수보다 훨씬 높게 올리세요. 가드가 패킷, 타임아웃, 계정 잠금은 계속 검사하지만 플레이어를 구분할 수는 없습니다. 차단에 주의하세요. 프록시 주소를 차단하면 모두가 접속할 수 없게 됩니다.
* 또는 프록시 주소 범위를 `trustedAddresses`에 넣으세요. 신뢰된 연결은 가드를 완전히 건너뜁니다. 이는 프록시가 자체적으로 플레이어별 필터링을 수행할 때만 의미가 있습니다.

어느 쪽이든 `setup`에서 공개 주소를 프록시 주소로 설정하세요. 로비에서 채널 및 게임 서버로 이동할 때 서버가 그 주소를 클라이언트에 전달하기 때문입니다. 프록시는 위 표의 모든 클라이언트 포트를 포워딩해야 합니다.

## 키와 파일 안전하게 보관하기

* `tposeidon.json`에는 데이터베이스 비밀번호가 들어 있습니다. 본인만 보관하세요. 게시하지 말고, 공유하기 전에 비밀번호를 제거하세요.
* 런처 서명 키(`tPoseidon` 폴더의 `launcher-signing-key.json`). 이를 가진 사람은 플레이어 런처에 파일을 푸시할 수 있습니다. 비공개로 유지하세요. 백업에도 복사되므로 백업도 비공개로 유지하세요. 유출이 의심되면 변경하세요: `tposeidon launcher rotate-key --yes`. *Making your own launcher*를 참고하세요.
* 게임 내 계정 생성(`TPOSEIDON_OPEN_REGISTRATION=1`)은 서버에 도달할 수 있는 누구나 계정을 만들 수 있게 합니다. 원하지 않는다면 꺼 두세요.
* 플레이어 비밀번호가 웹 포트로 이동합니다. HTTPS를 사용하세요.
* 업데이트: 플레이어에게는 본인 파일만 배포하고, 원본 게임 파일은 절대 배포하지 마세요.
* 보안 문제: 외부에서 서버를 다운시키거나 다른 플레이어 데이터를 읽거나 비밀번호 없이 로그인하는 방법을 발견했다면 공개적으로 게시하지 마세요. 저장소의 Security 탭에 있는 "Report a vulnerability" 버튼을 사용하세요: https://github.com/DeltaForceT/tPoseidon/security

최신 버전에서만 버그 수정이 이루어지므로 서버를 항상 최신 상태로 유지하세요. [업데이트 및 백업을](https://github.com/DeltaForceT/tPoseidon/wiki/Updating-and-backups) 참조하십시오 .