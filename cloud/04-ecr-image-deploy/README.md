# 4장. 배포할 버전과 접근 권한 관리하기

> 클라우드 인프라 4장 학습 기록. 3장에서는 같은 원본을 PC와 서버에서 두 번 빌드했다. 4장에서는 **한 번 만든 이미지를 ECR(이미지 창고)에 올리고**, 서버가 그 버전을 그대로 받아 실행하게 한다.
> 강의 PPT와 교안 Notion(4-1 \~ 4-4) 기준이다. 명령은 교안 블록의 핵심 줄만 옮겼다. 주소는 교안의 연습용 주소이고, 출력 값은 교안 예시다.
>
> 4장의 한 문장: **이름표(태그)로 부르고, 내용 지문(다이제스트)으로 맞춰 보고, 로그로 누가 답했는지 확인한다.**

## 진행 상황

| 항목 | 상태 |
| --- | --- |
| 4-1 \~ 4-4 내용 | 📘 정리 |
| 이름표 붙이기 · push · ECR에서 다이제스트 다시 읽기(4-2) | ✅ 내 PC에서 직접 |

## 큰 흐름 — 4-1부터 4-4까지

**4장의 질문:** 서버가 실행하는 이미지가 PC에서 보낸 바로 그 버전인지 어떻게 확인할까? → **세 곳(PC · ECR · EC2)의 다이제스트가 같고, 그 이미지로 켠 컨테이너의 로그에 내 추적 ID가 있으면 된다.**

| 강의 | 어디서 | 마쳤는지 확인하는 방법 |
| --- | --- | --- |
| **4-1** ECR 저장소와 이미지 주소 읽기 | 내 PC (EC2는 중지) | 내 저장소의 태그를 조회하고, 안 쓴 이름 하나를 후보로 고름 |
| **4-2** 첫 배포 버전을 저장소에 올리기 | 내 PC (EC2는 중지) | PC와 ECR의 다이제스트를 따로 읽어 `MATCH` |
| **4-3** 내 서버가 이미지를 읽을 수 있는지 확인하기 | EC2의 Session Manager | 내 경로는 성공, 점검용 경로는 거부, 받은 값도 같음 |
| **4-4** 지정된 이미지로 다시 배포하기 | EC2의 Session Manager | 새 컨테이너의 로그에서 내 추적 ID를 찾고, 직접 서버 중지 |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["4-1. 창고 주소 읽기<br/>레지스트리 / 저장소 경로 : 태그<br/>aws ecr list-images → 새 태그 후보 하나"]
  B["4-2. 창고에 넣기<br/>docker tag → docker push 한 번<br/>PC 지문 = ECR 지문 → MATCH"]
  C["4-3. 서버가 꺼내 오기<br/>서버 역할로 docker pull<br/>ECR 지문 = EC2 지문"]
  D["4-4. 그대로 켜고 확인하기<br/>docker run --pull=never …@sha256:…<br/>응답의 X-Request-ID = 새 로그의 trace_id"]
  A -->|"어디에, 어떤 이름으로<br/>넣을지 정했다"| B
  B -->|"옮기는 것은<br/>주소 · 태그 · 다이제스트뿐"| C
  C -->|"받았다고<br/>실행된 것은 아니다"| D
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef srv fill:#d9f2dd,stroke:#3a3,color:#111
  class A,B pc
  class C,D srv
```

파란 칸은 내 PC에서, 초록 칸은 EC2 서버에서 하는 일이다.

- 3장은 같은 소스를 PC와 EC2에서 **두 번 빌드**했다. 그사이 기본 이미지나 패키지가 바뀌면 다른 이미지가 나올 수 있다. 4장은 **한 번 빌드한 것을 그대로 옮긴다.**
- **비유:** ECR은 밀키트 창고, 저장소는 내 선반, 태그는 이름표, 다이제스트는 내용 지문, 역할은 출입증이다.

## 4-1. ECR 저장소와 이미지 주소 읽기

> **왜 하나:** 주소의 한 칸만 잘못 읽어도 다른 저장소가 된다. 올리기 전에 어디로 가는지부터 읽는다. 이 강은 조회만 한다.
>
> **가능해지는 것:** 주소를 창고 · 선반 · 이름표로 나누고, 새 태그를 근거 있게 고른다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  U["연습용 주소 한 줄<br/>registry.example.invalid/class/travel:ch04-v1"]
  U -->|"첫 슬래시 앞"| R["창고 = 레지스트리<br/>registry.example.invalid"]
  U -->|"첫 슬래시 뒤 전부"| P["내 선반 = 저장소 경로<br/>class/travel"]
  U -->|"콜론 뒤"| T["이름표 = 이미지 태그<br/>ch04-v1"]
  R --> L["Docker 로그인<br/>창고까지만"]
  P --> N["AWS CLI의 --repository-name<br/>선반만"]
  R --> URI["저장소 URI<br/>창고 + 선반"]
  P --> URI
  URI --> PS["올릴 때 push<br/>저장소 URI : 태그"]
  T --> PS
  URI --> PL["받을 때 pull<br/>저장소 URI @ sha256:…"]
  classDef part fill:#fff3c4,stroke:#c90,color:#111
  classDef use fill:#dbe9ff,stroke:#36c,color:#111
  classDef whole fill:#e8d9ff,stroke:#73c,color:#111
  class R,P,T part
  class L,N,PS,PL use
  class U,URI whole
```

### 주소를 첫 슬래시에서 나눈다

- **첫 슬래시 앞은 레지스트리, 뒤는 끝까지 저장소 경로다.** 마지막 단어 `travel`만 떼면 다른 저장소가 된다.
- 같은 계정과 리전을 쓰는 동료와는 레지스트리가 같다. 사람을 나누는 것은 그 뒤의 경로다.
- 브라우저의 `https://` 링크는 콘솔을 여는 주소다. Docker에는 안내로 받은 저장소 URI를 넣는다.
- 이미지 태그는 버전 이름이다. 2장의 `Owner` 같은 AWS 자원 태그(키와 값)와는 다르다.
- 실제 주소의 앞 숫자는 AWS 계정 번호라 공개하지 않는다.

### 콘솔에서는 빨간 경고부터 읽는다

서울 리전 → ECR → 프라이빗 레지스트리 → 리포지토리 → 내 저장소 → **이미지** 탭. '생성'은 누르지 않는다.

| 요청 | 보여 달라는 것 | 비유 |
| --- | --- | --- |
| `DescribeRepositories` | 계정의 저장소 목록 | 창고 전체 재고표 |
| `DescribeImages` | 내 저장소의 이미지 정보 | 내 선반의 상자 상세 |
| `ListImages` (TAGGED) | 내 저장소에서 태그가 붙은 이미지 | 내 선반의 이름표만 |

- 동작마다 권한이 따로다. 전체 목록이 거부돼도 내 저장소는 읽을 수 있다.
- **경고와 '활성 이미지 없음'이 함께 보이면 0개가 아니라 미확인이다.** 조회에 성공했을 때만 개수를 말한다.

### 터미널의 역할을 대조한다

브라우저에서 역할을 골랐다고 터미널까지 바뀌지는 않는다.

```powershell
aws --version     # aws-cli/2.  (aws login을 쓰려면 2.32.0 이상)
docker version    # Client와 Server가 둘 다 나와야 한다

# 수업에서 aws login을 안내받았고 로그인이 필요할 때만
$prof = '수업용 프로필 이름'
aws configure set region ap-northeast-2 --profile $prof
aws login --region ap-northeast-2 --profile $prof
$env:AWS_PROFILE = $prof

# 저장소 URI를 첫 슬래시에서 둘로 나누고, 지금 누구로 요청하는지 묻는다
$region = 'ap-northeast-2'
$uri = (Read-Host 'Private repository URI').Trim()
$registry, $repo = $uri -split '/', 2
# 결과에 계정 번호가 보이니 화면 공유를 끄고 한다
aws sts get-caller-identity --region $region --output json --no-cli-pager
# 교안 블록은 역할 이름과 레지스트리까지 비교한다 → Role and registry match
```

- `Role and registry match`는 역할과 레지스트리만 본 결과다. **경로는 형식만 검사하므로** 첫 슬래시 뒤를 배정 안내와 눈으로 끝까지 비교한다.
- 창을 새로 열면 변수가 사라진다. 역할 대조부터 다시 한다.

### 태그를 조회하고 새 후보를 고른다

```powershell
aws ecr list-images --region $region --repository-name $repo `
  --filter tagStatus=TAGGED --query 'imageIds[].imageTag' `
  --output json --no-cli-pager
```

| 결과 | 뜻 | 다음 행동 |
| --- | --- | --- |
| `[]` | 조회 성공. 태그가 붙은 활성 이미지가 0개 | `ch04-v1`을 후보로 |
| `["ch04-v1"]` | 이미 쓴 이름 | `ch04-v2`를 후보로 |
| `AccessDenied` | 목록을 못 받음. **미확인** | 올리지 않고 작업 이름과 시각을 튜터에게 |
| `RepositoryNotFoundException` | 이 리전과 경로에 저장소가 없음 | 받은 주소를 다시 읽는다 |

- `[]`여도 이름 없는 이미지까지 없다는 뜻은 아니다(TAGGED 조건). 목록의 순서는 올린 순서가 아니다.
- **후보는 예약이 아니다.** 올리기 직전에 한 번 더 조회한다.

## 4-2. 첫 배포 버전을 저장소에 올리기

> **왜 하나:** 서버는 내 PC 안의 이미지를 볼 수 없다. 3장에서 확인한 이미지를 창고에 한 번 넣는다.
>
> **가능해지는 것:** 보낸 것과 저장된 것이 같다고 지문으로 말한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  subgraph PC["내 PC"]
    direction TB
    O["확인한 상자<br/>kant-travel:practice"] -->|"① docker tag<br/>이름만 하나 더"| X["같은 상자, 새 이름<br/>저장소 URI:ch04-v1"]
    M1["보낸 쪽 지문<br/>push 마지막 줄의 digest"]
  end
  subgraph EC["ECR · 내 선반"]
    direction TB
    S["저장된 상자 ch04-v1<br/>push가 끝나야 생긴다"] -->|"③ describe-images"| M2["받은 쪽 지문<br/>imageDigest"]
  end
  X -->|"② docker push<br/>linux/amd64 하나만"| S
  X -->|"push가 끝나면"| M1
  M1 --> K{{"두 값이 같으면 MATCH"}}
  M2 --> K
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef ecr fill:#ffe3c2,stroke:#d70,color:#111
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  class O,X,M1 pc
  class S,M2 ecr
  class K chk
```

| 태그 (이름표) | 다이제스트 (내용 지문) |
| --- | --- |
| 사람이 붙인다. 다른 이미지로 옮겨 붙을 수 있다 | 매니페스트 내용으로 계산한다(`sha256:` + 64자리) |
| **부를 때** 쓴다 | **맞춰 볼 때** 쓴다. 내용이 바뀌어야만 바뀐다 |

- **매니페스트**는 이미지 설정과 파일 층의 목록(밀키트 구성표)이고, 플랫폼마다 따로 있다.
- 수업용 저장소는 **태그 덮어쓰기 금지**다. 새 버전은 새 이름으로 올린다.

### 원본과 빈 이름을 확인한다

```powershell
docker-credential-ecr-login -v          # ECR 인증 도우미가 있나
docker image ls kant-travel:practice
docker image inspect kant-travel:practice --format '{{.Os}}/{{.Architecture}}'
docker image inspect kant-travel:practice --format '{{.Id}}'
docker push --help                      # --platform이 있나

# 후보 이름이 PC와 ECR 양쪽에서 비었나 (list-images는 4-1의 명령)
$tag = 'ch04-v1'
$target = "$($uri):$tag"
docker image ls --quiet $target         # 아무것도 안 나와야 한다

# 둘 다 비었을 때만 이름을 하나 더 붙인다
docker tag kant-travel:practice $target
docker image ls --quiet kant-travel:practice
docker image ls --quiet $target         # 두 ID가 같아야 한다
```

- 이미지 ID는 3장에서 C09를 통과한 그 이미지와 같아야 하고, 플랫폼은 `linux/amd64`여야 한다. push는 CPU 종류를 바꿔 주지 않는다.
- **`docker tag`는 내 PC 안의 일이다.** 상자가 두 개가 된 것도, ECR에 생긴 것도 아니다.
- `$tag`를 바꾸면 `$target` 줄도 다시 실행한다. 변수는 저절로 다시 계산되지 않는다.

### 이번 창에서만 쓸 인증을 준비한다

```powershell
# 지금 쓰는 Docker 엔진의 위치
$engine = (docker context inspect | ConvertFrom-Json |
  Select-Object -First 1).Endpoints.docker.Host
# 임시 설정 폴더를 만들고, 이 레지스트리는 ecr-login 도우미를 쓰라고 적는다
$cfg = Join-Path ([IO.Path]::GetTempPath()) ('travel-ecr-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $cfg | Out-Null
$settings = @{credHelpers=@{$registry='ecr-login'}} | ConvertTo-Json -Depth 3
Set-Content -LiteralPath (Join-Path $cfg 'config.json') `
  -Value $settings -Encoding Ascii
$env:AWS_ECR_DISABLE_CACHE = 'true'     # 토큰을 파일에 남기지 않는다
docker --host $engine --config $cfg image ls --quiet $target    # 같은 ID
```

- **인증 도우미**는 내 AWS 역할의 임시 인증을 Docker에 건네준다. 비밀번호나 장기 키를 파일에 적지 않는다.
- 평소 쓰던 Docker 설정은 건드리지 않는다. 정리할 때 `$cfg`가 필요하니 창을 닫지 않는다.

### 한 번만 보낸다

```powershell
docker --host $engine --config $cfg push --platform linux/amd64 $target
# ch04-v1: digest: sha256:d2e0a6bf… size: 2001
```

- 마지막 줄에서 `sha256:`부터 64자리 끝까지만 복사한다. `size`는 뺀다.
- `--platform`으로 하나만 보내려면 `docker version`의 Server API가 1.46 이상이어야 한다.
- `Layer already exists`는 그 층이 이미 창고에 있다는 뜻일 뿐, 다 올라갔다는 증거가 아니다.

### ECR에서 다시 읽어 비교하고 정리한다

```powershell
aws ecr describe-images --region $region --repository-name $repo `
  --image-ids "imageTag=$tag" --query 'imageDetails[0].imageDigest' `
  --output text --no-cli-pager

# 출처가 다른 두 값을 넣는다 → MATCH 또는 STOP
$sent = (Read-Host 'PC digest').Trim()      # push 마지막 줄
$saved = (Read-Host 'ECR digest').Trim()    # describe-images 결과
if ($sent -cmatch '^sha256:[0-9a-f]{64}$' -and $sent -ceq $saved) {
  'MATCH' } else { 'STOP' }

# 실패했어도 임시 설정은 지운다
Remove-Item -LiteralPath (Join-Path $cfg 'config.json')
[IO.Directory]::Delete($cfg)
aws logout --profile $prof    # aws login으로 들어왔을 때만
```

같은 앱을 두 번 빌드하면 값마다 결과가 다르다. **ECR과 맞춰 볼 것은 가운데 줄이다.**

| 값 | 무엇의 지문인가 | 다시 빌드했을 때(교안 예시) |
| --- | --- | --- |
| 이미지 인덱스 | 플랫폼별 매니페스트를 묶은 상위 목록 | 다름 |
| **linux/amd64 매니페스트** | 한 플랫폼의 설정과 파일 층 목록 | 같음 |
| 이미지 구성 | 실행 명령 · 환경 · 층 정보 | 같음 |

- PC의 로컬 이미지 ID는 저장 방식에 따라 인덱스 값일 수 있다. ECR 값과 달라도 실패가 아니다.
- 한쪽 값을 두 번 붙여 넣어도 `MATCH`가 나온다. 두 값은 **따로 읽어야** 증거가 된다.
- **전송이 끊기면 다시 보내지 말고 같은 태그부터 조회한다.** 이미 등록됐을 수 있다.

## 4-3. 내 서버가 이미지를 읽을 수 있는지 확인하기

> **왜 하나:** 내가 올릴 수 있다고 서버도 받을 수 있는 것은 아니다. 서버는 자기 출입증(인스턴스 역할)으로 요청한다.
>
> **가능해지는 것:** 서버가 내 것만 읽는다는 사실과, 같은 버전을 받았다는 사실을 보여 준다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  PC["내 PC = 납품 출입증<br/>개인 역할<br/>목록 읽기 ○ · 올리기 ○ · 결과 조회 ○"]
  EC["내 EC2 = 수령 출입증<br/>인스턴스 역할<br/>지정한 버전 받기 ○ · 목록 ✕ · 올리기 ✕"]
  MY["내 선반<br/>내 저장소"]
  CK["다른 선반<br/>수업에서 지정한 점검용 저장소"]
  PC -->|"① push"| MY
  MY -->|"② pull"| EC
  EC -.-x|"③ 읽기 → AccessDenied<br/>거부돼야 정상"| CK
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef srv fill:#d9f2dd,stroke:#3a3,color:#111
  classDef ecr fill:#ffe3c2,stroke:#d70,color:#111
  classDef bad fill:#ffdede,stroke:#c33,color:#111
  class PC pc
  class EC srv
  class MY ecr
  class CK bad
```

- **인증**은 "누구세요?", **권한 검사**는 "이 선반을 열어도 되나요?"이다. 로그인에 성공해도 거부될 수 있다.
- **최소 권한:** 서버는 받기만 하면 되니 올리는 권한을 주지 않는다.
- PC의 인증값은 서버로 옮기지 않는다. 역할의 인증은 유효 시간이 있는 **임시 인증**이고, 서버 것은 AWS가 새로 바꿔 준다.

### 서버의 역할과 인스턴스 ID를 대조한다

서버 읽기 허용과 점검용 경로 안내를 **둘 다** 받은 뒤에 내 EC2를 시작하고 Session Manager로 들어간다.

```bash
whoami                        # 서버 안의 운영체제 사용자
uname -m                      # x86_64
aws --version
systemctl is-active docker    # active
sudo docker version           # Server까지 응답

# 개인 설정을 읽지 않고 서버 역할로만 요청하는 함수
region=ap-northeast-2
server_aws() {
  env -i PATH="$PATH" HOME="$HOME" \
    AWS_CONFIG_FILE=/dev/null AWS_SHARED_CREDENTIALS_FILE=/dev/null \
    aws --region "$region" --no-cli-pager "$@"
}
server_aws sts get-caller-identity --query Arn --output text
# 교안 블록은 역할 이름과 인스턴스 ID를 비교한다 → Server role and instance match
```

- **콘솔의 개인 역할 · 셸 사용자(`whoami`) · 서버가 AWS에 요청하는 역할은 서로 다른 셋이다.**
- 여러 서버가 같은 역할을 쓸 수 있어 인스턴스 ID까지 맞춘다. 서버를 새로 만들었다면 튜터가 읽기 허용을 다시 확인해야 한다.

### 내 버전 한 건을 읽는다

```bash
read -r -p 'Private repository URI: ' uri    # 태그 없이
read -r -p 'Tag: ' tag
read -r -p 'PC digest: ' digest              # 4-2에서 대조한 전체 값
registry=${uri%%/*}                          # 첫 슬래시 앞
repo=${uri#*/}                               # 첫 슬래시 뒤 전부
# 교안 블록의 형식 검사 → Address and format checked

server_aws ecr batch-get-image --repository-name "$repo" \
  --image-ids "imageTag=$tag" \
  --query 'images[0].imageId.imageDigest' --output text
# PC digest와 같으면 → Manifest matches
```

- 서버는 이미 아는 버전 하나만 읽으면 되므로 목록 조회(`ListImages`)가 거부돼도 괜찮다.
- 아직 구성표(매니페스트)만 읽었다. 파일 층은 아래에서 pull할 때 받는다.
- **내 경로에서 `AccessDenied`가 나오면 문제다.** 멈추고 서버 역할과 인스턴스 ID를 다시 본다.

### 점검용 경로는 거부되는지 본다

같은 서버 · 역할 · 태그로 **경로만 바꿔** 바로 위의 `batch-get-image`를 보낸다. 튜터가 지정한 경로만 쓴다.

| 돌아온 결과 | 비유 | 판정 |
| --- | --- | --- |
| `BatchGetImage: AccessDenied` | 이 출입증으로는 못 여는 선반 | **통과** |
| `ImageNotFound` | 문은 열렸는데 그 상자가 없음 | 거부를 확인하지 못함. 멈추고 튜터에게 |
| `STOP: check the server session` | 출입증이 만료됨 | 판정할 수 없음. 4-3 처음부터 다시 |

- 내 경로의 성공과 점검용 경로의 거부를 **함께** 봐야 한다. 둘 다 거부라면 출입증이 아예 안 되는 것과 구별할 수 없다.

### 다이제스트로 받고 세 곳을 대조한다

```bash
ref="$uri@$digest"    # 태그가 아니라 다이제스트로 고정한다

# 괄호까지 통째로 실행한다. 인증 명령만 따로 치면 인증값이 화면에 나온다
(
  set -e; set -o pipefail
  auth=$(mktemp -d /dev/shm/travel-ecr.XXXXXXXX)    # 이번에만 쓸 설정 폴더
  trap 'sudo rm -f -- "$auth/config.json"; rmdir "$auth"' EXIT
  server_aws ecr get-login-password | sudo docker --config "$auth" login \
    --username AWS --password-stdin "$registry"
  sudo docker --config "$auth" pull --platform linux/amd64 "$ref"
)

# 서버에 남은 이미지의 플랫폼과 전체 참조
sudo docker image inspect --format '{{.Os}}/{{.Architecture}}' "$ref"
sudo docker image inspect \
  --format '{{range .RepoDigests}}{{println .}}{{end}}' "$ref" \
  | grep -Fx -- "$ref"
```

- `Login Succeeded`는 정문을 통과한 것뿐이다. 마지막의 `Digest:`와 `Status:`까지 봐야 받은 것이다.
- **PC의 push 마지막 줄 = ECR의 imageDigest = EC2의 Digest.** 셋이 끝까지 같아야 같은 버전을 전달했다고 말한다.
- 막힌 곳마다 볼 것이 다르다. `sudo docker version`이 실패하면 서버의 Docker를, `BatchGetImage`가 거부되면 인스턴스 역할과 경로를 본다. SSH 포트를 연다고 풀리지 않는다.

## 4-4. 지정된 이미지로 다시 배포하기

> **왜 하나:** 받았다 · 실행했다 · 답했다는 서로 다른 사실이다. 3장 컨테이너도 같은 답을 하므로 금액만 봐서는 누가 답했는지 모른다.
>
> **가능해지는 것:** 방금 배포한 컨테이너가 내 질문에 답했다는 것을 값으로 잇는다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["① 전달: 같은 상자가 왔나<br/>PC push digest = ECR imageDigest = EC2 RepoDigests<br/>세 값 모두 M"]
  B["② 실행: 그 상자로 만들었나<br/>받은 이미지의 .Id = 새 컨테이너의 .Image<br/>두 값 모두 L"]
  C["③ 응답: 그 한 끼가 나갔나<br/>응답의 X-Request-ID = kant-travel-ecr 로그의 trace_id<br/>두 값 모두 A"]
  D["마지막: 답이 맞나<br/>120000 ≤ 120000 → within"]
  A -->|"이 이미지로"| B
  B -->|"이 컨테이너가 남긴"| C
  C --> D
  classDef s1 fill:#ffe3c2,stroke:#d70,color:#111
  classDef s2 fill:#e8d9ff,stroke:#73c,color:#111
  classDef s3 fill:#d9f2dd,stroke:#3a3,color:#111
  classDef s4 fill:#fff3c4,stroke:#c90,color:#111
  class A s1
  class B s2
  class C s3
  class D s4
```

M · L · A는 긴 값에 붙인 별칭이다. **같은 줄의 값끼리만 비교한다.** M과 L은 종류가 다른 값이라 달라도 정상이다.

### 받아 둔 이미지와 빈 포트를 확인한다

```bash
# 3장 작업 폴더에서
pwd
cat app/request.json                             # C09
sudo docker ps -a --filter name=kant-travel      # practice는 Exited, ecr은 없음
sudo docker container inspect \
  --format '{{.Id}} {{.State.Status}}' kant-travel-practice
ss -ltn 'sport = :18083'                         # 제목만 나와야 한다
sudo docker ps                                   # 18083을 쓰는 다른 컨테이너도 없나

# 새 셸이면 uri와 digest를 다시 넣고 ref를 만든다
ref="$uri@$digest"
expected=$(sudo docker image inspect --format '{{.Id}}' "$ref")
# 교안 블록이 참조와 플랫폼까지 확인한다 → Local image verified
```

- 3장의 `kant-travel-practice`는 지우지 않고 멈춘 채로 둔다. 문제가 생기면 돌아갈 곳이다.
- 문(18083) 하나를 두 컨테이너가 같이 쓸 수 없다.
- `kant-travel-ecr`이 이미 있으면 새로 만들지 않는다. 같은 버전인지 확인하고 `sudo docker start`로 켠다.

### 다이제스트로 실행하고 이미지 ID를 대조한다

```bash
# 첫 배포 때 한 번만
sudo docker run --pull=never -d --name kant-travel-ecr \
  -p 127.0.0.1:18083:8000 \
  -e TRAVEL_DATASET=ch08 \
  "$ref"

# 받은 이미지로 켜졌나: 첫 줄 = $expected, 둘째 줄 = $ref
sudo docker inspect --format '{{.Image}}' kant-travel-ecr
sudo docker inspect --format '{{.Config.Image}}' kant-travel-ecr
# 교안 블록은 두 값을 비교한다 → Running image reference matches

sudo docker container inspect \
  --format '{{.Id}} {{.State.Status}}' kant-travel-ecr    # running
sudo docker port kant-travel-ecr    # 8000/tcp -> 127.0.0.1:18083
sudo docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' \
  kant-travel-ecr | grep '^TRAVEL_DATASET='
```

- `--pull=never`는 새로 내려받지 않고 **이미 받아 확인한 이미지만** 쓰라는 뜻이다.
- 포트와 환경 변수는 이미지에 들어 있지 않다. 새 컨테이너마다 다시 넣고, 빠지면 앱이 바로 꺼진다.
- 일치 문구는 무엇으로 켰는지만 말한다. 지금 도는지는 `running`으로 따로 본다.

### 질문을 보내고 새 로그에서 찾는다

```bash
# 준비 확인: 읽기만 하므로 재시도해도 된다
curl --noproxy 127.0.0.1 --retry 15 --retry-delay 1 \
  --retry-all-errors --retry-connrefused \
  -fsS -i http://127.0.0.1:18083/readyz

# C09는 한 번만 보낸다
curl --noproxy 127.0.0.1 -sS -i \
  -H 'Content-Type: application/json' \
  --data-binary @app/request.json \
  http://127.0.0.1:18083/ask

# 새 컨테이너의 로그에서 /ask 200과 내 추적 ID를 찾는다
sudo docker logs --timestamps --tail 20 kant-travel-ecr
```

| 내 추적 ID가 있는 로그 | 적을 수 있는 말 | 아직 적을 수 없는 말 |
| --- | --- | --- |
| `kant-travel-ecr` | 새 배포가 이 질문을 처리함 | 모든 질문에 정상 |
| `kant-travel-practice` | 이전 실행으로 서비스를 **복구**함 | 새 배포 성공 |

- 판정은 3장과 같아야 한다: C09 · BOOK-003 · POL-LODGE-01 · 120000/120000 · `complete` · `within`.
- 시작 직후 `curl: (56)`이 몇 줄 보여도 마지막이 200이면 정상이다.
- `/ask` 응답이 끊기면 다시 보내지 말고 로그부터 본다. 이미 처리했을 수 있다.

### 필요할 때만 되돌리고 서버를 중지한다

```bash
# 새 배포에 문제가 있을 때만: 새 실행을 멈추고, 포트가 비면 이전 실행을 켠다
sudo docker stop kant-travel-ecr
ss -ltn 'sport = :18083'
sudo docker start kant-travel-practice    # /readyz → C09 → 이 컨테이너의 로그

# 마칠 때: 켜져 있는 내 컨테이너 하나를 확인하고 멈춘다
sudo docker ps --no-trunc --format '{{.ID}}  {{.Names}}  {{.Ports}}'
sudo docker stop kant-travel-ecr
```

- **되돌린 것은 복구다. 서비스는 살아나도 새 배포는 미완료다.** 되돌리기 전에 실패한 버전 · 시각 · 로그를 남긴다.
- 질문만 422라면 배포가 아니라 보낸 파일부터 본다.
- 끝낼 때: 컨테이너 중지 → 세션 종료 → EC2 **인스턴스 중지** → **중지됨** 확인. 종료는 삭제라 누르지 않는다.
- 남길 것은 ECR 이미지, PC 원본 이미지, 중지한 컨테이너 두 개다. 디스크와 ECR 보관료는 조금씩 나간다.

## 확인 문제

**1.** 배정받은 저장소 URI가 `registry.example.invalid/course/blue/travel`이다. `aws ecr list-images`의 `--repository-name`에 넣을 값은?

① `travel` ② `registry.example.invalid` ③ `course/blue/travel` ④ `registry.example.invalid/course/blue/travel`

<details>
<summary>정답</summary>

③. 첫 슬래시 뒤는 끝까지 저장소 경로다. ②는 Docker가 로그인할 레지스트리, ④는 저장소 URI다. (4-1)

</details>

**2.** 내 저장소에서 태그를 조회했더니 `AccessDenied`가 나왔다. 기록할 말은?

① 이미지가 0개다 ② 개수는 미확인이다 ③ 저장소가 삭제됐다 ④ `ch04-v1`을 써도 된다

<details>
<summary>정답</summary>

②. 목록을 받지 못했으니 개수를 모른다. 오류 없이 `[]`가 나왔을 때만 "태그가 붙은 활성 이미지 0개"라고 적는다. (4-1)

</details>

**3.** `docker tag`를 했더니 PC 이미지 목록에 저장소 주소가 붙은 이름이 보인다. 맞는 설명은?

① ECR에도 같은 태그가 생겼다 ② PC에 이미지가 하나 더 복사됐다 ③ 이제 EC2에서 받을 수 있다 ④ 같은 이미지에 이름만 하나 늘었고 ECR은 그대로다

<details>
<summary>정답</summary>

④. 두 이름의 이미지 ID가 같다. ECR에는 `docker push`가 끝난 뒤에 생긴다. (4-2)

</details>

**4.** 점검용 경로에서 `ImageNotFound`가 나왔다. 어떻게 할까?

① 거부를 확인하지 못했으니 멈추고 튜터에게 알린다 ② 막혔으니 통과로 적는다 ③ 다른 학생의 경로로 다시 시험한다 ④ 점검용 저장소에 이미지를 올린다

<details>
<summary>정답</summary>

①. 문은 열렸는데 상자가 없다는 뜻일 수 있다. 통과는 `BatchGetImage: AccessDenied`일 때뿐이고, 내 경로의 성공과 함께 봐야 한다. (4-3)

</details>

**5.** EC2에서 받은 이미지의 다이제스트와 로컬 이미지 ID가 서로 다르다. 맞는 판단은?

① 잘못 받았으니 다시 받는다 ② ECR의 이미지가 바뀌었다 ③ 종류가 다른 값이라 서로 비교하지 않는다 ④ 플랫폼이 다르다

<details>
<summary>정답</summary>

③. 다이제스트는 PC · ECR · EC2끼리, 로컬 이미지 ID는 서버 안의 이미지와 컨테이너의 `.Image`끼리 비교한다. (4-4 그림)

</details>

**6. (서술형)** 새로 배포한 뒤 C09에 `within`이 나왔다. "새 배포가 답했다"고 말하려면 무엇을 더 보여 줘야 할까?

<details>
<summary>정답</summary>

⑴ PC · ECR · EC2의 다이제스트가 같다. ⑵ 받은 이미지 ID와 `kant-travel-ecr`의 `.Image`가 같다. ⑶ 응답 헤더의 `X-Request-ID`가 `kant-travel-ecr` 로그의 `/ask` 200 줄에 있다. 3장 컨테이너도 같은 앱이라 같은 답을 하므로 `within`만으로는 부족하다. (4-4)

</details>
