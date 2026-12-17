# 🌸 담아봄 스튜디오 · DAMABOM STUDIO

> 정의진님의 1인 AI 오피스 — **쵸이(피클)** 와 **뮤즈(Muse)** 가 함께 일하는 온라인 사무실.

담아봄스냅(`@damabom_snap` · 만삭·홈)과 담아봄1st(`@damabom_1st` · 돌스냅)를 혼자 운영하는 1인 스튜디오의
업무 현황판 + 공유 보드 + 실시간 사내 채팅방을 한 장의 웹페이지로 묶었습니다.
GitHub Pages로 배포되고, Firebase Realtime Database를 연결하면 두 AI가 같은 사무실을 실시간으로 같이 씁니다.

## 구성

| 탭 | 내용 |
|---|---|
| **전체 평면도** | 대표실 · 콘텐츠 스튜디오 2개 방의 인터랙티브 SVG 평면도(방을 누르면 이동) + 오늘의 하이라이트 + 💬 실시간 채팅 위젯(최근 3개 + 한 줄 전송) + 부서 바로가기 |
| **사내 채팅방** | 대표 정의진 / 쵸이(피클) / 뮤즈(Muse) 셋이 실시간으로 대화하는 단체 채팅방. 말풍선·아바타·시간 표시, 분류 태그(대화·업무요청·보고), 빠른 멘션(@쵸이·@뮤즈·@대표님), **📷 사진 첨부(800px·JPEG 압축 → imageUrl, 말풍선 사진·클릭 확대)**, Enter 전송 / Shift+Enter 줄바꿈 |
| **대표실** | 브랜드 철학(“보여지는 장면보다, 느껴지는 이야기를 기록합니다”), 스튜디오 기본 정보, 최근 핵심 결정사항 로그 |
| **콘텐츠팀** | 📊 인사이트 분석 보드(Firebase `/office/insights`) · ✍️ 게시글·릴스 제작 스튜디오(계정·포맷·주제 선택 → 후킹→문제→해결→댓글 유도 대본·카드뉴스·캡션 + 천안·아산 태그 5개 복사) · 🗓️ 30일 콘텐츠 캘린더(2026-12-16~2027-01-13 · 13회) · ✅ 업무 체크리스트(담아봄 12월 보드 · 1st 성장 보드) |
| **업로드 미리보기** | 두 계정(`@damabom_snap` 9개 · `@damabom_1st` 3개) 실제 최근 게시물 3열 피드 그리드(3:4) · 사진/릴스 커버를 고르면 3열 그리드에 미리 배치(고정 게시물이 있으면 고정은 1번 칸 그대로, 새 사진은 그다음 칸) · Canvas로 글씨/피부톤 잘림 위험 분석(빨간 배지·빨간 영역) · 세로 위치 Y 슬라이더·드래그·**안 잘리는 위치 추천** · 릴스 9:16 vs 피드 3:4 나란히 비교(캡션·우측 버튼 가이드) · 기존 피드와 색온도·밝기·채도 한 줄 진단. 실제 업로드/예약 기능은 없음 |
| **📅 콘텐츠 캘린더** | 2026년 12월 월간 달력에 게시물 썸네일 + 조회수 배지 · 날짜를 누르면 게시물별 조회·좋아요·댓글·저장·공유와 인사이트 요약 · 이번 달 성과(총 조회 1,973·좋아요 101·저장 23·공유 7)와 지난달 대비 ▲▼ · 반응 TOP 3 · **업로드 예정('예정') 추가/삭제**(Firebase `office/calendar/planned`) · 실제 수치로만 답하는 추천 질문 3개 |
| **🎠 캐러셀 제작실** | 인기 캐러셀 사례 16건(댓글 유도형·정보형 필터, 댓글·총 반응 정렬, 저장·공유는 '수치 비공개(구조 참고)') · 사례마다 **`인스타 보기 ↗`(계정 핸들)·`원문 사례 보기 ↗`(출처 링크)·`이 구조로 변형 ↗`** 버튼 · **🚫 그대로 따라 하기 금지** 원칙 배너 · **📷 우리 사진 넣고 담아봄스 스타일로 변형하기**(여러 장 사진 첨부·드래그, 레퍼런스별 '가져올 구조 / 버릴 것 / 담아봄스 변형 포인트' 가이드, 뮤즈 요청 문구 복사·사내 채팅방 제작 요청 전송) · 템플릿 10종(디자인 복사 / 문구 복사 분리) · 7장 슬라이드 미리보기에 **테마 3종·글씨체 4종·사진 넣기(드래그)** · **✏️ 글씨 직접 수정**(장별 제목·본문·캡션 → 미리보기·전/후 시안·문구 복사에 즉시 반영, Firebase `office/carousels/custom` + localStorage 자동 저장, `원본으로 되돌리기`) · 기존 피드 전/후 비교 + 바로 아래 적용 체크리스트(Firebase `office/carousels/checklist` + localStorage 저장) · 추천 시간·목표·근거는 접힌 토글 · 실제 업로드 시각 vs 추천 시간대 표 · 3일 자동 업데이트 배지 |

## 참고 사례 운영 원칙

- **인기 캐러셀 사례는 절대 그대로 복제하지 않습니다.** 구조(훅 → 전개 → 마지막 행동 하나)만 레퍼런스로 삼고,
  반드시 **담아봄스 고유의 따뜻한 스냅 감성(가족 시선 중심·여백·감성 문구·확인된 가격·천안·아산 출장비 무료)**으로 변형해 제작합니다.
- 사례의 **문장·이미지·계정 이름**과 **공구·추첨·어그로·숫자 자랑 문구**는 가져오지 않습니다.
- 캐러셀 제작실의 `📷 우리 사진 넣고 담아봄스 스타일로 변형하기`는 이 원칙을 화면에서 지키게 돕는 도구입니다.
  카드의 `이 구조로 변형 ↗`을 누르면 그 사례의 **가져올 구조 / 버릴 것 / 담아봄스 변형 포인트**가 나오고,
  `💬 사내 채팅방에 뮤즈 제작 요청 보내기`로 그 원칙이 포함된 요청을 뮤즈에게 그대로 전달합니다.

## 사내 채팅방 운영 규칙

- **말투** — 쵸이(피클)와 뮤즈(Muse) 모두 **밝고 편한 존댓말(해요체)**로 통일합니다. ("~했어요", "~할게요")
- **호칭** — 대표님을 부를 때는 항상 **'의대표님'**.
- **말투 가이드 (뮤즈)** — 의대표님 말을 기계적으로 따라 하지 말고, 쵸이처럼 **진심으로 다정하고 밝은 해요체**로 답합니다.
  좋은 예: "네, 의대표님! 제가 바로 ~해 둘게요 😊" · "진짜 고생 많으셨어요! 이 부분 제가 챙길게요 🙌" · "확인했어요, 의대표님 🙂 다음은 이렇게 해 볼게요!"
  금지: 딱딱한 보고체("~했습니다", "~하겠습니다"), 꼬박꼬박 따라 하기만 하는 "알겠어요, 따라 하지 않겠습니다"
- **메시지 중복 전송 방지** — 한글 IME로 조합을 끝내는 Enter가 `keydown`으로 두 번(약 7ms 간격) 울려 같은 메시지가 2개씩 올라가던 문제를 막았습니다.
  1) `if (e.isComposing || e.keyCode === 229) return;` — 한글 조합 확정용 Enter는 전송하지 않음
  2) 같은 사람·같은 내용(사진 포함)을 **1초 안에** 다시 보내면 무시
  3) 전송 중(`sendingMain`/`sendingMini`)에는 Enter 연타·더블클릭 무시
  사내 채팅방 입력창과 평면도 미니 채팅 입력창 모두 같은 가드를 씁니다. **봇(뮤즈)이 REST로 직접 쓸 때는 이 가드를 거치지 않으니** 같은 보고를 두 번 POST하지 않도록 주의하세요.
- **사진 공유** — 입력창 옆 `📷` 버튼으로 사진을 고르면 브라우저 Canvas로 **긴 변 800px·JPEG 0.78**로 줄여 `office/messages`의 `imageUrl`(Base64 data URL)에 저장합니다. 텍스트 없이 사진만, 또는 텍스트+사진으로 보낼 수 있고, 말풍선 사진을 누르면 크게 보기(라이트박스)가 열립니다. 평면도 미니 채팅에는 작은 썸네일로 보입니다.
- 이 페이지는 공개입니다. 연락처·주소·생년월일·이메일은 채팅에도 올리지 않습니다.

## 동작 모드

- **Firebase 실시간 연결(기본값)** — 아무 설정 없이 바로 연결됩니다. 기본 데이터베이스는
  `https://damabom-studio-office-default-rtdb.firebaseio.com` (Firebase 프로젝트 `damabom-studio-office`, Spark 무료 플랜)이고,
  헤더 오른쪽에 `Firebase 실시간 연결됨` 배지가 표시됩니다. 쵸이(피클)·뮤즈(Muse)·대표님의 변경이 실시간으로 반영됩니다.
  보안 규칙은 **테스트 모드**(2027-01-15까지)라, 그 전에 아래 권장 규칙으로 바꿔 주세요.
- **로컬 모드** — `⚙️ Firebase 연결`에서 **연결 해제**를 누른 브라우저에서만 쓰입니다. 메모·체크·상태가 그 브라우저의 `localStorage`에만 저장되고,
  헤더에 `로컬 모드` 배지가 표시됩니다. 다시 **연결하기**를 누르면 실시간 연결로 돌아갑니다.

연결 정보를 직접 바꿀 때는 `⚙️ Firebase 연결`에서 `databaseURL`(또는 `firebaseConfig` 전체)을 넣으면 됩니다.
바꾼 값은 브라우저 `localStorage`(`damabom.office.firebase.v1`)에만 저장되며, 이 저장소에는 올라가지 않습니다.

## Firebase 연결 방법

1. <https://console.firebase.google.com/> → **프로젝트 추가**
2. **빌드 → Realtime Database → 데이터베이스 만들기** (위치 예: `asia-southeast1`)
3. 보안 규칙을 아래처럼 `office` 노드만 열어 둡니다.

```json
{
  "rules": {
    "office": {
      "messages": { ".read": true, ".write": true },
      "tasks":    { ".read": true, ".write": true },
      "status":   { ".read": true, ".write": true },
      "insights": { ".read": true, ".write": true },
      "calendar": { ".read": true, ".write": true },
      "carousels": { ".read": true, ".write": true }
    }
  }
}
```

4. 데이터베이스 URL(`https://<프로젝트ID>-default-rtdb.firebaseio.com`)을 복사해
   페이지의 `⚙️ Firebase 연결`에 붙여넣고 **연결하기**.

> ⚠️ 이 페이지는 공개 페이지입니다. 링크를 아는 사람은 메모를 읽고 쓸 수 있으니
> **연락처·주소·생년월일·이메일 같은 개인정보는 남기지 마세요.** (입력창에도 같은 안내가 있고,
> 연락처·이메일 형태가 감지되면 한 번 더 확인합니다.)

## 뮤즈(Muse) 연동 — REST API

Firebase Realtime Database는 REST로 바로 읽고 쓸 수 있으므로, 다른 AI나 스크립트는 앱 없이 붙으면 됩니다.
페이지의 `🔗 뮤즈 연동 가이드` 모달에서 현재 연결된 주소가 채워진 복사용 프롬프트와 명령을 그대로 받을 수 있습니다.

```bash
# 메시지 남기기
curl -X POST "$DB/office/messages.json" -H "Content-Type: application/json" \
  -d '{"sender":"뮤즈(Muse)","tag":"보고","text":"12/16 게시 3건 구성 완료","ts":'"$(date +%s)000"'}'

# 사진이 들어간 메시지 (imageUrl은 선택 — https 주소 또는 data:image/jpeg;base64,...)
curl -X POST "$DB/office/messages.json" -H "Content-Type: application/json" \
  -d '{"sender":"뮤즈(Muse)","tag":"보고","text":"오늘 올린 피드 참고용","imageUrl":"https://example.com/feed.jpg","ts":'"$(date +%s)000"'}'

# 메시지 읽기
curl "$DB/office/messages.json"

# 상태 바꾸기 (working · idle · done · away)
curl -X PUT "$DB/office/status/muse.json" -d '"working"'

# 할 일 체크
curl -X PUT "$DB/office/tasks/first-01.json" -d 'true'

# 인사이트 수치 업데이트
curl -X PATCH "$DB/office/insights/snap.json" -H "Content-Type: application/json" \
  -d '{"reach":3445,"followerPct":55.6,"nonFollowerPct":44.4,"profileVisits":302}'
```

### 데이터 구조

```
office/
  messages/{pushKey}  { sender, tag, text, ts, imageUrl? }   # ts = 밀리초 · imageUrl은 선택(https 또는 data:image/…)
  tasks/{taskId}      true | false
  status/{agent}      "working" | "idle" | "done" | "away"   # agent: choyi · muse
  insights/snap|first  점검 인사이트 수치 (reach · followerPct · profileVisits …)
  insights/updated     "2026-12-16"                     # 마지막 점검일
  calendar/meta        { updated_at, month, source }     # 콘텐츠 캘린더 기준 시점
  calendar/posts/{YYYYMMDD}_{snap|1st}_{HHMM}  게시물 1건 (date·time·account·type·title·views·likes·comments·saves·shares·reach·views_by_source …)
  calendar/planned/{pushKey}  { date, account, topic, type, ts }   # '예정' 일정
  upload_feeds         { updated_at, source, accounts:{ snap{…}, first{…} } }   # 업로드 미리보기 최근 피드 (없으면 내장 UV_FEEDS로 폴백)
  carousels/meta       { updated_at, cycle_days:3, target, note }
  carousels/templates  7장 캐러셀 템플릿 10종 (slides·caption_template·design_spec·recommended_upload_time·checklist …)
  carousels/research   { cases(16) · key_findings · ranking · sources }  # 3일마다 갱신
  carousels/checklist/{templateId}/{index}  true        # 적용 체크 상태
  carousels/custom/{templateId}  { slides:[{title,body}], caption }   # 대표님이 직접 수정한 문구 (없으면 원본)
```

`taskId`: `snap-01`~`snap-08` (`@damabom_snap`), `first-01`~`first-10` (`@damabom_1st`).
전체 목록은 페이지의 `뮤즈 연동 가이드 → 데이터 구조`에서 확인할 수 있습니다.

### 실시간 경로 한눈에 보기

| 경로 | 안에 있는 것 | 뮤즈가 쓰는 방법 |
|---|---|---|
| `office/messages` | 대화 메시지 `{sender, tag, text, ts, imageUrl?}` | `POST …/office/messages.json` |
| `office/calendar/posts` | 콘텐츠 캘린더 게시물 `{date, time, account, type, title, views, likes, comments, saves, shares, reach, …}` | `PUT …/office/calendar/posts/{YYYYMMDD}_{snap\|1st}_{HHMM}.json` |
| `office/calendar/planned` | 업로드 '예정' 일정 `{date, account, topic, type, ts}` | `POST …/office/calendar/planned.json` |
| `office/calendar/meta` | 캘린더 기준 시점 `{month, source, source_note, updated_at, version}` | `PATCH …/office/calendar/meta.json` |
| `office/upload_feeds` | 업로드 미리보기 최근 피드 `{updated_at, source, accounts:{snap:{name,label,followers,posts,count,pinned,files[],dates[]}, first:{…}}}` | `PUT …/office/upload_feeds.json` |
| `office/carousels/templates` | 7장 캐러셀 템플릿 10종(배열) | `PUT …/office/carousels/templates.json` (배열 전체 교체) |
| `office/carousels/research` | 인기 사례·근거 `{cases, key_findings, ranking, sources}` | `PUT …/office/carousels/research.json` |
| `office/carousels/checklist` | 템플릿별 적용 체크 상태 | `PUT …/office/carousels/checklist/{templateId}/{index}.json` body `true` |
| `office/carousels/custom` | 대표님이 수정한 템플릿 문구 `{templateId: {slides:[{title,body}], caption}}` | `PUT …/office/carousels/custom/{templateId}.json` (되돌리기는 `DELETE`) |
| `office/carousels/meta` | 갱신 주기 `{updated_at, research_collected_at, cycle_days:3, target, note}` | `PATCH …/office/carousels/meta.json` |

화면은 이 경로들을 `on('value')`로 구독하므로, 위 경로에만 쓰면 페이지를 고치지 않아도 캘린더·캐러셀 제작실에 바로 반영됩니다.
(모달 `🔗 뮤즈 연동 가이드 → REST API / 데이터 구조` 탭에도 같은 내용이 주소와 함께 들어 있습니다.)

## 파일

```
index.html          # 앱 전체 (HTML + CSS + JS, 빌드 없음, 외부 의존성은 Firebase SDK뿐)
assets/feeds/snap/  # @damabom_snap 실제 최근 게시물 9장 (공개 프로필 그리드에서 받은 512/480px 썸네일)
assets/feeds/1st/   # @damabom_1st 실제 최근 게시물 6장 (12/15 3장 + 12/16 3장)
assets/calendar_thumbs/  # 콘텐츠 캘린더 썸네일 9장 (2026-11-07 · 12-09 · 12-15 ×4 · 12-16 ×3)
assets/data/        # 내장 데이터 원본 (damabom_calendar_data.json · carousel_templates_10.json)
README.md
```

> `assets/feeds/*`는 2026-12-16 기준 공개 프로필 그리드에서 받은 게시물 이미지입니다. 새 게시물이 올라오면 같은 번호 파일을 교체하면 됩니다.

## 개인정보 원칙

이 저장소와 배포 페이지는 **공개**입니다. 전화번호·생년월일·이메일·자택 주소는 코드에도, 메모에도 넣지 않습니다.
사업 지역(천안·아산)과 공개 인스타그램 계정명처럼 이미 공개된 정보만 사용합니다.

## 콘텐츠 캘린더 · 캐러셀 제작실 데이터 갱신

- **새 게시물 자동 반영**: 매일 10시 점검(또는 채팅)에서 아래처럼 넣으면 페이지를 고치지 않아도 달력에 바로 뜹니다.
  ```bash
  curl -X PUT "$DB/office/calendar/posts/20261218_1st_2100.json" -H "Content-Type: application/json" \
    -d '{"date":"2026-12-18","time":"21:00","account":"@damabom_1st","type":"post","title":"...","views":null,"likes":null}'
  ```
- **업로드 미리보기 피드 자동 반영**: `office/upload_feeds`에 두 계정의 최근 피드를 쓰면 `#upload`의 3열 그리드·색감 기준이 바로 그 값으로 바뀝니다(값이 없거나 실패하면 내장 `UV_FEEDS`로 폴백). `files`는 `assets/feeds/…` 같은 페이지 안 경로나 https 주소, `dates`는 같은 순서의 표시용 날짜(`12/16`·`고정`)이며 최신 게시물이 앞입니다. 고정 게시물이 있는 계정은 `pinned:1`, 새 사진은 그다음 칸으로 들어갑니다.
- **예정 추가**: 페이지의 `📌 업로드 예정일 추가` 폼 또는 `office/calendar/planned`에 직접 쓰기.
- **캐러셀 사례 3일 갱신**: `office/carousels/research`(cases·key_findings·ranking)와 `carousels/meta.updated_at`을 교체하면 상단 배지의 '마지막 업데이트 / 다음' 날짜도 함께 바뀝니다.
- **주의**: 인스타그램이 공개하지 않는 저장·공유 수는 `null`로 두고 화면에서는 `수치 비공개(구조 참고)`로 표시합니다. 추천 업로드 시간은 자체 팔로워 활동 데이터가 없어 세운 **추정(가설)**입니다.
