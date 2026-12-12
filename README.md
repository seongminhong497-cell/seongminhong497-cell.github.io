# 홍성민 포트폴리오

- 포트폴리오 웹페이지: https://seongminhong497-cell.github.io/
- 팀 프로젝트 소개 페이지: https://seongminhong497-cell.github.io/project-notice-bot.html

---

# 팀 프로젝트: 한기대 공지비서 (koreatech-notice-bot)

창의적공학설계 2팀 · 2026년 2학기 · 최종발표 2026-11-24

- 팀원: 한재원(팀장), 이민서, 만비카, 홍성민
- 내 담당: **D. 저장소 · 웹페이지 · 디스코드 알림**
- 저장소: https://github.com/seongminhong497-cell/koreatech-notice-bot
- 결과 웹페이지: https://seongminhong497-cell.github.io/koreatech-notice-bot/

## 1. 프로젝트 소개 (최종발표 요약)

### 왜 만들었나
- 공지가 학교·학과 게시판 여러 곳에 흩어져 있고, 내가 대상인지와 마감일은 본문을 열어야 알 수 있습니다.
- 이미지로만 된 공지는 검색이 안 되고, 청년정책은 또 다른 사이트(온통청년)에 따로 있습니다.
- 그래서 장학금이나 신청 마감을 놓치는 일이 생깁니다.

### 무엇을 하나
학교·내 학과 게시판과 온통청년 청년정책을 자동으로 모으고, AI(Gemini)가 대상·마감·할 일·준비물을 뽑습니다(이미지 공지 포함). 내 학과·학년·나이·지역과 비교해 별점(0~3)과 이유를 매기고, 매일 아침 디스코드 브리핑과 웹페이지로 보여 줍니다. 서버 없이 GitHub(Actions·Pages·Issues·Secrets)만으로 운영해 비용은 0원입니다.

하루 4번(07·09·13·18시) 다섯 단계가 자동으로 돕니다.

| 단계 | 하는 일 | 담당 |
|---|---|---|
| 수집 | 학교·학과 게시판, 온통청년 청년정책 | 이민서 (A) |
| AI 정리 | Gemini로 대상·마감·할 일·준비물 추출 | 한재원 (B, 팀장) |
| 날씨 | 기상청 단기예보 (학교 위치) | 한재원 (B) |
| 관련도 | 내 설정과 비교해 별점 0~3, 마감 임박 계산 | 만비카 (C) |
| 알림 | 디스코드 아침 브리핑 + 웹페이지 | **홍성민 (D)** |

### 진행 과정
| 기간 | 내용 |
|---|---|
| 1주차 (11/2~11/8) | 저장소·공통 데이터 형식, 파트별 기본 기능(수집, AI 추출, 날씨, 웹, 디스코드) |
| 2주차 (11/9~11/15) | 파트 연결, 하루 4번 자동 실행, 실제 공지로 오류 수정, 설정 기능, 별점 세분화, 학과 게시판 |
| 중간발표 (11/17) | 공지 189개 자동 정리, 게시판 5곳, AI 추출 정답 테스트 29/29, PR 23개 머지 |
| 3주차~최종 (11/18~11/24) | 다른 사람도 쓸 수 있게(템플릿·설치 안내), 출생연도·거주 지역 설정, 온통청년 청년정책 수집과 나이·지역 별점 |

모든 작업은 기능별 브랜치 → PR → 팀원 리뷰·승인 → 머지 순서로 진행했고, 본인 PR은 본인이 머지하지 않았습니다.

### 최종 결과 (11/24)
- 모아 정리한 공지·정책 **314개** (그중 온통청년 청년정책 **77개**)
- 머지한 PR **27건**, 운영 비용 **0원**
- 설정을 바꿔 시험한 결과: 컴퓨터공학부·천안시 동남구 설정에서는 천안 정책 ★★★ 7개, 기계공학부·충남 보령시 설정에서는 기계 공지 ★★★ 13개가 위로 오고 다른 학과 공지는 숨겨짐

## 2. 프로그램 실행 방법

자세한 설치 안내는 팀 저장소 README에 있습니다. 필요한 키는 4개입니다.

| Secrets 이름 | 받는 곳 |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio (aistudio.google.com/apikey) |
| `WEATHER_API_KEY` | 공공데이터포털 "기상청_단기예보 조회서비스" → 일반 인증키(Decoding) |
| `YOUTH_API_KEY` | 온통청년 Open API (없으면 청년정책만 건너뜀) |
| `DISCORD_WEBHOOK` | 디스코드 채널 편집 → 연동 → 웹후크 → URL 복사 |

### 방법 A: 내 GitHub에서 자동으로 쓰기 (추천, 설치 없음)
1. 팀 저장소에서 **Use this template → Create a new repository**로 내 저장소를 만든다.
2. **Settings → Secrets and variables → Actions**에 위 키 4개를 같은 이름으로 등록한다.
3. **Settings → Actions → General → Workflow permissions**를 **Read and write**로 바꾼다.
4. **Settings → Pages**에서 Branch를 **main / docs**로 저장한다.
5. **Issues → New issue → 내 설정 바꾸기**로 학과·학년·출생연도·거주 지역 등을 입력한다.
6. **Actions → 공지 자동 정리 → Run workflow**로 첫 실행을 한다. 이후 하루 4번 자동 실행된다.
7. `https://내아이디.github.io/저장소이름/`에서 웹페이지를, 디스코드 채널에서 브리핑을 확인한다.

### 방법 B: 내 컴퓨터에서 직접 실행 (Windows PowerShell)
```
git clone https://github.com/seongminhong497-cell/koreatech-notice-bot.git
cd koreatech-notice-bot
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

$env:GEMINI_API_KEY="내 키"
$env:WEATHER_API_KEY="내 키"
$env:YOUTH_API_KEY="내 키"
$env:DISCORD_WEBHOOK="웹후크 주소"

python src/crawler.py
python src/youth_policy.py
python src/ai_extract.py
python src/weather.py
python src/relevance.py
python src/discord_notify.py --dry-run
```
`--dry-run`은 디스코드로 보내지 않고 화면에만 브리핑을 출력합니다. 실제로 보내려면 빼고 실행합니다.

## 3. 내가 한 부분 중 중요하게 생각하는 부분

내 담당은 수집·정리·별점이 끝난 공지를 **사용자에게 보여 주는 마지막 단계**입니다. 공지가 300개가 넘어도 사용자는 꼭 봐야 할 것만 보게 하는 것이 목표였기 때문에, "무엇을 보내고, 어떤 순서로 보여 줄지"를 정하는 규칙이 가장 중요했습니다.

### ① 브리핑에 보낼 공지 고르기 (`src/discord_notify.py`)
```python
def is_sendable(n, include_samples=False):
    if include_samples:
        return n.get("relevance") != 0 and not is_expired(n)
    return (
        not n.get("is_sample")                 # 예시 데이터는 보내지 않음
        and n.get("extracted") is True         # AI 정리가 끝났고
        and n.get("processed") is True         # 별점 계산도 끝났고
        and n.get("relevance") != 0            # 대상이 아닌 공지(0)는 숨기고
        and not is_expired(n)                  # 마감이 지나지 않은 공지만
    )
```
처음에는 별점과 마감만 봤는데, 팀원(만비카)의 코드 리뷰로 **아직 정리가 끝나지 않은 공지나 예시 데이터가 실제 디스코드로 나갈 수 있다**는 문제를 알게 되어 조건을 추가했습니다. 테스트용 `--samples` 옵션도 `--dry-run`과 함께 쓸 때만 동작하게 바꿔, 실수로 예시 공지가 전송되지 않게 했습니다.

### ② 마감 임박 판단과 한국 시간 비교
```python
def is_expired(n):
    day, moment = parse_deadline(n.get("deadline"))
    if day is None:
        return False
    if moment is not None:
        return moment <= now_kst()      # "17:00 마감"처럼 시각이 있으면 지금 시각과 비교
    return day < now_kst().date()       # 날짜만 있으면 그날 끝까지 유효

def is_urgent(n, profile):
    left = days_left(n)
    if left is None or is_expired(n):
        return False
    limit = profile.get("urgent_days", 3)          # 기본 D-3
    if n.get("materials"):
        limit = profile.get("preparation_days", 7) # 준비물이 있으면 D-7부터
    return left <= limit
```
GitHub Actions 서버는 UTC(한국보다 9시간 느림)로 돌기 때문에, 서버 시간으로 비교하면 마감 판단이 하루 어긋납니다. 그래서 모든 비교를 한국 시간(`now_kst()`)으로 했습니다. 또 서류를 준비해야 하는 공지는 3일 전에 알면 늦을 수 있어서, **준비물이 있으면 7일 전부터** 알리도록 했고 이 기준은 사용자가 설정에서 바꿀 수 있습니다.

### ③ 디스코드 2000자 제한 처리
```python
def split_messages(lines):
    messages, cur = [], ""
    for l in lines:
        l = cut(l, MAX_LEN - 1)                       # 한 줄이 너무 길면 자르고
        if len(cur) + len(l) + 1 > MAX_LEN and cur:   # 넘치면 새 메시지로
            messages.append(cur)
            cur = ""
        cur += l + "\n"
    if cur.strip():
        messages.append(cur)
    return messages
```
디스코드 메시지는 한 번에 2000자까지만 보낼 수 있어서, 1900자 단위로 나누되 **공지 한 개가 두 메시지로 쪼개지지 않게** 했습니다. 5000자짜리 공지를 넣어 시험해도 메시지 길이를 넘지 않았습니다.

### ④ 웹페이지 정렬 규칙 (`docs/index.html`)
```javascript
.filter(n => n.relevance !== 0)              // 관련도 0 = 숨김
.sort((a, b) => {
  const ea = isExpired(a), eb = isExpired(b);
  if (ea !== eb) return ea ? 1 : -1;         // 0) 마감 지난 공지는 맨 아래
  const ra = typeof a.relevance === "number" ? a.relevance : -1;
  const rb = typeof b.relevance === "number" ? b.relevance : -1;
  if (ra !== rb) return rb - ra;             // 1) 별점 높은 순 (미정은 뒤)
  const da = daysLeft(a.deadline), db = daysLeft(b.deadline);
  if (da !== db) {                           // 2) 마감 가까운 순 (마감 없으면 뒤)
    if (da === null) return 1;
    if (db === null) return -1;
    return da - db;
  }
  return String(b.published_date || "").localeCompare(String(a.published_date || "")); // 3) 최신순
});
```
처음에는 별점순으로만 정렬했더니 같은 별점 안에서 이미 마감된 공지가 위로 올라오는 문제가 있어, **마감 지난 공지를 가장 먼저 아래로 보내는 규칙**을 추가했습니다.

### ⑤ 웹페이지 반영 지연 해결과 저장소 관리
- 설정을 바꿔도 웹페이지에 약 17분 늦게 반영되는 문제가 있었습니다. GitHub 원본 파일 주소가 이전 파일을 캐시해서 생긴 문제라, 주소 뒤에 매번 다른 값(`?t=현재시각`)을 붙여 새로 받아오게 했고, 이후 팀장이 최신 커밋 주소로 받아오는 방식으로 보완했습니다.
- main 브랜치를 보호(PR 필수, 승인 1명)하고 팀원 PR을 리뷰했습니다. 이 보호 규칙 때문에 자동 실행 결과 저장이 막히지 않도록, 이 저장소의 쓰기 권한만 가진 90일 토큰(`BOT_PUSH_TOKEN`)을 Secrets에 등록했습니다.
- 다른 학생도 복사해 쓸 수 있도록 저장소를 Template repository로 바꿨습니다.

## 4. 느낀 점과 향후 수정할 부분

### 느낀 점
AI의 도움을 받아 코드를 만들더라도 "붙여 넣으면 끝"이 아니라는 걸 배웠습니다. 디스코드 알림 코드를 GitHub에 올릴 때 코드가 두 번 붙어 실행 오류가 났고, 팀장님의 리뷰로 알게 됐습니다. 그 뒤로는 올린 뒤 줄 수와 마지막 줄을 확인하고, `--dry-run`으로 직접 실행해 보는 습관이 생겼습니다.

자동으로 돌아가는 프로그램은 코드가 맞아도 환경 때문에 실패할 수 있다는 것도 알게 됐습니다. 아침 7시 자동 실행이 접속되지 않는 이미지 주소에서 시간이 길어져 30분 제한으로 강제 종료된 적이 있었고, Actions 기록에서 원인을 찾아 팀에 알렸습니다. 이후 팀원들이 수집과 저장 방식을 고쳐 해결했습니다. 또 GitHub 예약 실행이 몇 시간씩 늦을 때가 있다는 것도 알게 됐습니다.

### 향후 수정할 부분
- **설정 양식 개선**: 지금은 설정 양식이 현재 설정을 미리 채워 주지 않아, 바꾸지 않을 항목도 매번 다시 골라야 합니다. 웹페이지에서 바로 설정을 저장할 수 있게 하고 싶습니다.
- **브리핑 시각 보장**: GitHub 예약 실행이 늦을 때가 있어 정해진 시각에 브리핑이 오지 않을 수 있습니다. 실행 시각을 정각이 아닌 시간으로 옮기는 등 지연을 줄이는 방법을 찾고 싶습니다.
- **"항상 보기" 분류 반영**: 설정 양식에 있는 "항상 보기" 분류가 아직 별점 계산에 반영되지 않습니다.
- **수집 범위 확대**: 생활관과 반도체·디스플레이공학과 게시판은 별도 사이트라 아직 수집하지 못합니다.

## 5. 기타
- 사용 기술: Python 3.12, GitHub Actions · Pages · Issues · Secrets, Gemini API, 기상청 단기예보 API, 온통청년 API, Discord Webhook
- 팀 규칙: 본인 PR은 본인이 머지하지 않음 · 2일 안에 리뷰 · API 키는 GitHub Secrets에만 보관
- 내가 올려 머지된 PR: 8건 (웹페이지, 디스코드 브리핑, 설정 버튼, 청년정책 표시 등)
