<p align="center"><img src="assets/icon/AppIcon-256.png" width="112" alt="Edge Odyssey 아이콘: 돛단배를 탄 오디세우스"></p>

<h1 align="center">Edge Odyssey</h1>

<p align="center"><b>곁눈으로 보는 Mac 뽀모도로 타이머. 화면 가장자리의 가는 선이 진행을 보여 줍니다.</b><br>
집중 시간이 흐르는 동안 오디세우스가 Mac 화면 가장자리를 노 저어 가고, 오르고, 매달리고,
미끄러져 내려옵니다. Claude Code가 나를 부르면 가장자리가 은은하게 빛납니다.</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · 한국어
</p>

<p align="center">
  <a href="https://github.com/s3onghyun/edge-odyssey/releases/latest"><img src="https://img.shields.io/github/v/release/s3onghyun/edge-odyssey?style=flat-square" alt="최신 릴리스"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B%20·%20Apple%20silicon%20%26%20Intel-0a0a0c?style=flat-square" alt="macOS 13 이상, Apple silicon 및 Intel">
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-MIT-6e5aff?style=flat-square" alt="코드: MIT"></a>
  <img src="https://img.shields.io/badge/telemetry-none-2e8b57?style=flat-square" alt="텔레메트리 없음">
</p>

<p align="center"><img src="assets/screenshots/voyage.gif" width="720" alt="화면 전체의 얇은 가장자리가 청록색으로 차오르는 동안 오디세우스가 아래쪽을 노 저어 가고, 오른쪽을 오르고, 위쪽을 짚라인으로 건너고, 왼쪽을 미끄러져 이타카에 닿자 금빛 물결이 가장자리를 돕니다. 가운데 돋보기가 그를 따라갑니다"></p>
<p align="center"><sub>25분 한 바퀴를 75배속으로, 앱 자체 창만 녹화했습니다. 화면 전체와, 오디세우스를 따라가는 돋보기.</sub></p>

**설치** (macOS 13 이상, Apple silicon 또는 Intel): [Releases](https://github.com/s3onghyun/edge-odyssey/releases/latest)에서
ZIP을 받아 풀고 **Edge Odyssey**를 응용 프로그램 폴더로 옮기세요. Homebrew로 설치하려면 [Homebrew](#homebrew)를 보세요. Developer ID로 서명하고
Apple 공증을 받아서 다른 앱처럼 바로 열립니다([처음 실행](#처음-실행)).

- **가장자리 뽀모도로.** 집중 25분, 휴식 5분, 네 번째 휴식은 깁니다. 오디세우스의 위치가 곧
  지난 시간이고(일정한 속도로 가므로 반 바퀴면 절반이 지난 것), 지나온 길이 진행 막대입니다.
  시간이 다 되는 순간 정확히 집에 도착합니다.
- **변마다 그럴듯한 몸짓.** 바닥에서는 노 젓기, 오른쪽은 붙잡고 당기며 오르기(절벽, 올리브 나무,
  돛대), 위쪽은 매달려 흔들리거나 짚라인, 왼쪽은 폭포 미끄럼, 착지할 때는 찌그러짐. 모양만
  달라지고 속도는 같습니다. *Mode > Speed: Physical*을 고르면 오르막은 느리고 미끄럼은 빨라져서
  위치가 더는 시간을 뜻하지 않습니다.
- **오디세이아 에피소드.** 키클롭스, 아이올로스의 바람 자루, 키르케의 새끼 돼지, 카리브디스,
  아테나의 부엉이가 바퀴마다 다르게 찾아오고, 24권짜리 항해 일지를 채웁니다.
- **Claude Code 신호(선택).** 일하는 중엔 조용한 파란 테두리, 나를 기다리면 세이렌과 금빛
  한 번, 5시간 사용 한도에 가까우면 포세이돈의 폭풍.
- **집중 모드.** 시간을 한가운데서 보고 싶을 때: Control-Option-Command-F로 차분한 전체 화면을
  엽니다. 가운데에 타임 타이머 같은 원형 다이얼(스크롤하거나 끌거나 프리셋을 눌러 맞춤), 그 둘레에
  시간이 지나며 차오르는 트랙, 그 위를 세 배 크기의
  오디세우스가 항해합니다. 뒤에는 어둡게 누른 바다·해안·궤도에서 본 에게해·밤하늘 사진(퍼블릭 도메인, 또는 내 사진)이
  깔립니다. 보조 모니터나 세로 모니터에 잘 맞습니다.
- **뽀모도로, 타이머, 스톱워치.** 집중과 휴식을 오가는 세션 말고도, 원하는 길이의 일반
  타이머(1분부터 1시간까지 프리셋)와 스톱워치가 있습니다. 시간 위에서 스크롤하면 바뀝니다. 한 칸에
  1분, Shift는 5분, Option은 10초.
- **집중 기록.** 집중, 타이머, 스톱워치를 쓸 때마다 내 Mac에 기록합니다. 오늘 합계는 메뉴와 집중
  모드에("오늘 22리그 항해"), 7일·30일 막대 그래프와 하루 목표, CSV 내보내기는 기록 창에 있습니다.
- **방해하지 않음.** 2-4px 테두리, 클릭은 그대로 통과, 전체 화면 앱과 화면 공유·녹화 중에는
  숨고, Control-Option-Command-H로 언제든 숨깁니다.
- **스트림 모드 (선택).** 화면을 녹화하거나 방송하면서 시청자에게 항해를 보여 주고 싶을 때:
  *일반 › 스트림 모드*(메뉴나 설정)를 켜면 녹화·공유 화면에 가장자리와 집중 모드가 보이고, 화면
  캡처 중에도 숨지 않으며, 오른쪽 아래 모서리에 작은 세션 HUD가 뜹니다:
  `집중 · 18:32 · 2/4`(단계, 시간, 긴 휴식 주기 중 몇 번째 세션). *마지막 5분에만 표시*를 켜도 HUD는 세션 내내 보입니다. 기본은 꺼짐이고, 끄면 숨기기가
  전과 똑같이 돌아옵니다.
- **매끄럽고 가벼움.** 움직임은 모두 macOS 렌더 서버에서 돌고, 앱은 모서리와 상태 변화 때만
  깨어납니다(CPU 약 0.1%).

## 설치

Edge Odyssey는 Apple silicon 또는 Intel Mac의 macOS 13 이상에서 쓸 수 있습니다. [최신
릴리스](https://github.com/s3onghyun/edge-odyssey/releases/latest)에서
`Edge-Odyssey-<version>-arm64.zip`와 짝이 되는 `.sha256` 파일을 받으세요. Homebrew 호환성을 위해
파일명은 그대로지만, 안의 앱은 두 종류의 Mac에서 모두 작동하는 universal 빌드입니다.

설치하기 전에 내려받은 파일을 확인합니다.

```sh
cd ~/Downloads
shasum -a 256 -c Edge-Odyssey-<version>-arm64.zip.sha256
ditto -x -k "Edge-Odyssey-<version>-arm64.zip" .
mv "Edge Odyssey.app" /Applications/
```

### Homebrew

```sh
brew trust s3onghyun/tap        # 한 번만 (Homebrew 6.0 이상)
brew install --cask s3onghyun/tap/edge-odyssey
```

`brew upgrade --cask s3onghyun/tap/edge-odyssey`로 업데이트합니다.

Homebrew 6.0부터 Homebrew 공식이 아닌 tap은 trust해야 쓸 수 있습니다. 그 전에 설치했다면 한 번만
`brew trust s3onghyun/tap`을 실행하세요. 하지 않으면 `brew upgrade`는 이 앱을 말없이 건너뛰고,
`brew upgrade --cask edge-odyssey`는 "untrusted tap" 에러를 냅니다.

### 처음 실행

0.6.2부터 모든 릴리스는 Developer ID로 서명하고 Apple 공증(notarization)을 받아 티켓을 붙여(staple) 둡니다.
그래서 macOS가 **Edge Odyssey**를 처음부터 바로 엽니다. 오프라인에서도 되고 시스템 설정에 갈 일이
없습니다. 직접 확인하려면 `spctl -a -vv -t exec "/Applications/Edge Odyssey.app"`이
`source=Notarized Developer ID`를 출력하는지 보세요.

<details>
<summary>0.6.1 이하: 처음 실행할 때 한 번 허락</summary>

이 버전들은 ad-hoc 서명만 되어 있어서 macOS가 한 번 묻습니다.

1. 응용 프로그램 폴더에서 **Edge Odyssey**를 엽니다. macOS가 앱을 확인할 수 없다고 하면 **완료**를 누릅니다.
2. **시스템 설정 → 개인정보 보호 및 보안**을 열고 아래로 내려 Edge Odyssey 옆의 **그래도 열기**를
   누른 뒤 Touch ID나 암호로 확인합니다.
3. macOS 13-14에서는 대신 응용 프로그램 폴더에서 앱을 Control-클릭해 **열기**를 골라도 됩니다
   (macOS 15부터는 이 방법이 없습니다).

0.6.2 이상으로 업데이트하면 이 확인이 없어집니다.

</details>

코드를 먼저 보고 싶다면 직접 빌드하세요(아래).

### 소스에서 빌드

직접 빌드하려면 Xcode Command Line Tools(`xcode-select --install`)만 있으면 됩니다. Xcode
프로젝트는 없습니다.

```sh
git clone https://github.com/s3onghyun/edge-odyssey.git && cd edge-odyssey
./build.sh                                   # -> build/Edge Odyssey.app
cp -R "build/Edge Odyssey.app" /Applications/
open "/Applications/Edge Odyssey.app"
```

처음 실행하면 세 쪽짜리 환영 안내가 열립니다. 그다음부터는 메뉴 막대(점선 동그라미)에 있습니다.
시계가 도는 동안에는 작은 고리로 바뀌어 집중 중엔 차오르고, 마지막 5분엔 황동색이 되고, 휴식 중엔 줄어듭니다.

<p align="center"><img src="assets/screenshots/welcome.png" width="720" alt="환영 안내 1, 2쪽"></p>

## 메뉴

| 항목 | 하는 일 |
|---|---|
| 집중 시작 / 일시정지 / 재개 / 건너뛰기 / 정지 | 타이머. 메뉴 막대에 남은 시간을 초 단위로 표시(`12:50`). 그 위에서 스크롤하면 시간이 바뀜(아래). 집중이 끝난 뒤에는 *휴식 시작*, *5분 더*, *정지*(아래) |
| Timer | **Pomodoro**, **Countdown timer**, **Stopwatch** 중 선택(아래). 타이머 길이(1, 3, 5, 10, 15, 30, 60분 또는 직접 입력). 집중 15/25/45/50/90분 또는 직접 입력(1-240), 휴식 5/10/15분 또는 직접 입력(1-60), 2-6회마다 긴 휴식(15분), 시간이 다 됐을 때의 동작(아래). 선택 사항인 하루 세션 목표(없음, 4, 6, 8 또는 직접 입력 1-24)를 정할 수 있습니다. 완료한 집중은 메뉴/집중 모드 푸터에 `n/N`으로 표시되고, 현지 자정에 초기화되며 *오늘 횟수 초기화*로도 지울 수 있습니다. 목표를 달성하면 알림을 보내고 다음 집중 자동 시작을 멈춥니다. 바꾼 시간은 다음 세션부터 적용 |
| Focus mode | 어디서든 Control-Option-Command-F: 전체 화면 집중 모드(아래). 한 번 더 누르면 닫힘 |
| Focus mode on | 모니터가 둘 이상일 때 집중 모드를 열 모니터(기억됨) |
| Focus mode background | 끄기, 세션마다 다른 사진(기본), 사진 하나 고정, **내 폴더** 사용. 천천히 움직이기 켜기/끄기 |
| Mode | 오디세우스 항해(테두리 + 여행자) 또는 얇은 테두리만. Speed: Even(기본) 또는 Physical |
| Character | 오디세우스(기본) 또는 개발자 항해자: 헤드폰을 쓰고 노트북을 든 요즘 개발자가 작은 배를 타고 터미널 바다 위로 화면 가장자리를 돕니다. 키클롭스, 바람 자루 같은 오디세이아 에피소드는 오디세우스에게만 나옵니다 |
| Show on | 주 모니터, 모든 모니터(오디세우스는 작업 중인 모니터로 따라옴), 따라오기, 또는 이름으로 고른 모니터 |
| Border | 2, 3, 4px |
| Only show in the last 5 minutes | 집중의 마지막 5분 전까지 가장자리를 비워 둠(Claude Code 호출은 표시) |
| History… | 오늘의 집중, 하루 목표와 비교한 7일/30일 그래프, 최근 기록, CSV 내보내기, 지우기(아래). 메뉴 머리글 아래 줄에 오늘 합계 |
| Label this session… | 기록에 함께 남길 한 줄 메모(시작 전이면 다음 세션용) |
| Logbook… | 모은 오디세이아 24권 |
| Settings… (⌘,) | 이 메뉴의 모든 옵션을 묶어 둔 창(타이머, 시간이 다 되면, 화면 표시, 집중 모드, 일반). 창이 열려 있으니 여러 설정을 연달아 바꿀 수 있고, 바꾸는 즉시 적용됩니다 |
| General | **언어**(아래), Claude Code 신호, 게임·영상·SNS 앱이 앞에 있으면 졸기, **스트림 모드**(위), **브라우저 소스 오버레이 (OBS)**([아래](#obs-브라우저-소스)), 화면 공유 중 숨기기(스트림 모드 중에는 흐리게 꺼짐), 초 단위 카운트다운(끄면 `13m`처럼 분 단위), **하루 한 번 업데이트 확인**과 *지금 확인*(아래), **로그인 시 실행**(켜기 전까지 꺼짐), 환영 안내 |
| Hide now | 어디서든 Control-Option-Command-H |
| 의견 보내기… | 메뉴에서 의견을 보낼 수 있어요: 앱과 macOS 버전이 채워진 GitHub 이슈나 s3onghyun.hong@gmail.com으로 보내는 이메일 초안을 엽니다. 직접 제출하기 전에는 아무것도 전송되지 않아요 |

설정은 다시 실행해도 유지됩니다. 위 표의 항목 이름은 영어 화면 기준이고, 한국어를 고르면 메뉴도 한국어로 나옵니다.

### 언어

*설정 › 언어*에서 시스템(기본), English, 한국어, 日本語, 简体中文 중에 고릅니다. 고르는 즉시 메뉴, 열려
있는 창, 집중 모드, 알림이 그 언어로 바뀌고 다시 실행할 필요가 없습니다. *시스템*은 시스템 설정 › 일반 ›
언어 및 지역의 선호 언어를 위에서부터 보고 앱에 있는 첫 언어를 씁니다(`Français, 한국어`면 한국어).
번체 중국어에는 간체를 보여 주지 않고 다음 선호 언어로 넘어갑니다. *언어 및 지역 › 응용 프로그램*에서
앱별 언어로 고를 수도 있습니다. 날짜·요일·시간 길이도 고른 언어를 따릅니다(`2시간 15분`, `2時間15分`).

일본어와 중국어 문구는 AI의 도움을 받아 옮겼습니다. 고칠 곳을 알려 주시면 반영합니다. 모든 문구는
`L.t(en, ko, ja, zh)` 호출 하나이고, 번역이 빠졌거나 비었거나 다른 문자로 쓰였거나 영어 문구가 그대로
화면에 들어가면 `./test.sh`가 실패합니다.

### 업데이트

하루 한 번 GitHub에 최신 릴리스를 묻습니다. `api.github.com/repos/s3onghyun/edge-odyssey/releases/latest`에
HTTPS GET 한 번이고, 보내는 것은 `User-Agent: EdgeOdyssey/<버전>`, `Accept`, 고정된 `Accept-Language: en`뿐이며
쿠키와 캐시는 쓰지 않습니다. 확인이 실패하면 다음 날까지 기다립니다. 새 버전이 나오면 메뉴 맨 위에
**Edge Odyssey <버전>이 나왔어요: 릴리스 페이지…**와 **이 버전 건너뛰기**가 생기고, 그 버전에 대해 알림이 한 번
옵니다. 앱이 스스로 내려받거나 설치하지는 않습니다. 릴리스 페이지에서 새 ZIP을 받아 `.sha256`을 확인하고
[설치](#설치)처럼 앱을 바꾸세요. *설정 › 하루 한 번 업데이트 확인*으로 끄고, *지금 확인*으로 바로 물을 수 있습니다.

### 시간이 다 되면

- **집중이 끝날 때:** 오디세우스가 정확히 제시간에 왼쪽 아래 모서리로 돌아와 이타카에
  닿습니다(긴 휴식이면 칼립소의 섬). 월계수 금빛 파도가 가장자리를 두 바퀴 돌고 항구에서 물결과
  반짝임이 퍼집니다. 그 뒤 **테두리는 금색으로 남고, 메뉴 막대에는 금색 `⚓ 도착 +0:42`가 지난
  시간을 셉니다.** 배지를 클릭하면 무슨 일인지 한 줄 설명과 함께 큰 글씨로 *☕ 휴식 시작*(타이머가
  멈춰요, 집중 모드에서는 Space), *+5분 더 집중*(S), *끝내기*가 맨 위에 나옵니다. 처음 도착하면
  배지 아래에 같은 안내 말풍선이 한 번 뜹니다. 아무것도 고르지 않으면 3분 뒤 휴식이 자동으로
  시작되고(*Timer > 도착 후 확인이 없으면*: 1·3·5·10분 또는 계속 기다리기), 지난 시간은 60분을
  넘지 않습니다. 60분이 되면 타이머가 대기 상태로 돌아갑니다. macOS 알림은 "이타카! 집중 완료.
  5분 휴식을 시작하면 타이머가 멈춰요 (3분 뒤 자동 시작)."이고 **휴식 시작**, **+5분** 버튼이
  있습니다(기본 켜짐, 처음 한 번 권한을 묻습니다). 도착할 때 짧은 하프 소리가
  작게 납니다(*Timer > Sound*). 예전처럼 휴식을 바로 시작하려면 *Timer > 집중이 끝나면 휴식 자동
  시작*을 켜세요.
- 금색은 두 뜻을 나눠 씁니다. 닻이 붙은 월계수 금색(`#E8C35A`)은 *도착했다*, 더 따뜻한 금빛
  물결은 *Claude Code가 기다린다*입니다.
- **휴식이 끝날 때:** 테두리가 사라지고 "쉬는 시간 끝" 알림이 뜬 뒤, 다음 집중은 메뉴에서
  **직접 시작할 때까지 기다립니다.** 저절로 시작하려면 *Timer > Start the next focus after a
  break* 를 켜세요. 소리를 켜 두면 다시 출항하라는 낮은 하프 소리가 납니다.
- *Timer > Sound*: **Harp**(기본, 이 앱을 위해 만든 짧은 두 소절), **Glass**(macOS 시스템 소리),
  **Off** 중에서 고르고, 음량은 low(기본)/medium 입니다. 고르면 한 번 들려줍니다. 환영 안내에도
  같은 스위치와 *들어 보기* 버튼이 있습니다. 소리를 끄면 알림이 시스템 알림음을 대신 냅니다(소리는
  늘 한 번만).
- *Timer > 다이얼 소리*: 다이얼을 1분 움직일 때마다 코드로 만든 가벼운 기계음이 나고, 15·25·45·50분
  멈춤점에서는 조금 더 묵직하게 들립니다. 종료 소리와 같은 음량을 쓰며 기본으로 켜져 있고, 조용히
  바꾸고 싶다면 여기서 끌 수 있습니다.
- 알림은 시간 민감 알림이고 macOS 집중 모드/방해 금지를 따릅니다. 허용하지 않는 집중 모드에서는
  뜨지 않습니다.

### 타이머와 스톱워치

<p align="center"><img src="assets/screenshots/timer-background.gif" width="300" alt="어두운 노을 사진 위의 집중 모드: 타이머를 한 칸씩 12:00으로 올렸다가 6:40으로 줄이고, 금빛과 함께 시간이 끝날 때까지 돌린 모습"></p>
<p align="center"><sub>스크롤 휠처럼 한 칸씩 정한 타이머를 집중 모드에서 40배속으로, 노을 사진 위에서.</sub></p>

*Timer* 에서 메뉴 막대와 집중 모드의 시계가 무엇을 셀지 고릅니다.

- **Pomodoro**(기본): 집중 뒤에 휴식, 몇 번에 한 번은 긴 휴식.
- **Countdown timer**: 10초부터 24시간까지 원하는 길이로 한 번 세는 타이머. 프리셋, *Custom…*
  (`10`은 분, `1:30`, `1:15:00`) 또는 스크롤로 정합니다. 오디세우스는 그 시간 동안 한 바퀴를
  돕니다. 0:00이 되면 가장자리가 금빛으로 한 번 빛나고, 집중이 끝날 때와 같은 소리와 알림이 오고,
  이타카에서 잠깐 쉰 뒤 다음 타이머를 기다립니다. 휴식은 따라오지 않습니다.
- **Stopwatch**: 멈출 때까지 0:00부터 올라갑니다. 오디세우스는 한 시간에 가장자리를 한 바퀴
  돌고 다음 바퀴를 시작합니다. 줄어드는 시간이 없으니 지나온 길은 계속 청록색입니다.

모드를 바꾸면 돌고 있던 시계는 멈춥니다. **시간 바꾸기:** 메뉴 막대의 시간 위나 집중 모드
어디서든 스크롤하거나(마우스 휠, 트랙패드. 위로 늘고 아래로 줄어듦) 집중 모드에서 화살표 키를
누릅니다(위/오른쪽은 늘리기, 아래/왼쪽은 줄이기). 한 칸은 1분, **Shift**는 5분, **Option**은
10초입니다. 집중 모드에서는 다이얼을 따라 끌거나, 다이얼의 한 지점을 누르거나, 아래의 프리셋을
눌러도 됩니다. 아무것도 돌지 않을 때는 다음 세션의 길이를 정하고 기억합니다(뽀모도로 집중 길이는 분
단위). 돌고 있을 때는 그 세션의 남은 시간만 바꿉니다. 다이얼은 15, 25, 45, 50분에서 딸깍 멈춥니다.
휠은 거기서 두 칸 동안 머물고, 끌면 그 눈금에 붙고, Force Touch 트랙패드에서는 톡 하는 느낌이 납니다.

### 집중 모드

<p align="center">
  <img src="assets/screenshots/focus-mode.gif" width="270" alt="세로 창의 집중 모드: 큰 남은 시간, 차오르는 트랙을 따라 도는 오디세우스, 그리고 이타카">
  <img src="assets/screenshots/focus-mode.png" width="270" alt="세로 모니터 전체 화면의 집중 모드, 밝은 화면">
</p>
<p align="center"><sub>세로 창에서 40배속으로 한 바퀴, 그리고 세로 모니터 전체 화면.</sub></p>
<p align="center">
  <img src="assets/screenshots/dial.png" width="420" alt="25분에 맞춘 집중 모드 다이얼: 청록 쐐기와 처음 5분의 산호색, 15·25·45·50분의 금색 점, 돛배 손잡이, 아래의 프리셋 버튼">
  <img src="assets/screenshots/dial-dark.png" width="420" alt="어두운 화면에서 집중 중인 다이얼, 8:24 남음, 쐐기 전체가 산호색">
</p>
<p align="center"><sub>앱의 뷰를 화면 밖에서 그대로 렌더링한 다이얼.</sub></p>

*집중 모드*(Control-Option-Command-F 또는 메뉴)는 지난번에 쓴 모니터, 없으면 지금 작업 중인
모니터에 전체 화면으로 열립니다. 가운데는 60분 눈금의 다이얼이고 12시부터 시계 방향으로 읽습니다.
쐐기가 남은 시간입니다(바다 청록. 세션의 마지막 5분의 1은 황동색이라 끝이 다가오면 쐐기가 황동색이
되고, 휴식 중엔 슬레이트). 남은 시간 숫자는 가운데 원에 나옵니다. 쐐기 끝의 돛배를 잡고 돌리거나
눈금을 눌러 시간을 맞추고, 아무것도 돌지 않을 때는 다이얼 아래 프리셋을 고를 수 있습니다. 한 시간을
넘으면 눈금이 꽉 찹니다. 스톱워치는 큰 숫자 그대로입니다. VoiceOver는 다이얼을 조절 가능한
슬라이더로 읽습니다. 바깥 둘레의 트랙이 진행
막대입니다(청록, 끝 무렵엔 산호색, 휴식 중엔 연보라로 줄어듦). 세 배 크기의 오디세우스가 일정한
속도로 트랙을 돌기 때문에 반 바퀴가 곧 절반입니다. 에피소드와 이타카, 칼립소의 섬도 같은 크기로
나오고, Claude Code 신호(금빛 한 번, 세이렌, 폭풍)도 트랙에 그대로 보입니다.

- **키:** Space로 시작·일시정지·재개, S로 휴식으로 건너뛰기(휴식 중엔 휴식 끝), Esc로 나가기,
  화살표, 스크롤, 다이얼로 시간 바꾸기(위).
  포인터를 움직이면 시작/일시정지, 건너뛰기, 나가기 버튼이 나타납니다. 창이 앞에 있을 때 빈
  곳을 클릭해도 나갑니다.
- **어디에:** *Focus mode on* 에서 모니터를 고릅니다. 보통의 전체 화면 창이라 Spaces를 오가거나,
  전체 화면을 끄고 크기를 바꾸거나, 닫을 수 있습니다.
- 집중 모드가 열려 있는 동안 그 모니터의 가장자리 표시는 집중 모드가 대신합니다(다른 모니터의
  테두리는 그대로). 밝은/어두운 화면은 macOS를 따릅니다.
- **배경:** 항해 뒤로 거친 바다, 바위 해안, 궤도에서 본 에게해, 노을, 밤하늘 사진이 깔립니다. 시간이 잘 읽히도록 살짝
  흐리고 어둡게 했고, 천천히 움직입니다. *Focus mode background* 에서 끄거나, 한 장으로 고정하거나,
  JPEG·PNG·HEIC 사진이 든 **내 폴더**를 쓸 수 있습니다(내 Mac에서만 읽음). 앱에 들어 있는 사진 일곱 장은
  퍼블릭 도메인(NASA, NOAA, 미국 국립공원관리청 저작물)이고, 출처는
  [`assets/backgrounds/PROVENANCE.md`](assets/backgrounds/PROVENANCE.md)에 있습니다.
- 화면 공유·녹화 중(그리고 Control-Option-Command-H)에는 남은 시간, 트랙, 사진을 숨기고 빈 배경만
  보여 줍니다. 창 자체도 스크린샷과 녹화에서 빠집니다.

### 집중 기록

<p align="center"><img src="assets/screenshots/history.png" width="450" alt="기록 창: 오늘 22리그 항해, 집중 1시간 51분, 하루 목표 46%, 7일 막대 그래프와 최근 기록"></p>
<p align="center"><sub>기록 창(예시 데이터).</sub></p>

집중 세션, 타이머, 스톱워치가 끝날 때마다 기록합니다. 시작·끝 시각, 모드, 실제로 흐른 시간(일시정지
제외), 끝까지 갔는지, 그리고 선택으로 한 줄 메모(*Label this session…*)를 남깁니다. 첫 1분 안에
멈춘 것은 남기지 않고, 휴식은 기록하지 않습니다.

- **오늘:** 합계 시간, 세션 수, 가장 긴 한 번을 메뉴 머리글 아래와 집중 모드 아래쪽에 보여 줍니다.
  항해한 거리(노를 저어 한 시간에 12리그)와 하루 목표 달성률도 함께 나옵니다.
- **History…**(메뉴에서 Command-Y): 하루 목표(없음, 1-8시간, 기본 4시간)와 비교한 7일 또는 30일
  막대 그래프, 최근 기록, **Export CSV…**, **Clear History…**.
- 자정을 넘긴 기록은 실제 시각 비율대로 두 날에 나눠 셉니다. 날짜는 Mac의 시간대를 따릅니다.
- 이 Mac의 `~/.edge-odyssey/history.jsonl`(한 줄에 기록 하나)에만 저장하고, 어디로도 보내지 않습니다.
  지워도 항해 일지는 남습니다.

<p align="center"><img src="assets/screenshots/logbook.png" width="720" alt="찾은 책과 아직 미지의 책이 보이는 항해 일지 창"></p>

## Claude Code 신호

환영 안내(또는 Settings > Welcome guide)에서 **Copy hook snippet**을 누르면 작은 스크립트 두 개를
`~/.edge-odyssey/hooks/`에 넣고 설정 조각을 클립보드에 복사합니다. 그 조각은 직접
`~/.claude/settings.json`에 붙여 넣으세요. 이미 있는 `"hooks"`와는 합쳐야 합니다. Edge Odyssey는
그 파일을 절대 고치지 않습니다. 이미 `statusLine`을 쓰고 있다면 그대로 두고
`EDGE_ODYSSEY_STATUSLINE_NEXT`에 기존 명령을 넣으면 둘 다 동작합니다.

손으로 설치하고 싶다면 같은 파일이 [`hooks/`](hooks/)에 있습니다.

훅은 세션마다 `~/.edge-odyssey/sessions/`에 아주 작은 파일 하나(`working`, `waiting`, `limit`과
시각)를 쓰고, 상태 줄은 `~/.edge-odyssey/usage`를 씁니다. 앱은 폴더 변화를 감시합니다(폴링 없음).
아무것도 Mac 밖으로 나가지 않습니다.

| Claude Code 이벤트 | 가장자리 |
|---|---|
| UserPromptSubmit, PreToolUse, PostToolUse | 일하는 중: 조용한 파랑(타이머가 없을 때만) |
| Notification(권한, 대기, 질문, 입력 필요), Stop | 기다리는 중: 세이렌, 금빛 한 번 |
| StopFailure(rate_limit), 또는 5시간 사용량 85% 이상 | 한도 근접: 호박색, 포세이돈의 폭풍 |
| SessionEnd | 세션 제거 |

## OBS 브라우저 소스

화면 대신 카메라를 내보내는 방송에도 항해를 띄울 수 있습니다. **브라우저 소스 오버레이 (OBS)**
(*일반*, 메뉴나 설정. 기본은 꺼짐)를 켜면 앱이 `http://127.0.0.1:47213/overlay`에서 투명한 페이지를
보여 줍니다: 화면 가장자리를 따라가는 진행선, 오디세우스, 단계와 세션(`집중 · 18:32 · 2/4`)이 매초
실시간으로 바뀝니다.

1. OBS에서 **소스 › + › 브라우저**를 고르고 이름을 붙인 뒤 확인을 누릅니다.
2. **URL**: 주소를 붙여 넣습니다(설정의 *복사*, 또는 메뉴의 *오버레이 URL 복사*).
3. **너비** `1920`, **높이** `1080`(캔버스 크기). OBS 기본 **사용자 지정 CSS**
   (`background-color: rgba(0, 0, 0, 0)`)는 그대로 두면 배경이 투명하게 유지됩니다.
4. 확인. 세션이 돌아가는 동안 오버레이가 그려지고, 쉬고 있을 때는 비어 있습니다(아래 에이전트 실황은 예외). 앱을 다시 켜면
   소스가 알아서 다시 연결됩니다.

**에이전트 실황.** Claude Code 신호가 켜져 있으면 스트림 모드 HUD와 이 오버레이가 두 번째 칩으로
에이전트가 하는 일을 시청자에게 보여 줍니다: 작업 중에는 `⛵ Claude 노 젓는 중…`, 당신을 기다릴 때는
`🎶 세이렌: Claude가 당신을 불러요`, 한도 근처에서는 `⛈ 사용 한도에 가까워요`, 쉬고 있을 때는 아무것도
보이지 않습니다. 가장자리 신호와 함께 바뀌고(휴식 중에는 가장자리처럼 조용히 있음), 타이머가 돌지 않을
때도 보입니다. 보이는 것은 상태뿐이고 프로젝트는 보이지 않습니다: 저장소, 브랜치, 폴더, 세션, 프롬프트
모두 나오지 않습니다. Claude Code 신호를 끄면 실황도 사라집니다.

표시 언어는 앱 언어를 따릅니다. 포트(1024~49151)는 설정의 *포트…*에서 바꿉니다. 서버는 이 Mac
안에서만 동작합니다: 127.0.0.1에서만 받으므로 다른 기기는 열 수 없고, 타이머를 읽기만 하며(명령은 받지
않음), 오버레이를 끄면 닫힙니다.

## 개인정보

분석 도구도 텔레메트리도 없습니다. 네트워크는 하루 한 번의 업데이트 확인([업데이트](#업데이트))에만 쓰고,
이것도 끌 수 있습니다. [브라우저 소스 오버레이](#obs-브라우저-소스)를 켜면(기본은 꺼짐) 앱이 127.0.0.1에서
페이지를 보여 주는데, 이 Mac에서만 열 수 있습니다. 기본적으로 오버레이 창은 스크린샷과 화면 녹화에서 빠지고,
macOS 화면 캡처 표시등이 켜져 있는 동안(Zoom, Meet, QuickTime 등)에는 가장자리 전체(와 집중 모드의
내용)가 숨습니다. 캡처에 보이는 것은 **스트림 모드**를 켰을 때뿐입니다.
로컬 파일은 `~/.edge-odyssey/`(훅 상태, 항해 일지, 집중 기록)와 앱 환경설정(`app.edgeodyssey`)뿐입니다.

## 명령줄

```sh
APP="/Applications/Edge Odyssey.app/Contents/MacOS/EdgeOdyssey"
"$APP" --speed 75 --autostart     # 시연: 25분을 20초에
"$APP" --ctl start|pause|resume|stop|skip|logbook|welcome|hide|show|quit
"$APP" --ctl focus-mode:on|off|toggle   # 또는 focus-display:<모니터 이름>
"$APP" --ctl mode:pomodoro|timer|stopwatch
"$APP" --ctl timer:10|1:30|1:00:00       # 타이머 길이(타이머 모드로 바뀜)
"$APP" --ctl adjust:60|-300              # 스크롤과 같음: 더하거나 뺄 초
"$APP" --ctl history|label:<메모>|goal:<시간>|clear-history
"$APP" --ctl background:off|cycle|<파일 이름>   # 또는 background-folder:<경로>, drift:on|off
"$APP" --ctl language:auto|en|ko|ja|zh
"$APP" --ctl stream-mode:on|off
"$APP" --ctl browser-overlay:on|off     # 또는 overlay-port:47213
"$APP" --ctl update-check|updates:on|off|release-page|skip-update
```

플래그(이번 실행에만 적용, 저장 안 됨): `--display main|all|follow|<번호>|<이름>`,
`--style border|traveler`, `--pace even|physical`, `--thickness 2..4`, `--last5`, `--focus <분>`, `--rest <분>`,
`--mode pomodoro|timer|stopwatch`, `--timer <길이>`, `--background off|cycle|<파일 이름>`,
`--no-lotus`, `--char <id>`, `--state-dir <폴더>`, `--lang en|ko|ja|zh|auto`, `-v`(stderr에 로그). 시연·테스트용:
`--focus-mode`(실행하며 열기), `--focus-frame x,y,w,h`(전체 화면 대신 창), `--appearance dark|light`,
`--lang pseudo`(모든 문구를 40%쯤 늘리고 악센트를 붙여 잘림 확인), `--capture-visible`(스크린샷에 가장자리와 집중 모드 포함, 스트림 모드의 나머지는 빼고).

## 개발

```sh
./build.sh      # Command Line Tools의 swiftc로 앱 빌드
./test.sh       # Swift Testing: 정확한 시각, 다시 걸어도 튀지 않음, 스프라이트 박자, 집중 모드 배치, 타이머 모드와 시간 조절, 기록 합계, 모든 번역, 업데이트 알림 규칙
```

**기여하기.** [good first issue](https://github.com/s3onghyun/edge-odyssey/issues?q=is%3Aopen+label%3A%22good+first+issue%22)부터 시작해 보세요. 댓글로 맡겠다고 남기면
메인테이너가 담당자로 지정합니다. 번역 수정은 Mac이 없어도 됩니다(CI가 모든 PR을 macOS에서 빌드하고
테스트합니다). 준비, 규칙, CI가 확인하는 것은 [`CONTRIBUTING.md`](CONTRIBUTING.md)에 있습니다.

| 경로 | 라이선스 | 내용 |
|---|---|---|
| `Sources/` | MIT | 앱(AppKit, SwiftUI 창, Core Animation) |
| `Tests/`, `Package.swift`, `test.sh` | MIT | 움직임 수학 테스트 |
| `hooks/` | MIT | Claude Code 훅과 상태 줄 스크립트, 설정 조각 |
| `tools/` | MIT | 그림 생성기(`make_odysseus.py`, `make_icon.py`, `make_social.py`), 시트 빌더, `svg2png.swift` |
| `assets/` | 모든 권리 보유, 개인 사용 허락: [`assets/LICENSE`](assets/LICENSE) | 캐릭터, 아이콘, 스크린샷, 스케치, 소리 |
| `docs/` | `assets/`와 같음(캐릭터를 그림): [`assets/LICENSE`](assets/LICENSE) | 소셜 미리보기 카드, `tools/make_social.py`로 만듦. 앱 녹화는 `docs/media/` |
| `assets/backgrounds/` | 퍼블릭 도메인(미국 정부 저작물): [`PROVENANCE.md`](assets/backgrounds/PROVENANCE.md) | 집중 모드 사진 |

코드는 MIT([`LICENSE`](LICENSE))입니다: `Sources/`, `Tests/`, `tools/`, `hooks/`, `build.sh`,
`test.sh`, `Package.swift`. MIT 라이선스는 `assets/` 아래의 캐릭터 그림, 스프라이트와 다른 파일에는
적용되지 않으며, 그것들은 따로 라이선스가 있습니다([`assets/LICENSE`](assets/LICENSE)). 이 저장소를
직접 빌드해 쓰는 것은 괜찮지만, 그림을 재배포하거나 파생 캐릭터를 만들 수는 없습니다. 포크는 자기
그림으로 환영합니다. 그림을 만든 과정은 [`PROVENANCE.md`](PROVENANCE.md)에, 기여 방법은
[`CONTRIBUTING.md`](CONTRIBUTING.md)에 있습니다.

### 캐릭터 형식

캐릭터는 `.sprite` 텍스트 격자(픽셀 아트: 팔레트 + 프레임)이거나, `character.txt`와 SVG 프레임이
든 폴더(벡터)입니다. 앱이 찾는 애니메이션: `walk`(아래), `climb` / `climb-*`(오른쪽),
`cling` / `zip`(위), `slide`(왼쪽), `idle`, `sirens`, `storm`, `rest`, `ithaca`, `doze`, `ram`,
에피소드 소품 `ep-*`. 없는 것은 `walk`나 `idle`로 대신하므로 걷기 한 동작만으로도 새 캐릭터를
시작할 수 있습니다.
가장자리 애니메이션(`climb`, `cling`, `zip`, `slide`)이 하나도 없는 캐릭터는 모든 가장자리를
`walk`로 항해하고, 모서리에서는 배째로 방향을 바꿉니다. `ep-*` 소품이 없는 캐릭터에게는
오디세이아 에피소드가 나오지 않습니다. 개발자 항해자(`tools/make_dev_voyager.py`)가 둘 다 해당합니다.

바뀐 내용은 [`CHANGELOG.md`](CHANGELOG.md)에 있습니다.
