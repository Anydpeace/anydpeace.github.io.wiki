# 운영자(GM) 도구 안내

운영자(GM) 도구를 활용하면 플레이어 검색 및 이동, 아이템 지급, 강제 퇴장 및 제재, 몬스터 소환, 공지 전송, 이벤트 진행, 길드 관리 등의 작업을 수행할 수 있습니다.

사용 방식은 크게 세 가지로 나뉩니다.

1. 제어판의 **GM** 창 이용
2. 명령줄 인터페이스(CLI)에서 `tposeidon gm <명령어>` 실행
3. 게임 내 일반 채팅창에 `@`로 시작하는 명령어 입력

## 1단계: GM 캐릭터 생성 및 등록

기존 일반 캐릭터를 GM 권한으로 등록하여 사용하며, 계정당 하나의 캐릭터만 지정할 수 있습니다.

1. 게임에 접속해 원하는 이름(예: `Boss`)으로 캐릭터를 만듭니다.
2. 서버가 구동 중인 PC에서 아래 명령어를 입력합니다(서버를 종료하지 않아도 됩니다).

```bash
tposeidon gm register --character Boss
```

등록이 완료되면 해당 계정의 비밀번호로 서버 PC(`127.0.0.1`)에서 GM 접속이 가능해집니다. 외부 IP에서도 접속을 허용하려면 `--permit-ip` 옵션을 추가해 주소를 지정합니다.
```
tposeidon gm register --character Boss --permit-ip 192.168.1.20
```

등록된 GM 목록을 확인하거나 권한을 회수할 때는 `list` 또는 `unregister` 명령어를 사용합니다.
```
tposeidon gm list
tposeidon gm unregister --character Boss
```
제어판의 **Security** 메뉴 내 **GM accounts** 화면에서도 캐릭터명을 입력해 등록 및 해제를 처리할 수 있습니다.

## 2단계: 제어판 GM 창 활용하기

1. 서버를 시작하세요
2. 패널 상단 바에서 GM을 누르세요 .
3. GM을 연결하려면 메인 창 하단의 "GM: 연결되지 않음"을 클릭하거나, GM 연결이 필요한 페이지 하단의 해당 줄을 클릭하세요. GM 캐릭터 이름과 계정 비밀번호를 입력하세요. 최초 1회 인증 후 모든 탭에 유지되며, 모든 페이지에서 동일한 정보가 사용됩니다.

페이지 상단의 기능을 검색하면 모든 탭과 버튼을 찾을 수 있습니다 . 또는 를 입력 `kick`하고 Enter 키를 누르면 해당 위치로 이동합니다.`teach` `invisible`

**'플레이어'** 및 '**블록 및 페널티'** 탭에서는 상단에서 플레이어를 한 번만 선택합니다. 캐릭터 이름이나 계정 이름의 일부를 입력하고 '찾기 '를 눌러 원하는 플레이어를 선택하세요. 그러면 모든 탭에서 해당 플레이어를 확인할 수 있습니다.

페이지 | 당신이 할 수 있는 일
-- | --
플레이어 | 플레이어 검사기. 캐릭터를 선택하면 해당 캐릭터가 보유한 모든 것(인벤토리, 창고, 은행, 골드, 내 상점 현금 및 쿠폰)과 해당 플레이어의 모든 행동 내역을 별도의 섹션에서 확인할 수 있습니다. 자세한 내용은 [플레이어 검사기를](https://github.com/DeltaForceT/tPoseidon/wiki/Game-master-tools#the-player-inspector)를 참조하세요 .
블록 및 페널티 | 캐릭터를 몇 분 동안 차단하거나(일반, 채팅, 거래, 이동, 내 캠프, 상점, 채팅방), 계정에 일정 기간 동안 불이익을 줄 수 있습니다.
길드 | 길드원 이동, 메모 전송, 길드 차단 또는 해산, 길드 게임 개설 또는 종료 등의 기능을 이용할 수 있습니다.
생성 | 선택기에서 이름을 선택하여 몬스터와 NPC를 소환합니다. 몬스터를 제거합니다.
이벤트 | 경험치 이벤트와 능력치 이벤트를 계획하고, OX 퀴즈를 실행하고, 점프 업을 변경하세요.
공지사항 | 모든 사람에게 공지사항이나 확성기를 통해 알리세요.
지도 도구 | 게임 마스터가 활동하는 지도에 필요한 도구들, 예를 들어 음악 같은 것들 말입니다.
나의 GM | 게임에서 GM으로 로그인하고, 비행 형태, 빠른 속도, 불멸, 투명화 능력을 부여하세요.

패널에는 서버의 응답이 표시됩니다. 취소할 수 없는 작업을 수행하려면 먼저 확인을 요청받게 됩니다.

### 플레이어 인스펙터

플레이어 페이지는 특정 플레이어 한 명을 중심으로 구성되어 있습니다. 캐릭터 이름의 일부를 입력하고 **찾기 를 눌러 원하는 캐릭터를 선택하세요. 선택한 캐릭터는 게임에 참여** 중이거나 참여하지 않은 캐릭터일 수 있습니다. 페이지 상단에는 레벨, 계정, 골드, 은행 잔고, 내 상점 현금, 쿠폰 등 플레이어 정보가 표시됩니다. 그 아래에는 여러 섹션이 있으며, 각 섹션은 선택한 플레이어에 대한 정보를 제공합니다.

섹션 | 당신이 할 수 있는 일
-- | --
재고 | 아이콘, 이름, 개수가 표시된 가방을 확인하세요. 목록을 정렬하거나, 원하는 개수의 아이템을 제거하거나, 아이템을 가방, 금고, 시간 제한 아이템 또는 내 캠프에 기증할 수 있습니다.
창고 | 해당 캐릭터의 창고. 동일한 목록, 정렬, 제거 및 제공.
은행 | 원래와 마찬가지로 전체 계좌의 은행 계좌입니다. 동일한 목록을 정렬하고, 제거하고, 제공합니다.
돈 | 지갑과 은행에 갈더를 넣거나 빼고, 마이샵 캐시와 쿠폰도 넣거나 빼세요. 총액은 절대 0보다 작아지지 않습니다.
레벨 | 레벨과 TM 레벨을 설정하세요.
스킬 | 기술을 가르치세요
스킬 목록 | 캐릭터가 보유한 모든 스킬과 해당 레벨입니다. 스킬을 제거하거나(기술머신 포인트는 반환되지 않음) 더 높은 레벨로 설정할 수 있습니다.
장비 | 캐릭터가 착용하고 있는 아이템을 슬롯별로 확인할 수 있습니다. 아이템을 가방에 넣거나, 삭제하거나, 가방에서 아이템을 꺼내 착용하거나, 아이템 ID로 아이템을 생성하여 착용할 수 있습니다.
카드 | 가방 안에 카드, 스킬 카드, 스타 카드가 들어 있습니다. 개수를 줄이거나 (게임에 참여하지 않는 캐릭터의 경우) 정렬하세요.
가디언 편집 | 캐릭터 관리자: 레벨과 스킬 포인트를 변경하고, 룬 슬롯을 설정하거나 비우고, 스킬 카드를 추가, 변경 또는 제거할 수 있습니다.
하위 레벨 | 캐릭터 레벨을 낮추거나 TM 레벨을 낮추세요.
내 캠프 아이템 | 내 캠프 계정의 항목 수와 신규 및 기존 항목 수를 표시합니다. 항목을 삭제할 수 있습니다.
가디언 | 보호자를 지정하거나 해임하세요.
계정 | 회원 가입/탈퇴, 계정의 기타 특징, 새 비밀번호.
중재 | 메모를 보내고, 킥을 날려.
내 캠프와 가게 | 플레이어의 '내 캠프', 개인 상점 또는 채팅방을 닫으세요.
이동 | 플레이어를 지도상의 특정 위치나 캐릭터 옆으로 순간 이동시킨 후, 게임 마스터(GM)에게 데려오세요.


특정 선수에 대한 정보가 아닌 목록(선수 위치, 멤버, 계정 생성 등)은 상단의 **'목록 및 계정' 버튼을 클릭하면 확인할 수 있습니다.**

아이템을 제거하거나 가져갈 때는 항상 플레이어에게 먼저 묻고 서버 로그에 기록됩니다. 게임 중인 플레이어는 가방이나 골드의 변경 사항을 즉시 확인할 수 있습니다. 창고와 은행의 경우, 다음에 열 때 변경 사항이 반영되며, 오프라인 플레이어는 다음 로그인 시 모든 항목을 확인할 수 있습니다. 장비, 스킬, 카드, 가디언의 변경 사항은 게임 서버에서 즉시 클라이언트에 반영되고, 오프라인 플레이어의 경우 마스터를 통해 데이터베이스에 변경 사항이 기록됩니다. 레벨이나 턴 미터(TM) 레벨을 낮추면 해당 레벨만큼 자동 성장으로 얻은 능력치 포인트와 레벨당 4점의 보너스 포인트가 차감됩니다(TM 레벨은 레벨당 사용하지 않은 TM 포인트 1점이 차감됨). 게임 중인 플레이어는 즉시 로그아웃되므로 다음 로그인 시 클라이언트에 새로운 값이 반영됩니다. 이러한 기능은 원작 게임에는 없으므로 제가 직접 추가한 기능입니다.

할로윈, 크리스마스 및 기타 시즌 이벤트의 경우 **도구** > **이벤트**를 사용하세요 . [나만의 콘텐츠 만들기를](https://github.com/DeltaForceT/tPoseidon/wiki/Making-your-own-content) 참조하세요 .

**모든 명령어는 도움말** 패널의 GM 명령어 항목에도 나열 되어 **있습니다 . **


## 3단계: 인게임 GM 모드 활성화

GM 캐릭터로 게임에 로그인한 뒤 다음 중 한 가지 방법으로 GM 플래그를 켭니다.

* 제어판 **My GM** 탭에서 GM 로그인 실행
* 명령줄에서 `tposeidon gm game-flag on --gm Boss` 입력
* 게임 채팅창에 `@login <비밀번호>` 입력

GM 플래그를 누르면 GM 독수리 아이콘이 표시되고 @GM 명령어가 활성화됩니다. 플래그가 켜져 있는 동안에는 캐릭터의 직업 스킬이 GM 스킬로 대체됩니다. 플래그를 끄면 원래의 직업 스킬이 다시 적용됩니다.

독수리의 비행 형태를 사용하려면: `tposeidon gm fly on --gm Boss`먼저 GM 플래그를 설정하십시오.

## 명령줄(CLI) 도구 실행 방법

서버 PC의 터미널에서 아래와 같은 형식으로 실행합니다(서버가 켜져 있어야 합니다).

```bash
tposeidon gm <명령어> [인자] --gm <캐릭터명> [--password <비밀번호>]
tposeidon gm <command> [arguments] --gm <character> [--password <secret>] [--host <address>] [--port <number>]
```

* --gmGM 캐릭터로 등록되어 있어야 합니다. 필수 사항입니다.
* 비밀번호를 입력하지 않으면 계정 비밀번호를 입력하라는 메시지가 나타납니다.
* --host기본 설정 입니다 127.0.0.1. 도구 연결은 기본적으로 로컬 전용이므로 서버 PC에서 명령을 실행하십시오.
* 서버가 실행 중이어야 합니다. 명령어는 시스템 서버를 통해 GM 캐릭터로 로그인합니다.
* tposeidon gm --help전체 목록을 출력합니다.

예시:
```
tposeidon gm char-info Friend --gm Boss
tposeidon gm teleport-zone Friend 23 --gm Boss
tposeidon gm kick Friend "spamming" --gm Boss
tposeidon gm present Friend 1001 5 --gm Boss
tposeidon gm set-level Friend 50 --gm Boss
tposeidon gm super-notice 0 "Maintenance at 8" --gm Boss
tposeidon gm summon-monster 2001 3 23 --gm Boss
```

### 주요 도구 명령
따옴표 안의 단어는 `<>`필수입니다. 따옴표 안의 단어는 `[]`선택 사항입니다. 공백이 포함된 텍스트는 따옴표로 묶으세요.

#### 플레이어
명령 | 기능
-- | --
`char-info <name>` | 온라인 캐릭터의 계정, ID, 지역, 레벨 및 보유 금액을 보여줍니다.
`zone-counts` | 캐릭터가 있는 모든 지역과 각 지역의 캐릭터 수를 나열합니다.
`char-count <zoneId>` | 한 구역 내의 문자 수를 계산합니다.
`teleport-zone [who] <zoneId>` | 캐릭터(기본값: GM)를 1부터 999까지의 구역 중 하나로 보냅니다.
`teleport [who] <to>` | 온라인에 접속 중인 다른 캐릭터 옆으로 캐릭터를 보냅니다.
`kick <name> [reason]` | 온라인 캐릭터의 연결을 끊습니다. 연결 해제 사유가 표시되며, 플레이어는 사유를 먼저 확인한 후 클라이언트가 확인 메시지를 표시하면 연결이 끊어집니다(약 10초 소요). 해당 계정은 제재 대상으로 표시됩니다.
`account-block on\|off <name>` | 캐릭터 계정이 승인되었거나 정상 상태로 복구되었음을 표시합니다.
`memo <name> <text>` | 메모를 보냅니다
`set-level <name> <level>` | 온라인 캐릭터의 레벨을 1에서 400까지 올립니다. 400보다 낮은 레벨은 허용되지 않습니다.
`set-tm-level <name> <level>` | 온라인 캐릭터의 TM 레벨을 올립니다.
`learn-skill <name> <skillId> <level>` | 온라인 캐릭터에게 기술을 가르칩니다. 기술머신 포인트는 소모되지 않습니다.
`give-guardian <name> <guardian> <grade> <skillPoints> [skill=<skill>:<level> ...] [rune=<slot 1-5>:<rune>\|none ...]` | 캐릭터에게 부화한 것과 같은 새로운 수호자를 부여합니다. 수호자는 수호자 테이블의 유형 ID 또는 이름으로 지정되며, 등급은 0또는 plain, 또는 등급 테이블의 숫자나 제목(예: Legendary)입니다. 스킬 포인트는 0에서 255까지이며, skill=스킬 카드(ID 또는 이름) 하나를 레벨 1에서 10(최대 8개)까지 장착하고, rune=룬 스킬 ID 또는 이름으로 룬 스톤을 룬 슬롯 1에서 5까지 장착합니다( none를 입력하지 않으면 슬롯이 비워지고, 빈 슬롯에는 기본 룬이 장착됩니다). 수호자는 캐릭터의 수호자 슬롯 중 가장 먼저 비어 있는 슬롯에 장착되며, 슬롯이 가득 차면 명확한 메시지와 함께 거부됩니다. 온라인 플레이어는 즉시 확인할 수 있으며, 오프라인 캐릭터는 다음 로그인 시에 확인할 수 있습니다.
`remove-guardian <name> <slot>` | 캐릭터의 수호자 슬롯에서 해당 수호자와 그 스킬, 룬 스톤을 제거합니다. 슬롯은 수호자 창에 표시된 순서대로 1부터 시작합니다. 제거된 수호자가 슬롯에서 나간 경우, 다음 수호자가 그 자리를 차지하고, 마지막 수호자가 슬롯에서 나간 경우, 캐릭터는 각성 이전 상태로 돌아갑니다. 온라인 플레이어는 즉시 변경 사항을 확인할 수 있으며, 오프라인 플레이어는 다음 로그인 시 확인할 수 있습니다.
`present <name> <itemId> [count]` | 게임 내 캐릭터의 가방에 아이템을 넣습니다.
`present-box <name> <itemId> [count] [hours]` | 물품을 계산대에 넣습니다. 시간은 시간 제한이 있는 품목의 기간을 의미합니다.
`inspect-take-item <name> <bag\|warehouse\|bank> <itemUid> <count>` | 가방, 창고(캐릭터별) 또는 은행(계정별)에서 아이템 개수를 가져옵니다. 스택 개수만큼 가져오면 해당 아이템 전체를 가져갑니다. 게임 내 플레이어는 가방의 아이템 개수 변화를 즉시 확인할 수 있으며, 변경 사항은 로그에 기록됩니다.
`inspect-give-item <name> <bag\|warehouse\|bank> <itemId> <count>` | 가방, 창고 또는 은행에 물품 수량을 온라인 또는 오프라인으로 입력합니다. 이 정보는 기록됩니다.
`inspect-sort <name> <warehouse\|bank>` | 창고나 은행을 품목표 순서대로 정리합니다.
`profile-learn-skill <name> <skillId> <level>` | 기술을 가르치거나 레벨업합니다. 기술머신 포인트는 소모되지 않습니다. 해당 레벨 이상을 보유한 기술은 배울 수 없습니다. 이 과정은 기록됩니다.
`profile-forget-skill <name> <skillId>` | 스킬 하나를 빼앗습니다. TM 포인트는 되돌려지지 않습니다. 기록만 남습니다.
`profile-unequip <name> <itemUid>` | 낡은 물건을 벗어서 가방에 넣는다.
`profile-delete-worn <name> <itemUid>` | 착용한 아이템을 삭제합니다.
`profile-equip <name> <itemUid> <itemId> <slot>` | 가방의 수납 공간에 물건을 끼웁니다. 끼운 물건은 다시 가방 안으로 넣습니다.
`profile-give-worn <name> <itemId> <slot>` | 장비를 제작하여 착용합니다.
`profile-take-card <name> <itemUid> <itemId> <count>` | 가방에서 카드 아이템 하나를 꺼냅니다.
`profile-sort-cards <name> | 게임에 등장하지 않는 캐릭터의 카드 아이템을 아이템 번호 순으로 정렬합니다.
`profile-guardian-level <name> <guardianSlot> <level>` | 수호자의 레벨을 설정합니다(1-200); 슬롯은 1부터 시작합니다.
`profile-guardian-points <name> <guardianSlot> <points>` | 수호자의 스킬 포인트를 설정합니다(0~255).
`profile-guardian-rune <name> <guardianSlot> <runeSlot> <runeSkillId> <guardianType>` | 룬 슬롯(1-5)에 룬을 넣거나 룬 0으로 슬롯을 비웁니다.
`profile-guardian-skill <name> <guardianSlot> <skillId> <level>` | 수호자 스킬 카드를 레벨 1~10으로 설정하거나 레벨 0(최대 8)인 경우 제거합니다.
`profile-lower-level <name> <level>` | 캐릭터 레벨을 낮춥니다. 게임에서 플레이어가 로그아웃됩니다.
`profile-lower-tm-level <name> <tmLevel>` | 캐릭터의 TM 레벨을 낮춥니다. 게임에서 플레이어가 로그아웃됩니다.
`inspect-galders <name> <bag\|bank> <amount>` | 가방이나 계좌에서 갈더(양수)를 추가하거나(양수) 빼냅니다(음수). 총액은 절대 0보다 작아지지 않습니다. 거래 내역은 기록됩니다.

#### 당신이 만든 GM 캐릭터
명령 | 기능
-- | --
`game-flag on\|off` | 게임에서 GM 캐릭터로 로그인 또는 로그아웃합니다.
`fly on\|off` | GM 독수리의 비행 형태 또는 보행 형태.
`speed <1..4>` | 이동 속도
`immortal on\|off` | 불멸 모드
`invisible on\|off` | 투명 모드

#### 블록
명령 | 기능
-- | --
`block <type> <minutes> <name>` | 캐릭터를 차단합니다. 종류: 1 일반, 2 채팅, ​​3 거래, 5 이동, 6 내 캠프, 7 개인 상점, 8 채팅방.
`block-cause <name> <minutes> <cause>` | 원인이 있는 일반 블록입니다. 플레이어는 원인을 볼 수 있습니다.
`unblock <type> <name>` | 블록을 들어 올립니다
`block-list [type]` | 차단된 문자를 나열합니다

#### 공지사항
명령 | 기능
-- | --
`super-notice <colour> <text>` | 채팅방에 계신 모든 분들께 알립니다. 색상 0은 기본값입니다.
`megaphone-notice <header> <text>` | 확성기 막대에 다음과 같이 표시되어 있습니다 [header] text.

#### 몬스터, NPC, 그리고 지도
명령 | 기능
-- | --
`summon-monster <monsterType> [count] [mapId]` | 2000부터 3434 타입의 몬스터를 소환합니다.
`spawn-monsters <monsterType> <count> <radius> [mapId [x y]]` | 원형 범위 내에 몬스터를 소환합니다.
`remove-my-monsters` | 이 GM이 소환한 몬스터들을 제거합니다.
`remove-monsters` | 게임 마스터의 지도에 있는 모든 몬스터를 제거합니다.
`summon-npc <npcType> [line ...]` | NPC를 GM의 자리에 배치합니다.
`set-music <fileName>` | 게임 마스터의 지도에 있는 모든 사람에게 음악 파일을 재생합니다.
`ox-question <text>, ox-answer <0..255>,ox-give-item <itemId> <count>` | OX 퀴즈를 실행하세요.

#### 플레이어 상점, 캠프 및 채팅방
명령 | 기능
-- | --
`guild-info <guild>` | ID, 이름, 마스터, 생성일 및 온라인 회원을 표시합니다.
`guild-teleport-zone <guild> <zoneId>` | 온라인 상태인 모든 회원을 특정 구역으로 보냅니다.
`guild-teleport <guild> <character>` | 온라인 상태인 모든 멤버를 캐릭터 옆으로 보냅니다.
`guild-memo <guild> <text>, guild-memo-grade <grade> <guild> <text>,guild-memo-all <text>` | 사범에게 보내는 메모, 승급 전 제자들에게 보내는 메모, 또는 모든 사범에게 보내는 메모.
`guild-block <type> <minutes> <guild> [reason]` | 온라인 상태인 모든 사용자를 차단합니다.
`guild-dissolve <guild>` | 길드를 해산합니다
`guild-games [on\|off\|0..255]` | 길드가 길드 게임방을 만들고 참여할 수 있도록 허용하는 플래그를 표시하거나 설정합니다.

#### 이벤트
`2026-10-24T20:00`시간은 (현지 시간) 또는 유닉스 초 형식으로 표시됩니다 .
명령 | 기능
-- | --
`exp-reserve <exp%> <tm%> <start> <end>` | EXP 이벤트를 계획합니다.
`exp-list,exp-delete <exp%> <tm%> <start> <end>` | EXP 이벤트를 표시하거나 삭제합니다.
`exp-now <exp%> <tm%>` | 다음 변경 전까지 추가 경험치를 설정합니다. 0 0을 끕니다.
`exp-get` | 어떤 exp-now세트인지 보여줍니다.
`ability-reserve <stat> <percent> <start> <end>` | 능력치에 대한 능력 이벤트를 계획합니다( ap, ac, dx, mp, ma, md, wt, da, lk, hp, dp, hv).
`ability-list,ability-delete <stat> <percent> <start> <end>` | 능력 이벤트를 표시하거나 삭제합니다.

예시: 2시간 동안 경험치 두 배 획득.
```
tposeidon gm exp-reserve 100 0 2026-10-24T20:00 2026-10-24T22:00 --gm Boss
```

## 데이터베이스 직접 변경 명령어
PostgreSQL이 실행 중이라면 게임 서버가 정지된 상태에서도 GM 로그인 없이 사용할 수 있는 관리자 명령어입니다.

명령 | 기능
-- | --
`tposeidon gm register --character <name> [--permit-ip <address>]` | 게임 마스터 캐릭터를 만듭니다.
`tposeidon gm unregister --character <name>` | GM을 제거합니다
`tposeidon gm list` | GM 캐릭터 목록을 보여줍니다
`tposeidon gm member <account> on\|off` | 멤버십을 부여하거나 제거합니다(걷기, 달리기, 추격 속도 20% 증가, PC방 경험치 및 TM 획득률 증가). 다음 로그인 또는 지역 변경 시 적용됩니다.
`tposeidon gm member list` | 회원 계정을 나열합니다
`tposeidon gm penalty-kind <code> <name> [kind]` | 벌칙 종류를 추가하거나 이름을 변경합니다. 플레이어는 로비에서 해당 이름을 볼 수 있습니다.
`tposeidon gm penalty-time <code> <count> <hours>` | 특정 종류의 벌칙의 지속 시간을 설정합니다.
`tposeidon gm penalty <account> <code> ["note"]` | 계정의 로그인을 차단합니다.
`tposeidon gm penalty-release <account>` | 계정에 누적된 벌칙을 종료합니다.
`tposeidon gm penalty-list` | 벌칙 종류와 누적 벌칙 목록을 제공합니다.

#### 타 서버 소유자 명령:
명령 | 기능
-- | --
`tposeidon cash --account <name> [--grant <amount>]` | 아이템 상점의 현금을 표시하거나 변경합니다.
`tposeidon cash --account <name> --take <amount>` | 아이템 상점에서 현금을 차감합니다. 잔액은 절대 0 미만으로 떨어지지 않습니다.
`tposeidon camp --character <name> --give <camp item id> [--count <n>]` | 내 캠프 아이템을 계정의 새 아이템 목록에 추가합니다.
`tposeidon camp --character <name> --all-matching <text>` | 텍스트와 이름 또는 ID가 일치하는 모든 '내 캠프' 항목을 각각 한 번씩 추가합니다.
`tposeidon guild-depot --guild <name> [--tabs <0-10>]` | 길드가 보유한 창고 탭의 개수를 표시하거나 설정합니다.
`tposeidon guild-coins --guild <name> [--add <amount>]` | 길드의 코인을 표시하거나 추가합니다.

## 인게임 GM 채팅 명령어

한국 2014 클라이언트에는 별도 GM 전용 채팅창이 없으므로, 일반 채팅창에 `@`로 시작하는 명령어를 입력하면 서버가 이를 인식해 처리합니다(다른 플레이어에게는 보이지 않습니다).

먼저 `@login <비밀번호>`로 인증하거나 제어판에서 GM 플래그를 켜야 합니다.

명령 | 기능
-- | --
`@login <password>` | GM으로 로그인하세요.
`@logout` | GM 모드에서 로그아웃하세요.
`@teleportselftochr [who] <to>` | 자신을 보내거나, 또는 who다른 온라인 캐릭터 옆에 보내세요.
`@teleportchrtozone [who] <zoneId>` | 본인 또는 who를 특정 지역으로 보내세요.
`@kick <name> ["reason"]` | 문자를 연결 해제합니다
`@speed <1..4>` | 이동 속도. 1은 정상입니다.
`@immortal on\|off` | 불멸 모드
`@invisible on\|off` | 투명 모드
`@fly on\|off` | GM 독수리의 비행 또는 보행 형태.
`@learnskill <skillId> <level> [name]` | 자신 또는 온라인 캐릭터에게 기술을 가르쳐 보세요.
`@level <level> [name]` | 자신 또는 지정된 캐릭터의 레벨을 최대 400까지 올리세요.
`@tmlevel <level> [name]` | 본인의 TM 레벨 또는 지정된 캐릭터의 TM 레벨을 올리세요.
`@giveguardian <name> <guardian> <grade> <skillPoints> [skill=<skill>:<level>] [rune=<slot 1-5>:<rune>\|none]` | 캐릭터에게 갓 부화한 새끼처럼 생긴 새로운 수호자를 주세요 give-guardian. (앞의 표현과 동일합니다.)
`@removeguardian <name> <slot>` | 캐릭터 슬롯에서 수호자를 제거합니다(위와 동일한 문구 remove-guardian).
`@color on\|off` | GM 색상으로 채팅창을 표시하세요.
`@content reload` | 재시작 없이 콘텐츠 팩을 다시 로드하세요.
`@script reload` | 재시작 없이 스크립트를 다시 로드하세요.
`@memo <name> "text"` | 메모를 보내세요
`@rmvplayershop <name>, @rmvmycamp <name>,@rmvmychat <name>` | 플레이어의 상점, 내 캠프 또는 채팅방을 닫습니다.
`@supernotice [colour] "text"` | 채팅방에 계신 모든 분들께 알립니다.
`@block <name> <days> ["reason"]` | 일반적인 차단 기간은 며칠입니다. 0이면 차단이 해제되고, -1이면 15일 동안 차단됩니다.
`@chatblock, @moveblock,@tradeblock <name> <minutes>` | 채팅, 이동 또는 거래를 차단합니다. 0을 누르면 차단이 해제되고, -1을 누르면 15일 동안 차단됩니다.
`@blockmycamp, @blockmyshop,@blockmychat <name> <minutes>` | 내 캠프, 개인 상점 또는 채팅방을 차단하세요.
`@chatblocklist, @moveblocklist,@tradeblocklist` | 차단된 문자 목록입니다
`@summonmonster <monsterType> [count]` | 당신이 서 있는 그 자리에 몬스터를 소환하세요.
`@item <itemId> [count] [name]` | 자신의 가방이나, 이름이 지정된 캐릭터의 가방에 아이템을 넣으세요.
`@cashitem <itemId> [count] [hours] [name]` | 계산대에 물건을 넣어주세요.
`@campitem <campItemId> [count] [name]` | '내 캠프' 항목을 계정의 새 항목에 추가하세요.
`@member <name> on\|off` | 캐릭터 계정의 멤버십을 부여하거나 제거합니다.
`@commandhelp` | 고객 데이터의 도움말 항목을 출력하세요.

명령어를 이해하지 못하면 .을 입력하라는 메시지가 표시됩니다 `@commandhelp`.

## 스크립트 작성
맵 에디터를 사용하면 코드를 작성하지 않고도 NPC 대화와 퀘스트를 만들 수 있습니다 . [자세한 내용은 '나만의 콘텐츠 만들기'를](https://github.com/DeltaForceT/tPoseidon/wiki/Making-your-own-content) 참조하세요 . 일반 텍스트 스크립트 파일( )로 직접 작성할 수도 있습니다 `.tscript`. 명령어를 사용하면 파일을 확인하고 `tposeidon scripts check`, 다시 로드하고, 해당 폴더를 출력할 수 있습니다. 스크립트 언어에 대한 설명은 저장소 [(https://github.com/DeltaForceT/tPoseidon/tree/main/docs/scripting](https://github.com/DeltaForceT/tPoseidon/tree/main/docs/scripting) )에서 확인할 수 있습니다.`tposeidon scripts reloadtposeidon scripts folder`