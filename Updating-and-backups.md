# 업데이트 및 백업 (Updating and backups)

계정과 캐릭터는 사용자의 자체 PostgreSQL 데이터베이스에 저장됩니다. 데이터 초기화(wipe)는 발생하지 않습니다. 버전 간에 변경될 수 있는 부분은 데이터가 저장되는 방식입니다. 이것이 매 업데이트 전에 백업을 수행해야 하는 이유입니다.

## 백업 만들기

백업의 일관성을 유지하기 위해 서버가 중지된 상태여야 합니다.

```
tposeidon stop
tposeidon backup
```

패널에서: 서버를 중지하고 메인 창에서 **Back up**을 누릅니다. 서버가 여전히 실행 중이면 패널에 "Stop the servers before a backup."(백업 전에 서버를 중지하세요.)이라는 메시지가 표시됩니다.

백업 파일은 tPoseidon 폴더 내의 `backups` 폴더에 생성됩니다. 파일 이름은 `tposeidon-20261031-120000.dump`와 같은 형태입니다. 패널과 명령어는 전체 경로를 출력합니다.

런처 서명 키(`tposeidon-<time>.launcher-signing-key.json`)가 있는 경우, 백업 시 그 옆에 함께 복사됩니다. 이 파일들은 비공개로 보관하세요. 직접 제작한 콘텐츠는 `server-data` 폴더에 있습니다. 데이터베이스 백업에는 이 폴더가 포함되지 않으므로 별도로 복사해 두세요.

`backups` 폴더를 주기적으로 다른 디스크나 다른 PC에 복사해 두세요. 디스크가 고장 나면 같은 디스크에 있는 백업은 도움이 되지 않습니다.

### 백업 작동 방식

백업에는 `pg_dump`가 사용됩니다.

1. `pg_dump`가 PATH에 등록되어 있거나 일반적인 PostgreSQL 폴더(Windows의 경우 `C:\Program Files\PostgreSQL\<version>\bin`)에 있으면 tPoseidon이 이를 사용합니다. PostgreSQL 설치 프로그램은 해당 경로에 파일을 배치합니다.
2. 그렇지 않으면, tPoseidon은 설정된 데이터베이스 호스트 및 포트를 게시(publish)하는 실행 중인 Docker 컨테이너(예: `127.0.0.1:5433->5432/tcp`)를 찾습니다. 해당 컨테이너 내부에서 `pg_dump`를 실행하여 동일한 `backups` 폴더에 파일을 기록합니다.

따라서 PostgreSQL이 Docker에서 실행 중인 경우 PC에 `pg_dump`가 설치되어 있을 필요가 없습니다. 이를 위해서는 Docker가 실행 중이어야 하고, 컨테이너가 시작되어 있어야 하며, 게시된 포트가 설정(setup)의 포트와 일치해야 합니다.

두 가지 방법 모두 작동하지 않으면 무엇이 누락되었는지 메시지로 알려줍니다. 백업 없이 서버를 강제로 시작하려면 다음을 실행하세요:

```
tposeidon start --no-backup
```

패널에서는 **Start without a backup**을 선택합니다.

## 새 버전으로 업데이트

먼저 릴리스 노트를 읽으세요. 변경 사항이 나열되어 있습니다. 데이터베이스를 변경하는 릴리스의 경우 맨 위에 해당 내용이 명시되어 있습니다.

### 쉬운 방법: Update now

패널은 시작할 때와 그 이후 6시간마다 새 릴리스를 확인합니다. 새 릴리스가 있으면 패널 상단에 알림 바가 나타납니다.

1. **Update now**를 클릭합니다.
2. 패널이 릴리스를 다운로드하고 서명을 확인합니다. 일치하지 않는 부분이 있으면 그 자리에서 중단되며 아무것도 변경되지 않습니다.
3. GM이 접속해 있는 경우, 플레이어들에게 카운트다운과 함께 공지가 전송됩니다.
4. 서버가 중지되고 데이터베이스가 백업됩니다.
5. 프로그램이 교체되고 모든 것이 다시 시작됩니다.

새 버전이 시작되지 않으면 패널이 이전 버전과 백업을 다시 복원합니다.

작동 방식은 **Settings**, **tPoseidon updates**에서 선택할 수 있습니다: 알림만 받기(only tell me), 원클릭(기본값), 또는 특정 시간에 자동 실행. 해당 메뉴에서 카운트다운 시간도 설정할 수 있습니다.

Linux 또는 패널 없이 사용하는 경우:

```
tposeidon update check
tposeidon update install
tposeidon update status
```

정전 등으로 인해 업데이트가 중단된 경우 `tposeidon update recover`를 실행하면 이전 버전으로 되돌립니다.

### 설치 프로그램(Installer) 사용

새 `tposeidon-setup-<version>-win-x64.exe`를 다운로드하고, 서버를 중지한 뒤 백업을 만들고, 패널을 닫은 다음 동일한 폴더에 설치 프로그램을 실행합니다.

### 압축 파일(zip)로 수동 업데이트

1. 서버 중지: `tposeidon stop`
2. 백업 생성: `tposeidon backup`
3. 제어판(control panel)과 런처를 닫습니다.
4. 이전 폴더 위에 새 패키지의 압축을 풉니다. 파일 덮어쓰기 확인 시 '예'를 선택합니다.
5. 서버 시작: `tposeidon start`

### 유지되는 항목

- `tposeidon.json` (사용자 설정)
- `server-data\` (사용자 제작 콘텐츠, 이벤트, 드롭 및 상점)
- `updates\` (플레이어 런처가 다운로드하는 항목)
- `launcher-signing-key.json`
- `backups\`
- `log\`

데이터베이스는 폴더 외부의 PostgreSQL에 있습니다. 새 버전에서 설정 이름이 변경되거나 제거된 경우 릴리스 노트에 명시됩니다.

### 업데이트 후 첫 시작

데이터베이스가 이전 버전에서 마지막으로 사용된 경우 `tposeidon start`가 이를 알리고 "Back up the database first?"(먼저 데이터베이스를 백업할까요?)라고 묻습니다. '예'라고 답하세요. 패널에서도 창을 통해 동일하게 물으며 **Back up, then start** 및 **Start without a backup** 옵션을 제공합니다. 키보드 입력이 없는 실행 환경에서는 백업에 실패할 경우 메시지와 함께 시작이 중지됩니다.

이후 서버는 다음 작업을 수행합니다:

- 데이터베이스 변경 사항을 한 번 적용합니다("Updating the database tables...").
- 클라이언트로부터 서버의 월드 데이터를 한 번 다시 빌드합니다("takes a minute").
- 서버를 시작합니다.

### "This release changes the database" (이 릴리스는 데이터베이스를 변경합니다)

릴리스 노트가 이 문구로 시작하는 경우, 첫 시작 시 데이터가 저장되는 방식이 변경됩니다. 백업 없이는 되돌릴 수 없습니다.

- 반드시 백업을 만드세요. 건너뛰지 마세요.
- 새 버전이 데이터베이스를 한 번 건드린 후에는 이전 버전으로 되돌아가지 마세요. 이전 버전에서는 데이터를 읽지 못할 수 있습니다.
- 되돌아가야 하는 경우 업데이트 전에 만든 백업을 복원하고 이전 패키지를 사용하세요.

버전 번호는 `1.0.0`과 같이 `MAJOR.MINOR.PATCH` 형태를 띱니다.

- 수정 사항만 포함된 릴리스는 `PATCH`가 올라갑니다(예: `1.0.1`). 이전 버전 위에 바로 덮어씌울 수 있습니다.
- 더 큰 변경 사항이 있는 릴리스는 `MINOR`가 올라갑니다. 데이터베이스를 변경하는 경우 노트 상단에 해당 내용이 표시됩니다.

최신 버전에 대해서만 수정 사항이 제공됩니다. 보안 패치는 언제든 배포될 수 있습니다.

### 0.92에서 1.0으로 업그레이드

1.0은 데이터베이스를 변경하므로 먼저 백업하세요. 모든 서버를 함께 업데이트해야 하며, 0.92 서버와 1.0 서버는 동시에 작동할 수 없습니다. 패널의 모양이 변경되어 "..." 메뉴가 사라졌으며, 각 항목이 어디로 이동했는지는 *The control panel* 문서를 참고하세요. 앞으로 설치 프로그램이 서버를 관리하도록 하려면 설치 프로그램을 실행하고 서버가 있는 폴더를 선택하세요.

## 백업 복원

복원을 실행하면 데이터베이스의 데이터가 백업의 데이터로 대체됩니다. 백업 이후에 생성된 모든 데이터는 손실됩니다.

1. 서버를 중지합니다: `tposeidon stop`.
2. 백업을 생성한 tPoseidon 버전과 같거나 더 이전 버전을 사용합니다.
3. 데이터베이스로 복원합니다. PC에 `pg_restore`가 있는 경우(PostgreSQL의 `bin` 폴더에서 cmd를 열거나 PATH에 등록):

```
pg_restore -h localhost -p 5432 -U postgres -d tposeidon --clean --if-exists C:\tPoseidon\backups\tposeidon-20261031-120000.dump
```

본인의 호스트, 포트, 데이터베이스 이름 및 파일 경로를 사용하세요. 관리자 비밀번호를 묻는 메시지가 나타납니다.

Docker에서 PostgreSQL을 사용하는 경우 `docker ps`로 컨테이너 이름을 찾은 다음 tPoseidon 폴더의 cmd에서 다음을 실행합니다:

```
docker exec -i <container> pg_restore -U postgres -d tposeidon --clean --if-exists < backups\tposeidon-20261031-120000.dump
```

1. 서버를 시작합니다: `tposeidon start`.
2. 런처 서명 키도 분실한 경우 `backups` 폴더에서 `tposeidon-<time>.launcher-signing-key.json` 파일을 tPoseidon 폴더로 복사하고 이름을 `launcher-signing-key.json`으로 변경합니다.

매 업데이트 전과 플레이하는 중간중간에 백업을 진행하세요.

## 버전 확인

`tposeidon status`를 실행하면 버전이 출력됩니다. `tposeidon version`도 마찬가지입니다. 패널에서는 제목 표시줄에 버전이 표시됩니다.