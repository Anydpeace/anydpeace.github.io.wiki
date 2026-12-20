# 클라이언트 확인

클라이언트 검사는 게임 클라이언트 폴더를 스캔하여 서버와 실행(Play)에 필요한 항목을 알려줍니다. 알려진 해결 방법이 있는 항목은 복구할 수 있습니다. 모든 수정 작업은 백업을 남기며, 언제든 되돌릴 수 있습니다.

## 어디에서 실행하나요

- **설치 중.** 클라이언트 폴더를 선택한 직후 설치 프로그램이 폴더를 스캔합니다. 이 작업은 설치 마법사(**Game client** 페이지에서 **Check folder** 클릭) 및 `tposeidon setup`에서 실행됩니다.
- **패널에서 언제든지.** **Settings**, **Game client**를 엽니다.
- **명령줄에서 언제든지:**

```
tposeidon client check
tposeidon client check --client "D:\Games\Trickster"
```

`--client`를 생략하면 설정(setup)에서 지정한 클라이언트 폴더를 사용합니다.

## 스캔 검사 항목

| 검사 항목 | 확인 내용 |
| --- | --- |
| Client program | 폴더 내에 `Trickster.bin` 또는 `Trickster.exe`가 있는지, 그리고 tPoseidon이 인식하는 KR 2014 빌드(2014.01.28 KR 클라이언트)인지 확인합니다. |
| Language files | 클라이언트 언어 모드에 맞는 libconfig, index 및 폰트 세트입니다. Translating your client 문서를 참고하세요. |
| Charts | `data/gulim14.fnt2` 및 `data/gulim13.fnt2` 파일입니다. 게임 서버는 이 파일들에서 레벨 및 스탯 차트를 읽어옵니다. |
| Map folder | `data/map` 폴더의 존재 여부입니다. 서버는 이를 기반으로 월드를 구축합니다. |
| Address | 클라이언트 내부의 서버 주소입니다. KR 2014 클라이언트는 항상 로비 포트 9980으로 연결하므로, 로비 포트도 반드시 9980이어야 합니다. |
| Client settings | Windows 레지스트리의 클라이언트 설정을 읽기 전용으로 확인합니다. `Use3DEffect`가 `0`이면 워프 및 포탈 이펙트가 표시되지 않으므로 경고를 띄웁니다. 런처의 **Options**에서 켜세요. |
| Client running | 이 폴더에서 클라이언트가 실행 중인지 경고합니다. 수정 작업을 하기 전에 클라이언트를 종료하세요. |
| World data | 모든 포탈이 도착 지점이 있는 맵으로 연결되는지 확인합니다. 모든 NPC, 상점 및 스킬 상점 지점이 해당 맵에 존재하는지 확인합니다. 몬스터 리전이 해당 맵에 존재하는지 확인합니다. 모든 맵 파일에 대응하는 맵 테이블 행이 있는지, 그리고 그 반대의 경우도 확인합니다. 발견된 사항은 맵별로 나열됩니다. |

## 결과 읽는 방법

명령줄에서는 각 줄이 다음 표시로 시작합니다:

| 표시 | 의미 |
| --- | --- |
| `[ok]` | 정상입니다. |
| `[note]` | 정보입니다. 별도로 할 일은 없습니다. |
| `[warning]` | 확인해 볼 만합니다. 서버는 여전히 작동할 수 있습니다. |
| `[problem]` | 무언가 누락되었거나 잘못되었습니다. |

마지막에는 요약과 함께 "Fix available" 줄 목록이 표시됩니다. 진행을 막는 문제가 있는 경우 명령어는 오류 코드와 함께 종료됩니다.

패널에서는 발견된 사항들이 그룹화됩니다. 복구 방법이 있는 항목에는 각각의 **Fix** 버튼이 있습니다.

## 복구 항목 (The fixes)

| 복구 이름 | 수행 작업 | 백업 |
| --- | --- | --- |
| `address-patch` | `Trickster.bin`에 주소를 기록하여 클라이언트가 이 서버를 가리키도록 합니다. 실행(Play) 시에도 이 작업이 자동으로 수행됩니다. | `Trickster.bin.tposeidon-original` |
| `libconfig-files` | 다른 언어 세트의 복사본으로 누락된 libconfig, index 및 폰트 파일을 생성합니다. | 복원(Restore) 시 생성했던 파일들을 삭제합니다. |
| `shadow-sanctuary-rows` | Shadow Sanctuary 및 Harcon Sanctuary 맵에 필요한 맵 행(22개 행)을 클라이언트의 게임 데이터에 추가합니다. | `.dat` 및 `.idx` 파일의 `.tposeidon-original` 복사본 |
| `referenced-map-rows` | 클라이언트 데이터가 가리키고 있지만 정의되어 있지 않은 맵 행을 추가합니다. | `.dat` 및 `.idx` 파일의 `.tposeidon-original` 복사본 |
| `map-points` | 맵 파일의 복사본에 누락된 맵 지점(map points)을 추가합니다. 알려진 올바른 값이 없는 항목은 사유와 함께 보고만 됩니다. | 원본 맵 파일은 이름 뒤에 `.tposeidon-original`이 붙은 채로 유지됩니다. |

이미 해당 행이 있는 클라이언트는 건드리지 않습니다. 클라이언트가 실행 중일 때는 아무것도 변경되지 않습니다. 게임 데이터가 변경된 후 서버는 월드 데이터를 한 번 다시 빌드합니다.

### 복구 적용하기

패널에서 결과 상단의 **Fix**를 눌러 제공되는 모든 복구를 적용합니다. 또는 개별 항목의 **Fix** 버튼을 누릅니다.

명령줄에서는 다음과 같이 실행합니다:

```
tposeidon client fix
tposeidon client fix --only address-patch
```

`--only`에는 표에 있는 복구 이름을 입력합니다.

### 원본 복원하기

스캔이 변경한 내용을 되돌리려면:

- 패널에서 **Restore originals**를 누릅니다.
- 명령줄에서는 다음과 같이 실행합니다:

```
tposeidon client fix --restore
tposeidon client fix --restore --only map-points
```

스캔은 자신이 만든 파일들을 클라이언트 폴더의 `tposeidon-client-fixes.json`에 기록해 둡니다. 해당 파일이 손상된 경우 삭제하라는 메시지가 표시됩니다. 이 파일은 스캔이 생성한 파일 목록만 기억합니다.

**사용자 직접 제작 콘텐츠.** 실행(Play)을 누르면 직접 만든 콘텐츠 팩과 이벤트도 본인의 클라이언트에 추가됩니다. **Settings**, **Maintenance**에 원본 게임 데이터를 되돌리는 버튼이 있습니다. Making your own content 문서를 참고하세요.

## 공유 클라이언트 팩

일부 클라이언트 폴더는 다른 도구에 의해 다시 작성되었을 수 있습니다. 예를 들어, 게임 데이터 테이블 줄의 큰따옴표와 공백이 다를 수 있습니다. 검사는 이러한 경우를 처리합니다. 이미 존재하는 맵 행을 누락된 것으로 보고하지 않으며, 복구 시 실제로 누락된 항목만 추가합니다.

저는 클라이언트 폴더를 제공하지 않으며 링크도 걸지 않습니다. 모든 플레이어는 각자의 KR 2014 클라이언트를 사용합니다.

## 절대 하지 않는 작업

- 아무것도 다운로드하지 않습니다.
- Windows 레지스트리에 아무것도 쓰지 않습니다. 읽기만 합니다.
- 클라이언트가 실행 중일 때는 파일을 변경하지 않습니다.
- 원본을 옆에 보관하지 않고 파일을 덮어쓰지 않습니다. 복원 시 삭제하는 유일한 파일은 스캔 자체가 만든 파일입니다.
- tPoseidon에는 게임 파일이 포함되어 있지 않습니다. 추가되는 행들은 tPoseidon에 내장된 값입니다.

## 복구가 실패하는 경우

| 메시지 | 대처 방법 |
| --- | --- |
| The game client is running from this folder | 게임 클라이언트를 종료한 후 다시 시도하세요. |
| Could not restore or update a file | Windows 계정에 클라이언트 폴더에 대한 쓰기 권한을 부여하세요. |
| A libconfig file is damaged | 수정되지 않은 순정 클라이언트를 사용하세요. |
| The packet key table could not be read | 수정되지 않은 순정 KR 2014 클라이언트를 사용하세요. |
| There is no Trickster.bin or Trickster.exe in this folder | 게임을 설치한 폴더를 선택하세요. |