<!--Heading-->
# 설치 중

이 페이지는 아무것도 없는 상태에서 서버를 실행하는 단계로 안내합니다. 약 15분 정도 소요됩니다.

# 필요한 것

항목 | 세부 정보
-- | --
Windows 또는 Linux | Windows 10 또는 11(64비트) 또는 Linux x64.
포스트그레스SQL | 버전 14 이상. 저는 버전 16에서 테스트했으니, 가능하면 16 또는 17을 선택하세요.
KR 2014 클라이언트 | 2014년 1월 28일 KR 클라이언트는 원본 설치 프로그램이나 아카이브에서 바로 추출한, 수정되지 않은 원본입니다. 다른 서버나 도구(번역 파일, 패치된 프로그램, 기타 데이터 파일 등)를 사용하여 변경된 클라이언트는 tPoseidon에 문제를 일으켜 제대로 작동하지 않을 수 있습니다. 저는 그러한 클라이언트를 제공하지 않으며 링크도 연결하지 않습니다.
글을 쓸 수 있는 폴더 | tPoseidon은 프로그램 옆에 설정, 로그 및 백업을 저장합니다. 사용하지 마십시오 ```C:\Program Files.```

## 1단계. PostgreSQL을 설치합니다.
PostgreSQL은 계정과 캐릭터 정보를 저장합니다. 한 번 설치하면 됩니다. tPoseidon은 설치 과정에서 자체 데이터베이스와 제한된 로그인 계정을 생성합니다.

### 옵션 A. PostgreSQL용 Windows 설치 프로그램
1. PostgreSQL 웹사이트에서 Windows 설치 프로그램을 다운로드하세요: https://www.postgresql.org/download/windows/
2. 실행하고 기본 설정을 그대로 유지하세요. 마지막에 "스택 빌더"를 선택 해제할 수 있습니다.
3. 사용자 암호를 입력하라는 메시지가 나타나면 ```postgres```암호를 선택하여 적어 두십시오. 이것은 설정 시 관리자 로그인에 사용됩니다.
항구를 떠나십시오 ```5432```.
4. PostgreSQL은 이제 Windows 서비스로 실행되며 Windows 시작 시 자동으로 실행됩니다. 설치 후 포트 5432에서 응답이 없다는 메시지가 표시되면 Windows 키를 누르고 '서비스 시작'을 입력한 다음 ```services.msc```창을 열고 'PostgreSQL'로 시작하는 서비스를 찾아 ```postgresql```시작하십시오.

리눅스에서는 ```postgresql```사용 중인 배포판의 패키지를 설치하고 사용자에게 암호를 설정하십시오 ```postgres```.

### 옵션 B. Docker
Docker를 이미 사용 중인 경우에만 이 기능을 사용하십시오.

1. 새로운 빈 폴더를 만드세요.
2. 해당 폴더에 이 텍스트로 된 파일을 만드세요 ```compose.yml```. . 부분에 자신의 암호를 입력하세요 ```pick-a-password```.

```
services:
  postgres:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: pick-a-password
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - tposeidon-db:/var/lib/postgresql/data

volumes:
  tposeidon-db:
```
3. 해당 폴더에서 다음 명령어를 실행하세요.

```
docker compose up -d
```
설정에서 관리자 로그인 아이디는 `admin` ```postgres```이고 비밀번호는 파일에 적어둔 비밀번호입니다. 컨테이너는 이 PC에서만 접근할 수 있습니다. Docker에서도 백업이 가능합니다. 자세한 내용은 ['업데이트 및 백업'을](https://github.com/DeltaForceT/tPoseidon/wiki/Updating-and-backups) 참조하세요 .

### 세 가지를 적어보세요
설치 과정에서 다음 정보를 요청합니다.

* 호스트(일반적으로 localhost)
* 항구(일반적으로 5432),
* 관리자 로그인 아이디와 비밀번호(일반적 postgres으로 사용자가 선택한 비밀번호)입니다.

설치 과정에서 관리자 로그인 정보는 한 번만 사용됩니다. 관리자 비밀번호는 저장되지 않습니다.

절대로 5432번 포트를 인터넷에 열어두지 마세요. 플레이어에게는 그 포트가 필요하지 않습니다.

## 2단계. tPoseidon을 다운로드하세요.
릴리스 페이지를 열어보세요: https://github.com/DeltaForceT/tPoseidon/releases

파일 | 용으로
-- | --
tposeidon-setup-<version>-win-x64.exe | 윈도우. 설치 프로그램, 그리고 가장 쉬운 방법.
tposeidon-<version>-win-x64.zip | 윈도우. 일반 폴더와 동일한 프로그램입니다.
tposeidon-<version>-linux-x64.tar.gz | 리눅스
tposeidon-launcher-<version>-win-x64.zip | 친구들은 서버가 필요하지 않습니다. [플레이 및 런처를](https://github.com/DeltaForceT/tPoseidon/wiki/Playing-and-the-launcher) 참조하세요 .

### 설치 프로그램

1. 실행하세요 tposeidon-setup-<version>-win-x64.exe. 관리자 권한이 필요하지 않습니다.
2. Windows에서 설치 프로그램에 유료 인증서가 없기 때문에 PC가 보호되었다는 파란색 창이 나타날 수 있습니다. ' 자세히 보기'를 클릭한 다음 '그래도 실행'을 클릭하세요 .
3. 언어와 폴더를 선택하세요.
4. 서버 설정 창이 자동으로 열립니다. 3단계로 진행하세요.

이 프로그램은 바로가기 아이콘을 추가하며, Windows에 설치된 앱 목록에서 제거할 수 있습니다. 설정과 백업은 삭제 옵션을 선택하지 않는 한 그대로 유지됩니다. 데이터베이스와 게임 클라이언트는 절대 변경되지 않습니다.

### zip
예를 들어 쓰기 가능한 폴더에 압축을 푸세요 C:\tPoseidon. 그런 다음 실행하세요 tposeidon-panel.cmd. 처음 실행하면 설치 프로그램이 자동으로 열립니다.

### 리눅스
압축을 풀고 .tar.gz홈 폴더에 터미널을 열어 다음 명령어를 실행하세요 ./tposeidon setup. 이 페이지에서 ./tposeidon다음 부분을 읽어보세요 tposeidon.

## 3단계. 설치 프로그램을 실행합니다.
**약 5분 정도 소요됩니다. '다음'** 과 **'이전' 버튼을** 사용하여 페이지를 넘기세요 .

페이지 | 해야 할 일
-- | --
환영합니다 | **시작하기를** 누르세요 .
게임 클라이언트 | **찾아보기...를** 누르 거나 폴더 경로를 붙여넣은 다음 **폴더 검사를** 누르세요 . 검사 결과에 누락된 항목이 나열됩니다. 복구 가능한 항목을 복구하려면 **수정을 누르세요.** [클라이언트 검사를](https://github.com/DeltaForceT/tPoseidon/wiki/Client-check) 참조하세요 .
누가 플레이할까요? | **'이 컴퓨터에서만 ', '내 네트워크의 친구'** 또는 **'인터넷상의 모든 사람'** 중에서 선택하세요 . 마지막 두 옵션을 선택할 경우 주소를 직접 입력하세요. ['플레이어 선택'을](https://github.com/DeltaForceT/tPoseidon/wiki/Choosing-who-plays) 참조하세요 .
데이터베이스 | 호스트, 포트, 데이터베이스 이름, 관리자 로그인 및 관리자 암호를 입력하십시오. **연결 테스트를** 누르십시오 .
포트 | 기본 설정을 유지하세요. 다른 프로그램에서 이미 사용 중인 포트 번호인 경우에만 변경하세요.
게임 계정 | 계정 이름과 비밀번호를 두 번 입력하세요. Play에 로그인할 계정을 선택하세요.
서버 요금 | 경험치, 기술머신, 갈더, 아이템 드롭. 1은 오리지널 게임입니다.
아이템 샵 현금 | **무료** : 모든 것이 무료입니다. **잔액** : 각 계정에 현금이 충전되어 있으며, 필요에 따라 인출할 수 있습니다. **사용 불가** : 상점을 둘러볼 수는 있지만 이용할 수는 없습니다.
길드 코인 | 길드가 길드 게임에서 승리할 때마다 획득하는 코인입니다. 기본값은 100입니다.
캐릭터 슬롯 | 각 계정당 최대 1~8개의 문자를 사용할 수 있으며, 기본값은 4개입니다.
서버 준비 중 | 설치 과정에서 게임 데이터와 데이터베이스가 생성됩니다. 설치가 실패하면 **' 다시 시도'**를 누르세요 .
모든 설정이 완료되었습니다 | 체크박스를 선택한 상태로 **완료를** 누르세요 . 서버가 시작되고 제어판이 열립니다.

설치 프로그램이 설정을 ```tposeidon.json```tPoseidon 폴더에 저장합니다. 이 파일에는 데이터베이스 암호가 저장되므로 절대 공개하지 마십시오. PostgreSQL 관리자 암호는 한 번만 사용되며 저장되지 않습니다.

### 명령줄 설정
Linux 환경이나 화면이 없는 서버에서 사용하시거나, 또는 원하시는 경우 다음 명령어를 실행하세요. tPoseidon 폴더에서 터미널을 열고 다음 명령어를 실행하세요.
```
tposeidon setup
```
PowerShell을 사용하는 경우, 다음 명령어를 입력하세요 . 요율을 제외하고는 동일한 질문이 나옵니다. 요율은 1x부터 시작하며, **설정** > **규칙**.```\tposeidon setup``` 패널에서 변경할 수 있습니다 .

질문을 건너뛸 수 있는 옵션을 추가할 수 있습니다. 모든 옵션은 선택 사항입니다. 예시:
```
tposeidon setup --client "D:\Games\Trickster" --audience lan --public-ip 192.168.1.20
```
옵션 | 의미
-- | --
```--111client <folder>``` | 게임 클라이언트 폴더
```--audience local\|lan\|internet``` | 누가 연결합니까?
```--public-ip <address>``` | 주소 플레이어가 연결됩니다
```--db-host <host>```, ```--db-port <port>```,```--db-name <name>``` | PostgreSQL 위치 및 데이터베이스 이름
```--db-admin-user <login>```,```--db-admin-password <secret>``` | 관리자 로그인, 데이터베이스 및 로그인 정보를 생성할 때 한 번 사용됩니다.
```--db-user <login>```,```--db-password <secret>``` | 이미 만들어둔 로그인 정보를 사용하세요.
```--admin-user <name>```,```--admin-password <secret>``` | 게임 계정
```--play-account <name>``` | Play 계정은 다음 계정으로 로그인합니다.
```--cash free\|balance\|disabled```,```--cash-start <amount>``` | 아이템 샵 현금
```--guild-coins <amount>``` | 길드 게임에서 승리할 때마다 길드 코인을 획득합니다.
```--character-slots <1-8>``` | 각 계정이 가질 수 있는 캐릭터 수
```--home <folder>``` | tPoseidon 폴더에 있지 않다면,
```-y```,```--yes``` | 기본 설정을 그대로 사용하고 질문하지 마세요.

## 4단계. 서버를 시작합니다.
패널에서 상단 표시줄의 녹색 시작 아이콘을 누르세요. 명령줄에서는 다음과 같이 입력하세요.

```
tposeidon start
tposeidon status
```
```tposeidon status```현재 실행 중인 프로그램, 포트 및 로그 위치를 보여줍니다.

모든 작업을 중지하려면 중지 아이콘을 누르거나 실행을 클릭하세요 ```tposeidon stop```. PostgreSQL은 계속 실행됩니다.

## 5단계. 재생
패널에서 재생 버튼을 누르 거나 다음 명령을 실행하세요.

```
tposeidon play
```
이렇게 하면 클라이언트가 서버를 가리키도록 시작되고 Play 계정으로 로그인됩니다. 자세한 내용은 [Play 및 런처 페이지를](https://github.com/DeltaForceT/tPoseidon/wiki/Playing-and-the-launcher) 참조하세요 .

# PostgreSQL 연결 설정에 실패하는 경우

메시지 | 의미
-- | --
localhost:5432에 대한 답변이 없습니다. | PostgreSQL이 설치되어 있지 않거나 실행 중이 아니거나 다른 포트를 사용하고 있습니다. 서비스를 시작하거나 설치 프로그램에 올바른 포트를 지정하십시오.
비밀번호를 거부했습니다 | 해당 로그인에 사용된 비밀번호가 잘못되었습니다.
이 컴퓨터에서의 로그인 시도가 거부되었습니다. | PostgreSQL에서 이 PC의 암호 로그인을 허용하지 않습니다. 확인해 보세요 pg_hba.conf.
너무 오래되었습니다 | PostgreSQL 14 이상 버전을 설치하세요.

[문제 해결 및 FAQ](https://github.com/DeltaForceT/tPoseidon/wiki/Troubleshooting-and-FAQ) 에서 더 많은 해결 방법을 확인할 수 있습니다 .

# 나중에 설정을 변경하세요
설정에서 요청되는 모든 사항은 설정 패널에서 변경할 수 있습니다 . 설정 , 유지 관리 또는 를 통해 설정을 다시 실행할 수도 있습니다 ```tposeidon setup.```