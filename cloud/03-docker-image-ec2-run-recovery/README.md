# 3장. 출장 도우미를 컨테이너로 실행하기

> 클라우드 인프라 3장 학습 기록. 2장에서는 내 서버 한 대를 만들고 껐다 켜 봤다. 3장에서는 **출장 도우미**를 내 PC에서 먼저 성공시키고, Docker 이미지로 굳히고, 그 서버에서 같은 원본으로 다시 만들고, 멈췄다가 되살린다.
> 강의 PPT와 교안 Notion(3-1 \~ 3-4) 기준이다. 출력 값은 교안 예시이고, 긴 ID와 검사값은 앞부분만 적었다.
>
> 3장의 한 문장: **같은 질문을 내 PC와 서버에 보내면 판정은 같아야 하고, 요청마다 붙는 추적 ID는 달라야 한다.**

## 진행 상황

| 항목 | 상태 |
| --- | --- |
| 3-1 \~ 3-4 내용 | 📘 정리 |
| 이미지 만들기 · 실행 · 질문 두 번 · 로그 대조(3-1) | ✅ 내 PC에서 직접 |
| 다시 빌드 · 이미지와 컨테이너 ID 확인 · 중지(3-2) | ✅ 내 PC에서 직접 |
| 원본 ZIP의 SHA-256 대조(3-3의 앞부분) | ✅ 내 PC에서 직접 |

## 큰 흐름 — 3-1부터 3-4까지

| 강 | 쓰는 화면과 자료 | 마쳤는지 확인하는 방법 | 가능해지는 것 |
| --- | --- | --- | --- |
| **3-1** 내 PC에서 출장 요청 한 건 성공시키기 | 원본 ZIP · PC 터미널 | 준비와 질문에 200을 받고, 두 번의 C09를 로그 두 줄에 연결 | 응답 한 건을 로그 한 줄과 짝지어 설명한다 |
| **3-2** 출장 도우미를 Docker 이미지로 만들기 | Dockerfile · 두 목록 | 이미지와 실행의 이름을 찾고, 중지 뒤에도 남는 것 확인 | 어느 컴퓨터에서나 같은 환경으로 앱을 띄운다 |
| **3-3** 같은 버전을 EC2에서 실행하기 | EC2의 Session Manager | 원본 검사값과 파일 권한 확인, 서버에서 같은 요금과 한도 | 같은 원본으로 서버에서도 같은 판정을 낸다 |
| **3-4** 컨테이너를 다시 시작하고 로그 확인하기 | EC2 · 컨테이너 로그 | 중지 중 실패와 복구 후 새 요청을 구별하고, 직접 서버 중지 | 멈춤과 복구를 ID · 시각 · 로그로 설명한다 |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["3-1. 내 PC에서 먼저 성공시키기<br/>docker run → /readyz 200 → /ask 200 두 번<br/>응답의 x-request-id = 로그의 trace_id"]
  B["3-2. 상자(이미지)로 굳히기<br/>Dockerfile → 이미지 → 컨테이너<br/>컨테이너를 멈춰도 이미지는 남는다"]
  C["3-3. 서버에 똑같이 만들기<br/>SHA-256 64자리 → 권한 755 · 644 → docker build<br/>서버에서도 120000 / 120000 · within"]
  D["3-4. 멈췄다가 되살리기<br/>docker stop → 연결 실패 HTTP 000<br/>docker start → 새 추적 ID로 다시 within"]
  A -->|"되는 앱은 어떻게 담겨 있나?"| B
  B -->|"이미지는 내 PC에만 있다<br/>→ 원본 ZIP을 서버로 보낸다"| C
  C -->|"운영하다 보면<br/>멈추는 일도 생긴다"| D
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef srv fill:#d9f2dd,stroke:#3a3,color:#111
  class A,B pc
  class C,D srv
```

파란 칸은 내 PC에서, 초록 칸은 EC2 서버에서 하는 일이다.

## 3-1. 내 PC에서 출장 요청 한 건 성공시키기

> 여기서 되는 것을 봐 둬야 서버에서 안 될 때 비교할 기준이 생긴다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  T["손님 = 내 PC 터미널<br/>curl로 질문 파일 request.json을 보낸다"] -->|"① 요청 POST /ask<br/>18082 → 8000"| K["주방 = 컨테이너 안의 출장 도우미<br/>요청마다 추적 ID를 새로 만든다"]
  K -->|"② 응답"| R["나온 음식 = 응답<br/>200 · x-request-id · 본문의 판정"]
  K -->|"③ 로그 한 줄"| L["주방 장부 = 로그<br/>trace_id · status · route"]
  R --> M{{"번호가 같으면 같은 요청이다<br/>x-request-id = trace_id"}}
  L --> M
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef app fill:#e8d9ff,stroke:#73c,color:#111
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  class T pc
  class K,R,L app
  class M chk
```

### 이미지를 만들고 앱을 켠다

```powershell
docker version    # Client와 Server가 둘 다 나와야 한다
cd "$HOME\Downloads\KANT-Travel-Local-Practice"

# 이미지 만들기
docker buildx build --platform linux/amd64 --load -t kant-travel:practice ./app
$LASTEXITCODE     # 0이어야 빌드 성공이다

# 컨테이너 켜기 (교안에서는 한 줄. 줄 끝의 ` 는 다음 줄로 이어진다는 표시)
docker run --platform linux/amd64 --rm -d `
  --name kant-travel-practice `
  -p 127.0.0.1:18082:8000 `
  -e TRAVEL_DATASET=ch08 `
  kant-travel:practice
docker ps --filter name=kant-travel-practice    # STATUS가 Up인지
```

| 명령의 부분 | 하는 일 |
| --- | --- |
| `docker buildx build` | 레시피(Dockerfile)대로 이미지를 만든다 |
| `--platform linux/amd64` | 나중에 쓸 EC2와 같은 CPU 종류로 맞춘다 |
| `--load` | 만든 이미지를 내 PC의 Docker 목록에 넣는다 |
| `-t kant-travel:practice` | 이미지에 이름표(이름:태그)를 붙인다 |
| `./app` | 재료가 든 폴더. `COPY`는 이 안의 파일만 가져온다 |
| `docker run -d` | 이미지로 **새** 컨테이너를 만들어 뒤에서 켠다 |
| `--rm` | 멈추면 컨테이너를 자동으로 지운다 |
| `--name kant-travel-practice` | 컨테이너에 이름을 붙인다(하이픈) |
| `-p 127.0.0.1:18082:8000` | 내 PC의 18082로 온 요청을 컨테이너의 8000으로 넘긴다 |
| `-e TRAVEL_DATASET=ch08` | 어떤 출장 자료로 시작할지 알려 준다 |
| 맨 끝의 `kant-travel:practice` | 어떤 이미지로 켤지 고른다(콜론) |

- 외부 모델을 부르지 않는 **재생 모드**라 모델 키가 필요 없다. 첫 빌드에는 기본 이미지와 패키지를 내려받을 인터넷이 필요하다.

### 준비와 질문에 200을 받는다

```powershell
# 준비됐는지 묻기 (GET)
curl.exe --noproxy 127.0.0.1 -sS -i http://127.0.0.1:18082/readyz
# 200 · {"ready":true,"dataset":"ch08","mode":"replay"}

# 질문 파일을 건네며 처리해 달라고 하기 (POST). 똑같이 두 번 보낸다
curl.exe --noproxy 127.0.0.1 -sS -i `
  -H "Content-Type: application/json" `
  --data-binary "@app/request.json" `
  http://127.0.0.1:18082/ask
# 헤더: 200 · x-request-id: da5aaaa2…
# 본문: C09 · BOOK-003 · night_krw 120000 · night_limit_krw 120000 · within
```

- **200은 "처리했다"는 뜻이지 "예약해도 된다"가 아니다.** 판정은 본문의 두 금액과 `verdict`에서 읽는다.
- 요금 120,000원은 한도와 **같아서** `within`(한도 이내)이다. 120,001원이면 `preapproval`(사전 승인 필요)이다. 남의 예약이면 200이어도 `denied` · `no_amount`이고, 0원으로 읽지 않는다.
- Up은 프로세스가 돈다는 뜻일 뿐이라 준비됐는지는 `/readyz`로 따로 묻는다. 실패하면 `/readyz`만 다시 보낸다. `/ask`는 앱이 이미 처리했을 수 있어 자동으로 재시도하지 않는다.
- Windows PowerShell에서는 `curl`이 아니라 `curl.exe`라고 쓴다. `@`는 뒤의 파일을 읽어 보내라는 뜻이다.

### 두 번의 C09를 로그 두 줄에 연결한다

```powershell
docker logs --tail 20 kant-travel-practice
# {"trace_id": "8da7b7e5…", "status": 200, "route": "/readyz"}
# {"trace_id": "da5aaaa2…", "status": 200, "route": "/ask"}       첫 질문
# {"trace_id": "ad3d8e55…", "status": 200, "route": "/ask"}       둘째 질문

docker stop kant-travel-practice    # 로그를 본 뒤에 멈춘다
```

- 응답 헤더의 `x-request-id`와 로그의 `trace_id`가 같으면 같은 요청이다. 두 질문이 같은 초에 처리되기도 하니 시각이 아니라 **ID**로 잇는다.
- `C09`(`request_id`)는 사례 번호라 두 번 다 같고, 추적 ID는 호출할 때마다 새로 붙는다.
- 로그에는 추적 ID · 상태 · 경로만 있고 금액이 없다. 그래서 판정은 본문에서, 기록은 로그에서 찾는다.
- `--rm`으로 켰으니 멈추면 로그도 함께 사라진다.

## 3-2. 출장 도우미를 Docker 이미지로 만들기

> 소스만 복사하면 설치한 패키지와 설정이 따라가지 않아 "내 PC에서는 되는데요"가 생긴다. 그래서 환경까지 한 상자에 담는다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  D["레시피 = Dockerfile<br/>FROM → 목록 COPY → RUN 설치 → 코드 COPY → CMD"] -->|"docker build<br/>패키지는 이때 설치"| I["밀키트 = 이미지 kant-travel:practice<br/>Python 3.12 + 패키지 + 우리 코드"]
  I -->|"docker run<br/>설정과 포트는 이때"| A["한 끼 A = 컨테이너<br/>지워도 이미지는 남는다"]
  I -->|"docker run"| B["한 끼 B = 컨테이너<br/>컨테이너 ID가 A와 다르다"]
  classDef rec fill:#fff3c4,stroke:#c90,color:#111
  classDef img fill:#e8d9ff,stroke:#73c,color:#111
  classDef run fill:#dbe9ff,stroke:#36c,color:#111
  class D rec
  class I img
  class A,B run
```

### Dockerfile을 읽는다

```dockerfile
# [준비할 일] docker build 때 위에서부터 실행된다 (핵심 줄만 옮김)
FROM python:3.12-slim
WORKDIR /app
# 설치 목록을 코드보다 먼저 복사한다. 코드만 고치면 설치한 층은 다시 쓴다(캐시)
COPY requirements.txt .
RUN python -m pip install --no-cache-dir -r requirements.txt
COPY service.py plans.json request.json ./
# 앱을 돌릴 사용자 번호. 이 사용자가 파일을 읽을 수 있어야 한다(3-3)
USER 10001:10001
# 쓰는 포트를 적어 두기만 한다. 실제로 잇는 것은 docker run의 -p
EXPOSE 8000
# [시작할 일] docker run 때 실행된다
CMD ["python", "-m", "uvicorn", "service:app", "--host", "0.0.0.0", "--port", "8000"]
```

| 빠진 것 | 오류에 보이는 말 | 고칠 곳 |
| --- | --- | --- |
| 패키지 | `No module named 'langchain'` | 빌드 — Dockerfile의 `RUN` |
| 설정 | `TRAVEL_DATASET=ch08 설정이 필요합니다.` | 실행 — `docker run`의 `-e` |

- `service.py`는 설정 검사(8\~9행)가 패키지를 부르는 줄(11행)보다 먼저다. 설정을 고친 뒤 패키지 오류가 나왔다면 한 단계 나아간 것이다.
- 비밀 값은 이미지에 남는 `ENV`가 아니라 실행할 때 `-e`로 넣는다.

### 두 목록에서 이미지와 실행의 이름을 찾는다

| 구분 | 이미지 (밀키트) | 컨테이너 (한 끼 = 실행) |
| --- | --- | --- |
| 목록 | `docker image ls` | `docker ps` (`-a`는 멈춘 것까지) |
| 이름 | `kant-travel:practice` (콜론) | `kant-travel-practice` (하이픈) |
| ID | 다시 빌드하면 바뀔 수 있다 | `docker run`을 할 때마다 새로 생긴다 |

```powershell
# 이미지: 대상(linux/amd64)과 ID
docker image inspect kant-travel:practice --format '{{.Os}}/{{.Architecture}}'
docker image inspect kant-travel:practice --format '{{.Id}}'
# 컨테이너: 쓴 이미지의 ID, 이어진 포트
docker container inspect kant-travel-practice --format '{{.Image}}'
docker port kant-travel-practice    # 8000/tcp -> 127.0.0.1:18082
```

- 태그는 옮겨 붙일 수 있는 이름표다. 같은 이미지인지는 이름이 아니라 **ID**로 본다. 모두 `CACHED`로 다시 빌드해도 빌드 기록이 달라져 이미지 ID가 바뀔 수 있다.
- PC의 파일을 고치면 다시 빌드해야 반영된다. 이때 이름표만 새 이미지로 옮겨 가고, **켜져 있던 컨테이너는 옛 이미지를 그대로 쓴다.**

### 중지 뒤에도 남는 것을 확인한다

- 멈추면 컨테이너는 `docker ps -a`에서도 사라지고(`--rm`), 이미지는 `docker image ls`에 남는다. 그래서 `docker start`가 아니라 `docker run`으로 다시 켠다.
- 같은 이미지로 A와 B를 차례로 켜 보면 **컨테이너 ID와 추적 ID는 다르고, 쓴 이미지 ID와 판정은 같다.** A가 켜진 채 같은 이름으로 B를 켜면 `Conflict … already in use`로 막힌다.
- 이미지 지우기(교안 밖 보충): `docker image rm <이미지 ID>`는 고른 것만 지운다(ID는 앞 몇 글자만 써도 된다). `docker image prune`은 이름표 없는 것만 지우고, `-a`를 붙이면 컨테이너가 쓰지 않는 이미지를 **모두** 지운다. `kant-travel:practice`는 4장에서 쓰니 남긴다.

## 3-3. 같은 버전을 EC2에서 실행하기

> 내 PC에서 만든 이미지는 서버에 없다. 이미지째 옮기는 것은 4장이고, 3장에서는 재료(원본 ZIP)를 보내 서버에서 같은 레시피로 다시 만든다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  subgraph EC["서울 EC2"]
    direction TB
    T2["EC2 셸에서 친 curl"] -->|"127.0.0.1:18083"| E1["서버의 출장 도우미<br/>18083 → 컨테이너 8000"]
  end
  subgraph PC["내 PC"]
    direction TB
    T1["PC 터미널에서 친 curl"] -->|"127.0.0.1:18082"| P1["PC의 출장 도우미<br/>18082 → 컨테이너 8000"]
    T1 -.-x|"127.0.0.1:18083"| P2["내 PC의 빈 번호<br/>서버로 가지 않는다"]
  end
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef srv fill:#d9f2dd,stroke:#3a3,color:#111
  classDef bad fill:#ffdede,stroke:#c33,color:#111
  class T1,P1 pc
  class T2,E1 srv
  class P2 bad
```

- `127.0.0.1`은 **명령을 친 컴퓨터 자신**이다. Session Manager에서 친 `curl`은 EC2가, 브라우저 주소창은 내 PC가 보낸다.
- PC에서 18083이 안 열리는 것은 정상이다. 서버의 포트를 밖에 열지 않는다.

### 서버에 Docker를 준비한다

```bash
uname -m                              # x86_64
command -v docker                     # 아무것도 안 나오면 설치 전이다
sudo dnf install -y docker            # 없을 때만 설치한다
sudo systemctl enable --now docker    # 지금 켜고, 서버를 다시 켜도 켜지게
systemctl is-active docker            # active
sudo docker version                   # Client와 Server 둘 다
ss -ltn 'sport = :18083'              # 제목만 나오면 빈 포트
```

- **설치 → 실행 → 연결은 따로 확인한다.** `command -v`는 설치, `is-active`는 엔진이 도는지, `docker version`의 Server는 명령이 엔진에 닿는지를 보여 준다.
- 서버의 기본 사용자는 Docker 엔진을 직접 부를 권한이 없어서 `sudo`를 붙인다.

### 원본 검사값을 확인하며 ZIP을 옮긴다

브라우저 터미널에는 파일을 올리기 어렵다. 그래서 PC에서 ZIP을 **글자로 바꿔**(Base64) 붙여 넣고, 서버에서 다시 파일로 되돌린다.

```powershell
# 내 PC: 원본 ZIP이 있는 폴더에서
$file = '.\KANT-Travel-Local-Practice.zip'
$result = Get-FileHash -LiteralPath $file -Algorithm SHA256
$result.Hash.ToLowerInvariant()    # 31549664…ee2c68
# 이어서 교안의 블록 → 검사값이 맞을 때만 글자로 바꿔 클립보드에 담고 Ready: 를 보여 준다
```

```bash
# EC2 셸: 빈 작업 폴더를 만들고 클립보드 내용을 한 번 붙여 넣는다
mkdir -p "$HOME/kant-lab"
work=$(mktemp -d "$HOME/kant-lab/travel.XXXXXXXX") && cd "$work"
# base64 -d 로 src.zip을 되돌리고 sha256sum -c 로 확인 → src.zip: OK
wc -c src.zip       # 10162
sha256sum src.zip   # PC에서 본 값과 64자리 전체가 같아야 한다
```

- **SHA-256은 파일 내용의 지문이다.** 크기가 같아도 내용은 다를 수 있으니 64자리 전체를 비교한다. 다시 압축하면 값이 달라지므로 받은 원본을 그대로 쓴다.
- `Ready:`가 없으면 붙여 넣지 않는다. `FAILED`면 풀지 않고 새 빈 폴더에서 다시 받는다.

### 푼 파일의 권한을 확인한다

```bash
(umask 022; python3 -m zipfile -e src.zip .)    # 괄호 안에서만 권한 설정을 바꾼다
cd KANT-Travel-Local-Practice
ls -ld app app/common    # drwxr-xr-x (755)
ls -l app/service.py     # -rw-r--r-- (644)
```

- 앱은 컨테이너 안에서 **10001번 사용자**로 돈다. 이 사용자가 폴더에 들어가고(755) 파일을 읽을(644) 수 있어야 한다. 소스가 600이면 빌드는 끝나도 앱이 `PermissionError`로 꺼진다.
- 바깥 작업 폴더는 700이라 서버의 다른 일반 사용자가 못 들어온다. 권한을 전부 열어서 고치지 않는다.

### 서버에서 같은 요금과 한도를 확인한다

```bash
sudo docker build -t kant-travel:practice ./app
sudo docker run -d --name kant-travel-practice \
  -p 127.0.0.1:18083:8000 \
  -e TRAVEL_DATASET=ch08 \
  kant-travel:practice

# 준비 확인: 읽기만 하는 요청이라 재시도해도 된다
curl --noproxy 127.0.0.1 --retry 15 --retry-delay 1 \
  --retry-all-errors --retry-connrefused \
  -fsS -i http://127.0.0.1:18083/readyz

# 질문은 한 번만 보내고 로그에서 찾는다
curl --noproxy 127.0.0.1 -sS -i \
  -H 'Content-Type: application/json' \
  --data-binary @app/request.json \
  http://127.0.0.1:18083/ask
sudo docker logs --tail 20 kant-travel-practice
```

| 비교할 것 | 내 PC(3-1) | EC2(3-3) |
| --- | --- | --- |
| 바깥 포트 → 컨테이너 | 18082 → 8000 | 18083 → 8000 |
| `--rm` | 있음 | **없음.** 3-4에서 같은 컨테이너를 다시 켠다 |
| 사례 · 근거 · 요금/한도 · 판정 | C09 · BOOK-003 · 120000/120000 · `within` | **같아야 한다** |
| 추적 ID · 컨테이너 ID | 각자의 값 | **달라야 한다** |

- 판정이 같다고 이미지까지 같은 것은 아니다. 같은 원본으로 두 컴퓨터가 따로 빌드했다. 이미지가 같은지는 4장에서 다이제스트로 확인한다.

## 3-4. 컨테이너를 다시 시작하고 로그 확인하기

> 서버를 운영하면 앱이 멈추는 일이 생긴다. 일부러 멈춰 보고 같은 컨테이너를 되살린다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["A. 가게도 주방도 열림<br/>EC2 켜짐 · 컨테이너 running<br/>질문 → 200 · within · 로그 한 줄 늘어남"] -->|"주방만 닫기<br/>docker stop"| B["B. 가게는 열렸는데 주방만 멈춤<br/>EC2 켜짐 · 컨테이너 exited<br/>질문 → HTTP 000 · 종료값 7 · 로그 그대로"]
  B -->|"같은 주방 다시 열기<br/>docker start"| C["C. 같은 주방이 다시 열림<br/>EC2 켜짐 · 컨테이너 running<br/>질문 → 200 · within · 로그 한 줄 늘어남"]
  classDef ok fill:#d9f2dd,stroke:#3a3,color:#111
  classDef bad fill:#ffdede,stroke:#c33,color:#111
  class A,C ok
  class B bad
```

같은 질문을 세 번 보내지만 로그는 **두 건**이다. B는 앱에 닿지 못했다.

### 정상일 때 값을 남긴다 (A)

```bash
# 컨테이너 ID · 상태 · 시작 시각
sudo docker inspect \
  --format '{{.Id}} {{.State.Status}} {{.State.StartedAt}}' \
  kant-travel-practice
# /readyz 200 확인 → 질문 A 한 번 (3-3과 같은 명령)
sudo docker logs --timestamps --tail 20 kant-travel-practice
```

- A가 정상이어야 B와 C를 비교할 수 있다. 로그 시각 끝의 `Z`는 세계 표준시(UTC)라 한국 시각은 9시간을 더한다.

### 중지 중 실패를 본다 (B)

```bash
sudo docker stop kant-travel-practice
sudo docker ps -a --filter name=kant-travel-practice    # Exited로 남아 있다

# 멈춘 앱에 한 번 묻는다
curl --noproxy 127.0.0.1 -sS -i --connect-timeout 3 --max-time 5 \
  -w '\nHTTP %{http_code}\n' \
  -H 'Content-Type: application/json' \
  --data-binary @app/request.json \
  http://127.0.0.1:18083/ask
printf 'curl exit = %s\n' "$?"    # HTTP 000 · curl exit = 7
```

| 보이는 값 | 뜻 |
| --- | --- |
| HTTP 000 · 종료값 7 | **연결을 맺지 못했다.** 추적 ID도 새 로그도 없다 |
| HTTP 000 · 종료값 28 | 정한 시간 안에 끝나지 않았다 |
| HTTP 422 · 오류 이름 | 앱이 받아서 입력이 안 맞는다고 **답했다** |
| HTTP 200 · 본문 | 앱이 처리했다. 판정은 본문에서 읽는다 |

- 000은 서버가 보낸 코드가 아니라 curl이 응답 코드를 못 받았다는 표시다. HTTP 코드는 **앱의 답**, 종료값(`$?`)은 **curl 명령의 결과**다.

### 복구 후 새 요청을 확인한다 (C)

```bash
sudo docker start kant-travel-practice
# docker inspect로 ID · 상태 · 시작 시각을 다시 본다 → /readyz 200 → 질문 C 한 번

# C의 X-Request-ID 값을 넣어 로그에서 찾는다
read -r -p 'X-Request-ID: ' trace
sudo docker logs --timestamps --tail 100 kant-travel-practice 2>&1 \
  | grep -F -- "$trace"
```

| A와 비교할 값 | C | 뜻 |
| --- | --- | --- |
| 컨테이너 ID | 같음 | 새로 만든 것이 아니라 **그** 컨테이너다 |
| 시작 시각 | 늦어짐 | 멈췄다가 다시 켰다 |
| 두 금액과 판정 | 같음 | 답이 그대로다 |
| 추적 ID | 새 번호 | 복구 뒤에 처리한 새 요청이다 |

- **복구는 "켜졌다"가 아니라 같은 질문에 같은 판정과 새 로그가 나온 것이다.**
- `docker start`는 멈춰 둔 컨테이너를 켜고, `docker run`은 새로 만든다. 같은 이름이 남아 있으면 `run`은 충돌한다. `docker restart`는 멈춘 동안(B)을 볼 수 없어 쓰지 않는다.

### 서버를 직접 중지한다

1. 컨테이너 중지: `sudo docker stop kant-travel-practice` → `ps -a`에 Exited
2. Session Manager에서 세션 종료
3. EC2 콘솔에서 내 서버 **인스턴스 중지** → 같은 ID가 **중지됨**으로 바뀌는 것까지 확인. 종료는 누르지 않는다
4. 콘솔과 포털 로그아웃

- 컨테이너를 멈추거나 세션을 닫아도 **서버는 켜져 있다.** 중지해도 디스크 비용은 남는다.
- `stop`은 멈춤, `rm`은 삭제다. 컨테이너를 지우면 로그와 그 안에서 만든 파일도 사라진다. 오래 남길 데이터는 볼륨이나 바깥 저장소에 둔다.
- 4장까지 남길 것: PC의 원본 ZIP · 푼 폴더 · 이미지, EC2의 작업 폴더 · 이미지 · 중지한 컨테이너.

## 확인 문제

**1.** 출장 도우미가 `POST /ask`에 200으로 답했다. 이 숫자만으로 말할 수 있는 것은?

① 예약이 한도 안이다 ② 추가 승인이 필요 없다 ③ 앱이 요청을 처리했다 ④ 외부 모델이 답을 만들었다

<details>
<summary>정답</summary>

③. 남의 예약이라 거절(`denied`)됐을 때도 200이다. 판정은 본문의 두 금액과 `verdict`에서 읽는다. (3-1)

</details>

**2.** `TRAVEL_DATASET=ch08 설정이 필요합니다.`가 나와서 `-e`를 넣었더니 이번에는 `No module named 'langchain'`이 나왔다. 맞는 해석은?

① 설정을 다시 빼야 한다 ② 내 PC에 langchain을 설치한다 ③ 질문 파일이 잘못됐다 ④ 설정은 해결됐고, 이미지의 패키지 설치 단계를 볼 차례다

<details>
<summary>정답</summary>

④. 설정 검사가 먼저이고 패키지는 그다음이다. 컨테이너는 이미지 안의 패키지를 쓰므로 내 PC에 설치해도 소용없다. (3-2)

</details>

**3.** 이미지 하나로 컨테이너 A를 켰다가 멈추고, 같은 이름으로 B를 새로 켰다(`--rm` 사용). 맞는 것은?

① 컨테이너 ID는 다르고, 각자 쓴 이미지 ID는 같다 ② 이름이 같으므로 컨테이너 ID도 같다 ③ 이미지 ID도 새로 바뀐다 ④ A의 로그를 B에서 이어서 볼 수 있다

<details>
<summary>정답</summary>

①. `docker run`을 할 때마다 새 컨테이너가 생긴다. A는 멈출 때 로그와 함께 지워졌고 이미지는 그대로다. (3-2)

</details>

**4.** EC2에서 출장 도우미가 18083번에 켜져 있다. 내 PC 터미널에서 `127.0.0.1:18083`을 불렀더니 연결이 거절됐다. 먼저 할 일은?

① 보안 그룹에 18083 인바운드를 연다 ② EC2 셸에서 같은 주소를 불러 본다 ③ 서버를 새로 만든다 ④ 포트를 8000으로 바꿔 부른다

<details>
<summary>정답</summary>

②. PC에서 부른 `127.0.0.1`은 PC 자신이라 서버에는 가지도 않았다. 이 결과만으로 서버 고장이라고 하거나 포트를 밖에 열 이유는 없다. (3-3)

</details>

**5.** 앱을 멈춘 뒤 질문했더니 `HTTP 000`, `curl exit = 7`이 나왔다. 맞는 설명은?

① 앱이 000이라는 오류 코드를 돌려줬다 ② 준비된 질문이 아니라서 거절됐다 ③ 연결을 맺지 못해 응답 코드를 받지 못했다 ④ 정한 시간이 지났다

<details>
<summary>정답</summary>

③. ②라면 422가 오고, ④라면 종료값이 28이다. 앱에 닿지 못했으니 새 로그도 없다. (3-4)

</details>

**6. (서술형)** "앱을 껐다 켰더니 복구됐다"를 증명하려면 무엇을 보여 줘야 할까?

<details>
<summary>정답</summary>

⑴ 컨테이너 ID는 A와 같고 시작 시각은 늦어졌다. ⑵ `/readyz`가 200이다. ⑶ 같은 질문의 두 금액과 판정이 A와 같다. ⑷ 새 추적 ID로 `/ask` 200 로그 한 줄을 찾았다. 켜졌다는 것이나 200만으로는 부족하다. (3-4)

</details>
