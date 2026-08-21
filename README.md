# Text RPG Java

Java Swing으로 제작한 간단한 데스크톱 RPG 게임입니다.
캐릭터를 성장시키고 몬스터와 보스를 물리치며 최종 보스 클리어를 목표로 합니다.

## 게임 소개

- 캐릭터 이름을 정하고 스탯을 성장시킬 수 있습니다.
- 전투마다 랜덤한 일반 몬스터가 등장합니다.
- 레벨이 10의 배수가 되면 보스전이 시작됩니다.
- 몬스터를 처치하면 경험치를 얻고 레벨이 오릅니다.
- 전투 진행 상황은 `save.txt`에 자동 저장됩니다.

## 개발 환경

- Java 20
- Java Swing
- Eclipse

외부 라이브러리 없이 Java 표준 라이브러리만 사용했습니다.

## 실행 방법

### Eclipse

1. Eclipse에서 `Text_RPG_Java` 폴더를 프로젝트로 Import합니다.
2. `src/RPG_Game/Main_Main.java`를 엽니다.
3. `Run As > Java Application`을 실행합니다.

실행 클래스:

```text
RPG_Game.Main_Main
```

### 명령줄

프로젝트 루트에서 아래 명령을 실행합니다.

```bash
javac -encoding UTF-8 -d bin src/RPG_Game/*.java
java -cp bin RPG_Game.Main_Main
```

## 조작법

버튼을 클릭하거나 게임 창에 포커스를 둔 상태에서 키보드로 조작할 수 있습니다.

| 키 | 기능 |
| --- | --- |
| `S` | 게임 시작 |
| `A` | 공격 |
| `P` | 스탯 화면 |
| `G` | 다음 스테이지 |
| `H` | HP 증가 |
| `T` | 공격력 증가 |
| `D` | 방어력 증가 / 저장 데이터 삭제 |
| `C` | 명중률 증가 |
| `M` | 메인 메뉴 |
| `E` | 게임 종료 |

## 게임 진행

1. 메인 메뉴에서 게임을 시작하고 캐릭터 이름을 입력합니다.
2. 스탯 포인트를 사용해 HP, 공격력, 방어력, 명중률을 올립니다.
3. 일반 몬스터를 공격해 경험치를 획득합니다.
4. 레벨 10, 20, 30 ...에서 보스 몬스터와 전투합니다.
5. 최종 보스 `The Terminator`를 처치하면 게임이 끝납니다.

캐릭터가 사망하면 저장 데이터가 삭제되고 새 게임을 시작할 수 있습니다.

## 몬스터

### 일반 몬스터

- Slime
- Orc
- Skeleton
- Zombie

### 보스 몬스터

- The Big Slime
- The Demon
- The Shogun
- The Terminator

## 저장 데이터

게임을 진행하면 프로젝트 실행 위치에 `save.txt`가 생성됩니다.
다음 실행 시 저장된 캐릭터 정보를 불러옵니다.

새 게임을 시작하려면 메인 메뉴에서 `Delete Save`를 누르거나 `save.txt`를 직접 삭제하면 됩니다.

## 프로젝트 구조

```text
Text_RPG_Java/
├─ src/RPG_Game/       # Java 소스 코드
├─ bin/                # 컴파일 결과
├─ save.txt            # 저장 데이터
├─ RPG_GAME.jar        # JAR 파일
├─ .classpath          # Eclipse 클래스패스 설정
└─ .project            # Eclipse 프로젝트 설정
```

## 주요 클래스

| 클래스 | 설명 |
| --- | --- |
| `Main_Main` | 프로그램 시작점 |
| `Main` | 메인 메뉴 |
| `Naming` | 캐릭터 이름 입력 |
| `Player_Stat` | 캐릭터 스탯 관리 |
| `Battle_Field` | 일반 몬스터 전투 |
| `Boss_Battle_Field` | 보스 전투 |
| `Monster` | 몬스터 정보 |
| `Save` | 저장 데이터 관리 |
| `U_Die` | 캐릭터 사망 처리 |
