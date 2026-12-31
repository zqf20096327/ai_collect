# Birdomation · 네이버 버드와 네이버 예약 프록시

**벋동화 · 벋쫀쿠 · 버도메이션 · 버두메이션 · 버드메이션**은 Birdomation을 찾을 때 쓰는 이름입니다. Bird2api와 Bird2cli로 네이버 버드(Bird)에 장소와 예약 가능 시간을 물어보고, 지도 경로·쇼핑 가격·일정·메일을 터미널, 로컬 HTTP API, MCP에서 조회할 수 있습니다.

Birdomation is an unofficial NAVER Bird gateway with a Naver Booking proxy, OpenAI-compatible Chat Completions and Responses, a CLI and an MCP server. It routes requests through your own Bird app or a supervised connector.

[네이버 출시 안내](https://www.navercorp.com/media/pressReleasesDetail?seq=10035002) · [iPhone 앱](https://apps.apple.com/kr/app/id6838129845) · [Android 앱과 기능 설명](https://play.google.com/store/apps/details?id=com.naver.nep&hl=ko) · [MIT 라이선스](LICENSE)

## 시작하기

Windows, macOS, Linux에서 Python 3.10 이상으로 실행합니다. 게이트웨이는 Python 표준 라이브러리만 사용합니다. 실시간 조회에는 버드 계정이 필요합니다. 네이버에서 본인 인증과 서비스 접근 권한을 직접 확인하세요. 로컬 서버는 기본적으로 소유자용 8095 포트와 작업자용 8096 포트를 분리합니다. 다른 포트가 필요하면 설정할 때 `--port`와 `--worker-port`로 각각 지정하세요.

### Windows PowerShell

~~~powershell
git clone https://github.com/remorser58/Birdomation.git
cd Birdomation
python bird2cli.py install-cli
$env:Path = "$HOME\.local\bin;$env:Path"
python bird2api.py setup --backend connector
python bird2api.py serve
~~~

설치 명령은 `bird.cmd`를 만듭니다. PATH 변경은 현재 터미널에만 적용됩니다. 새 PowerShell에서는 저장소로 이동해 `python bird2cli.py services`로 목록을 확인하세요. `python bird2cli.py booking search "서울역 한식"`으로 요청한 후 `python bird2api.py relay`에서 직접 전달할 수 있습니다. 버드의 답변을 입력하고 새 줄에 `/done`을 입력한 뒤 확인하세요. 커넥터 모드에서는 작업자가 연결되거나 수동 전달을 시작하기 전까지 `status`가 대기 상태를 표시합니다.

Windows의 `.cmd` 명령에 `%TEMP%` 같은 문구를 인수로 넘기면 `cmd.exe`가 실제 환경 변수 값으로 바꿀 수 있습니다. 문구를 그대로 보내려면 저장소 폴더에서 PowerShell로 `python -B bird2cli.py ask '%TEMP%의 의미는?'`을 실행하세요. 여러 줄이나 특수문자가 섞인 질문은 UTF-8 표준 입력으로 `python -B bird2cli.py ask -`에 전달하세요.

- 아래 예시의 `python3` 대신 `python`을 사용하세요. 한글을 파일이나 파이프로 전달할 때는 UTF-8을 사용하세요. PowerShell 7 이상을 권장합니다.
- 기본 저장소는 `$HOME\.birdomation`입니다. Windows에서는 현재 사용자와 시스템, 관리자만 접근할 수 있어야 합니다. 기존 폴더에 다른 사용자의 권한이 있거나 경로에 링크나 정션이 있으면 시작하지 않습니다. 새 저장소는 `--home`으로 지정하고 CLI와 MCP에도 같은 `BIRDOMATION_HOME`을 설정하세요.
- Android에서는 `adb.exe`를 PATH에 추가하거나 Android SDK의 `ANDROID_HOME`을 설정하세요. 브라우저 연결은 실험 기능이며 실행 중인 Aside 또는 로컬 CDP 디버깅 포트가 필요합니다. 버드 대화 화면이 있어야 합니다.
- Bird.app 직접 제어, iPhone 미러링, `--allow-exec` 명령 실행은 macOS 전용입니다. Windows와 Linux에서도 `--workspace`로 지정한 폴더에서 파일을 읽을 수 있고 `--allow-write`로 쓰기를 허용할 수 있습니다.

### macOS 및 Linux

~~~bash
git clone https://github.com/remorser58/Birdomation.git
cd Birdomation
python3 bird2cli.py install-cli
export PATH="$HOME/.local/bin:$PATH"
~~~

**iPhone 미러링은 실험 기능입니다.** Mac의 iPhone 미러링 앱에서 인증하고 버드 대화 화면을 맨 앞으로 가져오세요. 다음 검사에서 `ready`가 참인지 확인합니다. 접근성 트리에 앱과 입력창이 보이지 않으면 전송이 중단됩니다.

~~~bash
python3 bird2api.py setup --backend mirroring
python3 bird2api.py inspect
python3 bird2api.py serve
~~~

Android에서는 USB 디버깅을 승인하고 ADB Keyboard를 선택한 뒤 `python3 bird2api.py setup --backend droid --adb-serial "$SERIAL"`을 사용하세요. 기기 자동 입력이 불가능하면 서버를 종료하고 `python3 bird2api.py setup --backend connector`로 전환합니다. 서버를 다시 실행하고 별도 터미널에서 `python3 bird2api.py relay`를 실행하면 한 건씩 직접 전달할 수 있습니다. 답변 마지막에 새 줄로 `/done`을 입력하고 확인합니다.

## 리드 에이전트에서 한 번에 조회하기

Birdomation은 [버드에 이미 연결한 서비스](https://ebird.ai/about/)를 사용합니다. 네이버 공개 검색 API로 전환하지 않습니다. 버드가 조회한 답을 로컬에서 해석하므로 계정별 연결 상태나 실시간 재고는 버드에서 확인해야 합니다. 서비스 목록은 이 프록시가 처리하는 요청 형식입니다.

| 접속 방식 | 명령 또는 주소 | 용도 |
|---|---|---|
| 리드 MCP · stdio | `python3 bird2api.py lead` | 기본 계정에서 서비스 조회와 초안 작성 |
| 리드 MCP · HTTP | `http://127.0.0.1:8095/mcp` | 같은 도구를 제공하는 로컬 MCP 엔드포인트 |
| 소유자 MCP · stdio | `python3 bird2api.py mcp` | 기기 관찰과 조작, 작업 관리, 허용한 파일 작업 |
| Bird2api | `http://127.0.0.1:8095/v1` | 서비스 REST API와 OpenAI 호환 대화 |
| Bird2cli | `bird services` | 서비스별 인자와 작업 종류 확인 |

서버를 먼저 실행하세요. `python3 config.py lead`가 현재 경로를 넣은 표준 `mcpServers` 설정을 출력합니다. 리드 호스트의 MCP 설정에 이 항목만 병합하세요. 호스트 이름은 제한하지 않습니다. 리드용 stdio는 인증 정보를 같은 컴퓨터의 개인 설정 폴더에서 읽습니다. HTTP 클라이언트는 `~/.birdomation/lead.key`를 Bearer 토큰으로 사용합니다. 이 키는 기본 버드 계정의 메일이나 결제 내역을 읽을 수 있으므로 신뢰하는 호스트에만 제공하세요. 리드끼리 격리가 필요하면 각각 별도의 `--home`과 계정, 포트를 사용하세요.

1. `bird_ready`로 연결 상태를 확인합니다. `ready`는 기기나 워커의 준비 상태이며 개별 서비스 로그인까지 보증하지 않습니다.
2. 예약은 `bird_naver_booking`에 `{"action":"availability","place":"서울역 한식","date":"2027-03-20","party_size":2}`를 전달합니다. 결제 내역은 `bird_naver_pay`에 `{"action":"history","query":"지난달 결제와 환불"}`을 전달합니다.
3. 리드는 기본 45초, 최대 120초까지 기다립니다. `wait: 0`이면 접수 즉시 반환합니다. 답변이 늦으면 응답의 `next` 객체를 그대로 `bird_naver_get`에 전달합니다. 같은 요청을 재시도할 수 있는 호스트는 처음부터 고유한 `key`를 지정하세요.

### 버드 사용량 줄이기

여러 서비스가 필요하면 `bird_naver_batch`의 `items` 또는 `POST /v1/naver/batch`에 요청 배열을 넣으세요. 한 계정에 최대 8개 요청을 한 번에 전달합니다. 한 번의 메시지에서 서로 다른 항목의 내용이 버드에 함께 전달되므로 독립적으로 처리할 정보는 따로 요청하세요.

~~~bash
bird batch '[{"service":"map","action":"route","origin":"서울역","query":"성수역"},{"service":"booking","action":"search","place":"성수역 한식"}]' --wait 25
bird service-get batch "$ID" --index 2
bird service pay history "지난달 결제와 환불" --wait 25
bird service-get pay "$PAY_ID" --contains "서점"
bird service ktx availability "부산" --origin "서울" --date 2027-03-20 --party-size 2
~~~

- `delivery`는 신규 접수 `submitted`, 처리 중 공유 `joined`, 이전 결과 사용 `cached`, 동일 키 재조회 `replay`, ID 조회 `retrieved`를 구별합니다. 공유된 요청은 작업 ID와 취소 상태도 같습니다.
- 공개 정보 조회 중 `reusable_actions`에 표시된 작업만 같은 계정과 연결에서 중복을 합칩니다. 완료 결과를 다시 쓰려면 `--max-age 60`을 지정합니다. 기본 0초, 최대 300초입니다. 재시작 후에는 새 키로 이전 캐시를 사용하지 않습니다.
- 결제 내역, 개인 메일, 실시간 예약 가능 시간은 새 키마다 새로 조회합니다. `reported_net_krw`는 버드가 돌려준 결제액에서 환불액을 뺀 값입니다. `filtered_net_krw`는 필터를 통과한 행만 계산합니다. `complete`가 거짓이면 전체 내역을 확인하지 못한 것입니다.
- 묶음 응답에서 누락된 항목은 `unverified`로 남습니다. `partial`, `unavailable`, `approval_required`는 확인이 필요한 상태입니다. 원장이 응답을 저장하므로 민감한 자료를 조회하기 전에 저장 위치와 선택한 메모리 대상을 확인하세요.

## 네이버 예약 프록시 사용법

서버를 실행한 상태에서 다른 터미널로 요청하세요. 날짜와 시각은 한국 시간입니다. 각 명령은 독립된 조회이며, 같은 요청을 재시도할 때는 같은 `--key`와 같은 조건을 사용합니다.

~~~bash
bird booking search "성수역 한식"
bird booking availability "성수역 한식" --date 2027-03-20 --party-size 2 --wait 10
bird booking prepare "성수역 한식" --date 2027-03-20 --time 18:30 --party-size 2 --key dinner-01
~~~

접수증의 `id`로 `bird service-get booking "$ID" --wait 25`를 실행합니다. `completed`는 조회 작업이 끝났다는 뜻입니다. **실제 예약 확정과 결제는 네이버에서 직접 진행하세요.** `prepare`는 해당 시각의 조건과 비용, 이동할 링크를 요청합니다.

- `options`에는 버드가 보고한 장소, 시간, 가능 여부, 조건, 네이버 예약 링크가 들어갑니다. 재고와 금액은 예약 화면에서 다시 확인하세요.
- `result_status`가 `no_results`면 빈 목록을 받았습니다. `unstructured`면 원문을 `bird get "$ID" --json`으로 확인하세요.
- `--booking-url`에는 추적 매개변수가 없는 네이버 예약 업체 또는 상품 링크를 지정할 수 있습니다. 외부 사이트로 요청을 전달하지 않습니다.

## 버드 연결 서비스 프록시

`bird services`는 지원하는 21개 경로와 57개 작업의 인자 목록을 보여 줍니다. 계정의 연결 상태는 `bird service connections list`로 버드에 확인을 요청하세요. 각 경로는 버드에 서비스별 작업을 전달합니다. 개별 서비스의 독립적인 공식 API 키는 필요하지 않습니다. 실제 이용 범위는 버드 버전, 계정, 기기 권한과 서비스 연결에 따라 달라집니다.

~~~bash
bird service map route "서울역" --origin "강남역"
bird service shopping compare "무선 이어폰 10만원 이하"
bird service calendar free "오후 한 시간" --date 2027-03-20
bird service mail draft "오늘 회의 안내 메일에 대한 참석 회신"
bird service flights search "제주" --origin "김포" --date 2027-03-20
bird service hotels availability "제주 시내" --date 2027-03-20 --checkout 2027-03-22 --party-size 2
bird service connected summary "이번 주 주요 내용" --service-name "$SERVICE_NAME"
~~~

| 서비스 또는 작업 | 경로 이름 | 지원하는 작업 |
|---|---|---|
| 네이버 예약 | `booking` | `search` · `availability` · `prepare` |
| 네이버 검색 | `search` | `search` · `compare` |
| 네이버 플레이스 | `place` | `search` · `details` · `saved` |
| 네이버 지도 | `map` | `search` · `route` · `nearby` |
| 네이버 쇼핑 | `shopping` | `search` · `compare` · `cart` · `orders` |
| KTX | `ktx` | `schedule` · `availability` |
| 네이버페이 | `pay` | `history` · `benefits` · `receipts` · `prepare` |
| 네이버 캘린더 | `calendar` | `list` · `free` · `draft` · `reschedule` |
| 네이버 메일 | `mail` | `search` · `summary` · `draft` |
| 항공권 | `flights` | `search` · `compare` · `tickets` |
| 숙소 | `hotels` | `search` · `availability` · `compare` |
| 네이버 뉴스 | `news` | `search` · `brief` |
| 버드 브리핑 | `briefing` | `daily` · `jobs` · `plan` |
| 연락처 | `contacts` | `search` · `draft` |
| 친구 버드 | `friends` | `schedule` · `places` · `gift` |
| 버드 보관함 | `library` | `search` · `summary` · `draft` |
| 위치 알림 | `location` | `draft` |
| 여행 | `travel` | `plan` · `itinerary` |
| 장보기 | `grocery` | `list` · `compare` |
| 버드 연결 서비스 | `connections` | `list` · `status` |
| 추가 연결 서비스 | `connected` | `search` · `summary` · `draft` |

`connected`에는 사용자가 이미 연결한 서비스의 이름을 지정합니다. 조회·요약·초안에 사용하세요. 목록에 없는 서비스의 연결을 새로 설정하거나 권한을 승인하지 않습니다. 메일 발송, 일정 변경, 선물 전달, 알림 설정 등 실행이 필요한 작업은 앱에서 검토하고 완료하세요.

## HTTP와 MCP

소유자 API는 `http://127.0.0.1:8095/v1`입니다. 키는 `~/.birdomation/owner.key`에서 읽습니다. 소유자 키를 워커와 공유하지 마세요. OpenAI 호환 클라이언트의 모델 ID는 `bird2api`입니다.

~~~bash
curl -sS http://127.0.0.1:8095/v1/naver/booking \
  -H "Authorization: Bearer $(cat ~/.birdomation/owner.key)" \
  -H 'Idempotency-Key: seoul-01' -H 'Content-Type: application/json' \
  -d '{"action":"availability","place":"서울역 한식","date":"2027-03-20","party_size":2}'
~~~

| 요청 | 반환값 |
|---|---|
| `GET /v1/naver/services` | 전체 서비스와 작업별 필수 인자 |
| `GET /v1/naver/{service}` | 한 서비스의 입력 조건 |
| `POST /v1/naver/{service}` | 작업 접수증과 Location 헤더. 같은 키로 조건을 바꾸면 409 |
| `GET /v1/naver/{service}/{id}?wait=25` | 최대 25초 대기 후 작업 상태 및 결과 |

기기 조작 권한이 필요한 소유자만 `python3 /설치경로/Birdomation/bird2api.py mcp`를 stdio 서버로 등록하세요. `python3 config.py omp`는 현재 설치 경로의 설정을 출력합니다. `bird_naver_services`로 시작해 `bird_naver_booking`이나 `bird_naver_map`처럼 서비스별 도구를 호출합니다. 제출 키는 `key` 필드에 넣고 결과는 `bird_naver_get`에 `service`와 `id`를 전달해 조회합니다.

## 선택 기능으로 대화 기록 사용하기

기록기는 선택 사항입니다. [Bun](https://bun.sh/)이 필요하며 기록기를 지원하는 다른 동화 시리즈에서도 새 대화를 저장할 수 있습니다. 메일·일정 등 민감한 대화가 포함될 수 있으므로 필요한 대상만 선택하세요. 기존에 설치된 기록기가 없을 때만 설치하고 서버를 다시 시작하세요.

Windows PowerShell에서는 아래처럼 본인 전용 SQLite에 기록할 수 있습니다. 설정 파일과 기록 폴더의 접근 권한을 현재 사용자, 시스템, 관리자로 제한하세요. 링크, 정션, 다른 사용자에게 노출된 저장소는 거부합니다.

~~~powershell
$bin = Join-Path $HOME '.local\bin'
New-Item -ItemType Directory -Force -Path $bin | Out-Null
$writer = Join-Path $bin 'omation-memory.ts'
if (Test-Path $writer) { throw '기존 기록기 파일을 먼저 확인하세요.' }
Copy-Item .\omation-memory.ts $writer
bun $writer --setup local
bun $writer --status
~~~

Windows에서 아래 명령의 `omation-memory`는 `bun $writer`로 바꾸세요. `--setup off`는 저장과 조회를 끕니다. 서버에서 기록기 자체를 실행하지 않으려면 시작 전에 `$env:OMATION_MEMORY_WRITER = 'off'`를 설정하세요.

macOS와 Linux에서는 아래처럼 설치합니다. `--connect`에는 해당 클라이언트의 설정 폴더와 쓰기 권한이 필요합니다. Codex 등록에는 설치된 Codex CLI가, OMP에는 OMP와 mneMopi 소스 모듈이 필요합니다.

~~~bash
ln -s "$PWD/omation-memory.ts" "$HOME/.local/bin/omation-memory"
omation-memory --setup omo codex
omation-memory --connect omo codex
omation-memory --status
~~~

- OMP 사용자는 `omation-memory --setup omp`를 선택합니다. 설치된 OMP의 mneMopi 프로젝트 뱅크를 사용합니다. OMP·OmO·Codex를 함께 쓰려면 `omation-memory --setup omp omo codex`로 대상을 설정합니다.
- OmO와 Codex는 각 클라이언트 홈 아래 전용 SQLite에 기록하고, `--connect`로 등록한 읽기 전용 MCP 도구 `omation_recall`로 검색합니다. 클라이언트를 다시 시작하세요. 앱 자체의 기억이나 세션 DB는 변경하지 않습니다.
- 같은 프로젝트 폴더에서 서버와 클라이언트를 실행하거나 양쪽의 `OMATION_MEMORY_CWD`를 같은 절대 경로로 설정하세요. `omation-memory --recall "검색어"`로 직접 조회할 수 있습니다.
- `omation-memory --setup off`는 저장과 MCP 조회를 끕니다. 작업 원장과 이미 저장한 기록은 삭제하지 않습니다. 특정 서버에서만 수집을 끄려면 실행 전에 `OMATION_MEMORY_WRITER=off`를 설정하세요.
