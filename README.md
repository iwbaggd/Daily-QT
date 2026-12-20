# 🙏 매일 묵상

교회 선생님 8분이 함께 쓰는 **매일 묵상 웹앱(PWA)** 입니다.
픽클(앱) 없이 **링크만** 열면 폰·컴퓨터 어디서나 쓸 수 있고, 홈 화면에 추가하면 앱처럼 열립니다.

- GitHub Pages: `https://iwbaggd.github.io/<저장소-이름>/` (저장소를 만든 뒤 이 폴더를 올리면 됩니다)
- 이 폴더(`projects/church-qt/`)가 곧 GitHub Pages 루트입니다. 빌드 없이 정적 파일만으로 동작합니다.

```
index.html          화면 + 스크립트 전부 (이 파일 하나로 모든 동작 — 오늘의 말씀 초기 데이터 포함)
manifest.json       앱 이름·색·아이콘 (display: standalone)
sw.js               껍데기 캐시 + 말씀 MP3 캐시 (오프라인에서도 열리고, 들었던 말씀은 다시 들림)
icons/              홈 화면 아이콘 (icon-180 · icon-192 · icon-512)
audio/2026-12-20.mp3  말씀 듣기 (핵심 1절, ko-KR-SunHiNeural)
audio/2026-12-21.mp3
```

## 쓰는 법

1. 휴대폰 브라우저(크롬·브레이브·삼성 인터넷)로 위 주소를 연다.
2. 처음 한 번 **본인 이름**을 고른다 — 선생님 8명(강신영·박정원·구지영·김영은·김은미·김정선·박정숙·최주은) 중에서.
   고른 이름은 그 기기에 기억되고, 오른쪽 위 이름 단추로 언제든 바꿀 수 있다. (명단은 고정, 앱에서 더하거나 지우지 않는다.)
3. 브라우저 메뉴에서 **홈 화면에 추가** → 앱처럼 전체 화면으로 열린다.
4. **말씀 카드를 톡 누르면** 오늘의 핵심 1절을 한국어 음성(미리 만든 MP3)으로 들려준다.
   다시 누르면 멈추고, 또 누르면 이어서 들린다. (안드로이드 브레이브 등에서도 무음 문제 없이 재생)
5. **오늘의 묵상** 두 가지를 모두 마치면 그 날짜에 ❤️ 하트가 찍힌다.
   - ① **소리 내어 3번 읽기** — 🎤 단추를 누르고 말씀을 소리 내어 읽는다. 한국어 음성 인식이
     말씀의 90% 이상을 들으면 1회 인정 (한 글자 오인식은 넘어감). 세 번 채우면 완료.
     다 읽은 뒤엔 단추를 한 번 더 눌러 확인해도 된다.
   - ② **1번 타자로 쓰기** — 입력창에 말씀을 한 번 그대로 써서 **확인**.
     띄어쓰기·문장부호가 달라도 괜찮고, 글자 닮은 정도 95% 이상이면 통과 (한두 글자 실수 허용).
     틀리면 어느 부분을 다시 봐야 하는지 알려 준다.
6. **오늘의 묵상 현황** — 이름 순서는 늘 같은 명단 순서 그대로, 이번 주(일~토) 하트 달력으로
   누가 오늘 함께 묵상했는지 따뜻하게 보여 준다. 점수·콤보·순위는 없다.
7. **묵상 나눔** — 말씀·미션 바로 아래 자유 공간. 쓰면 작성자 이름과 시각이 붙고 선생님들이 함께 본다.
   내 글은 **수정**·**삭제**(두 번 눌러 확인)할 수 있다.

## 오늘의 말씀은 어디서 오나

- 본문: 성서유니온 **매일성경 홈페이지 개역개정** (`http://su.or.kr/03bible/daily/qtView.do?qtType=QT1`)
- 그날 본문(예: 이사야 56:9-57:13)에서 **핵심 1절** 하나를 골라 올린다 (예: 사 57:13).
  선정 규칙은 `projects/church-qt-build/fetch_daily.py` 의 `KEY_HINTS` (약속·구원의 낱말 점수,
  결론 절 +2, 따라 읽고 쓰기 알맞은 길이). 필요하면 `--verse 13` 처럼 직접 지정할 수도 있다.
- 지금 들어 있는 말씀 (2026-12-20 실제 페이지에서 확인):
  - `2026-12-20` **제 길로 가는 사람들** — 이사야 56:9-57:13, 핵심 1절 **사 57:13**
    "네가 부르짖을 때에 네가 모은 우상들에게 너를 구원하게 하라 그것들은 다 바람에 날려 가겠고
    기운에 불려갈 것이로되 나를 의뢰하는 자는 땅을 차지하겠고 나의 거룩한 산을 기업으로 얻으리라"
    (찬송 새찬송가 322장)
  - `2026-12-21` **돋우고 돋우어 내주신 길** — 이사야 57:14-57:21, 핵심 1절 **사 57:15**
    "지극히 존귀하며 영원히 거하시며 거룩하다 이름하는 이가 이와 같이 말씀하시되 내가 높고 거룩한 곳에 있으며
    또한 통회하고 마음이 겸손한 자와 함께 있나니 이는 겸손한 자의 영을 소생시키며 통회하는 자의 마음을
    소생시키려 함이라" (찬송 새찬송가 519장)
- 오늘 날짜 말씀이 아직 없으면 가장 최근 말씀을 보여 주고 카드 위에 안내 띠를 띄운다.
- 말씀 MP3 는 `edge-tts` 의 `ko-KR-SunHiNeural` (속도 -5%) 로 미리 만들어 둔다.
  ("이사야 57장 13절. <본문>" 을 읽는다.)

### 매일 새벽 자동 갱신

`projects/church-qt-build/daily_update.py` 하나를 돌리면 된다 (스크랩 → 핵심 1절 → MP3 → 빌드 → 선택적으로 Firebase).

```bash
# 오늘(한국 시간) 말씀 받기 → MP3 → projects/church-qt 다시 빌드
python3 projects/church-qt-build/daily_update.py

# Firebase rooms/church-qt-2026/verses/<날짜> 에도 올리기 (배포 전에도 새 말씀이 보이게)
python3 projects/church-qt-build/daily_update.py --push

# cron 예 (매일 새벽 4시)
0 4 * * * cd /workspace && python3 projects/church-qt-build/daily_update.py --push >> /workspace/tmp/church-qt-daily.log 2>&1
```

그 뒤 `projects/church-qt/` 폴더를 `git add . && git commit -m "말씀 <날짜>" && git push` 하면
GitHub Pages 에 새 말씀·새 MP3 가 함께 올라간다.
(Firebase 에만 먼저 올라간 날은 본문은 바로 보이고, MP3 가 배포되기 전까지는 기기 음성으로 읽는다.)

## 지금 저장되는 곳 (Firebase Realtime Database)

기존 Firebase 프로젝트 `family-board-2026` 의 **`rooms/church-qt-2026`** 아래에만 저장한다.
(가족 보드 방은 건드리지 않는다.) 같은 방을 쓰는 기기끼리 실시간으로 맞춰진다.

| 컬렉션 | 키 | 내용 |
| --- | --- | --- |
| `verses` | `<YYYY-MM-DD>` | 그날 말씀 (title, passage, ref, text, hymn, audio …) |
| `progress` | `<YYYY-MM-DD>_<이름>` | 그날 그 선생님의 진행 (reads 0~3, typed, done, doneAt, updatedAt) |
| `shares` | `s…` | 묵상 나눔 (date, author, text, createdAt, updatedAt) |

- 읽기·쓰기 규칙은 `rooms/$room: .read true / .write true` (방 이름을 아는 사람은 읽고 쓸 수 있음).
- 이 저장소가 공개(public)이고 `index.html` 안에 방 이름이 들어 있으니, 비밀번호·연락처 같은
  민감한 정보는 묵상 나눔에 적지 않도록 알려 주세요.
- 인터넷이 끊기면 그동안 적은 내용은 기기에 쌓아 두었다가 다시 연결될 때 올린다.
- 상단 바의 점과 글씨: **함께 나누는 중**(연결됨) · **연결 중…** · **오프라인** · **저장 권한 없음** ·
  **이 기기 저장**(Firebase 설정이 비어 있을 때).

## 다시 만들기 (개발용)

이 폴더는 손으로 고치지 말고 `projects/church-qt-build` 에서 다시 만든다. 자세한 내용은
`projects/church-qt-build/README.md` 참고.

```bash
python3 projects/church-qt-build/make_icons.py                 # 홈 화면 아이콘
python3 projects/church-qt-build/fetch_daily.py --date 2026-12-21   # 말씀 받기 (핵심 1절 자동)
python3 projects/church-qt-build/make_audio.py                 # 말씀 MP3 (없거나 바뀐 것만)
python3 projects/church-qt-build/build.py                      # index.html · manifest.json · sw.js
python3 projects/church-qt-build/checks/verse_check.py         # 말씀 데이터·MP3 검사
python3 projects/church-qt-build/checks/data_check.py          # 계산·저장 계층 검사
LD_LIBRARY_PATH=/workspace/tmp/libs/usr/lib/x86_64-linux-gnu \
  python3 projects/church-qt-build/checks/ui_check.py          # 실제 브라우저 검사 (390px·1280px·PWA·Firebase 모의)
LD_LIBRARY_PATH=/workspace/tmp/libs/usr/lib/x86_64-linux-gnu \
  python3 projects/church-qt-build/checks/live_check.py        # 실제 Firebase 로 붙여 확인 (끝나면 검사 데이터 삭제)
```

## 참고

- 글꼴은 `Jua` · `Pretendard` · `NanumGothic` 을 이름으로만 지정합니다. 기기에 없으면 시스템 글꼴로 보입니다.
- 음성 인식(`SpeechRecognition`, `ko-KR`)은 안드로이드 크롬·브레이브·삼성 인터넷에서 잘 됩니다.
  지원하지 않는 브라우저(아이폰 사파리 일부 등)에서는 읽기 단추를 잠그고 안내 문구를 띄우며,
  말씀 듣기와 타자 쓰기는 그대로 쓸 수 있습니다.
- 말씀 듣기는 미리 만든 MP3(`<audio>`)라서 브라우저의 음성 합성(speechSynthesis)이 무음이 되는
  기기에서도 소리가 납니다.
