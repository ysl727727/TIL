# 5장. Terraform으로 실습 환경 다시 만들기

> 클라우드 인프라 5장 학습 기록. 2장에서는 콘솔을 클릭해 서버를 만들었다. 5장에서는 **같은 선택을 코드로 적고**, 무엇이 바뀔지 계획으로 읽은 뒤에 만들고, 이름을 바꾸고, 지운다.
> 강의 PPT와 교안 Notion(5-1 \~ 5-3, 5-4의 1 · 2절) 기준이다. 명령은 교안 블록의 핵심 줄만 옮겼고, 출력 값은 교안 예시다.
>
> 5장의 한 문장: **원하는 모습을 코드로 적고, 계획을 읽은 뒤 적용하고, 같은 서버인지는 ID로 확인한다.**

## 진행 상황

| 항목 | 상태 |
| --- | --- |
| 5-1 \~ 5-4(2절) 내용 | 📘 정리 |
| 팀 연습 서버 A 생성 → 이름 변경 → 삭제 | ✅ 실행자로 직접 |

## 큰 흐름 — 5-1부터 5-4까지

**5장의 질문:** 이름이 같으면 같은 서버일까? → **아니다. 이름은 바꿀 수 있는 문패이고, 같은 서버인지는 AWS가 준 ID로 판단한다.**

| 강의 | 비유 | 마쳤는지 확인하는 방법 |
| --- | --- | --- |
| **5-1** 콘솔에서 고른 서버 설정을 코드에서 찾기 | 설계도 읽기 | 2장에서 클릭한 값을 `main.tf`의 줄에서 찾음. 서버 0대 |
| **5-2** 적용 전에 변경 계획 읽기 | 견적서 읽기 | 추가 1 · 변경 0 · 삭제 0과 검사기 통과. 서버는 아직 0대 |
| **5-3** 연습용 서버를 만들고 콘솔에서 대조하기 | 시공과 문패 | A를 만들고 이름만 바꾼 뒤에도 세 ID가 그대로 |
| **5-4** 연습 환경을 정리하기 | 철거 | A의 종료, 볼륨, 기본 인터페이스를 각각 확인 |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["5-1. 설계도 읽기<br/>main.tf의 resource · data · count"]
  B["5-2. 견적서 받기<br/>terraform init → plan → create.tfplan<br/>1 to add, 0 to change, 0 to destroy"]
  C["5-3. 시공하고 현장 대조<br/>terraform apply → 서버 A<br/>phase=v2 → 이름만 바뀌고 ID는 그대로"]
  D["5-4. 철거하고 남은 것 확인<br/>phase=cleanup → A 삭제<br/>서버 · 볼륨 · 네트워크 인터페이스"]
  A -->|"무엇을 원하는지<br/>적혀 있다"| B
  B -->|"검토한 파일만<br/>적용한다"| C
  C -->|"지우기 전에<br/>세 ID를 적어 둔다"| D
  classDef read fill:#dbe9ff,stroke:#36c,color:#111
  classDef real fill:#ffe3c2,stroke:#d70,color:#111
  class A,B read
  class C,D real
```

파란 칸은 읽기만 하는 단계, 주황 칸은 실제 AWS가 바뀌는 단계다. 요금은 5-3의 첫 적용부터 나간다.

- **비유 하나로 끝까지 간다.** 코드 = 설계도, 상태 = 관리 장부, 실제 AWS = 현장, 계획 = 견적서.
- 4장의 이미지 다이제스트는 **무엇을 실행할지**(밀키트), 5장의 서버 코드는 **그것을 올릴 서버의 모습**(주방)이다. 둘은 따로 관리한다.
- 팀 연습 서버는 개인 서버와 달리 자동 중지가 없다. **만든 날 직접 지운다.** 그 시간이 없으면 만들지 않는다.

## 5-1. 콘솔에서 고른 서버 설정을 코드에서 찾기

> **왜 하나:** 콘솔에서 고른 값은 화면을 닫으면 기억에만 남는다. 코드로 적으면 읽고, 검토하고, 똑같이 다시 만들 수 있다(코드형 인프라, IaC).
>
> **가능해지는 것:** `main.tf`를 보고 어떤 서버가 몇 대 있어야 하는지 말한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  V["내가 넣는 값<br/>variable team · phase"]
  L["돌려 쓰는 메모<br/>locals ← lab.json"]
  D["이미 있는 것 조회만<br/>data"]
  R["만들고 관리할 서버<br/>resource aws_instance.practice"]
  O["끝나고 보여 줄 값<br/>output practice_id = 서버 ID"]
  E["원래 있던 서브넷 · 보안 그룹<br/>ID로 가리키기만 한다"]
  V -->|"phase가 대수와<br/>이름 끝을 정한다"| R
  L -->|"이미지 · 서브넷 · 태그"| R
  D -->|"우리 팀 역할인가<br/>서버가 이미 두 대 이상인가"| R
  R --> O
  R -.->|"연결만"| E
  classDef in fill:#dbe9ff,stroke:#36c,color:#111
  classDef look fill:#eeeeee,stroke:#777,color:#111
  classDef make fill:#ffe3c2,stroke:#d70,color:#111
  class V,L in
  class D,E look
  class R,O make
```

### main.tf는 다섯 덩어리다

| 코드 | 쉬운 말 | 이 파일에서 |
| --- | --- | --- |
| `variable` | 실행할 때 내가 넣는 값 | `team`(팀 코드), `phase`(`v1` · `v2` · `cleanup`) |
| `locals` | 파일 안에서 돌려 쓰는 메모 | `lab.json`의 값, 이름 앞부분, 태그 묶음 |
| `data` | 이미 있는 것을 **조회만** | 지금 누구로 로그인했나, 우리 팀 서버가 이미 있나 |
| `resource` | **만들고 관리할** 대상 | 연습 서버 한 대 |
| `output` | 끝나고 꺼내 볼 값 | `practice_id` = 지금 관리하는 서버의 ID |

### 클릭 한 번 = 코드 한 줄

| 콘솔에서 고른 항목(2장) | `main.tf`의 줄 |
| --- | --- |
| 인스턴스 유형 | `instance_type = "t3a.medium"` |
| 서브넷 (있는 것 선택) | `subnet_id = local.lab.subnet` |
| 보안 그룹 (있는 것 선택) | `vpc_security_group_ids = [local.lab.security_group]` |
| 퍼블릭 IP 자동 할당 | `associate_public_ip_address = false` (2장은 켬) |
| 스토리지 20 GiB | `volume_size = 20` |
| 디스크 암호화 | `encrypted = true` |
| 종료 시 삭제 | `delete_on_termination = true` |

- `local.lab`으로 시작하는 줄은 원래 있던 것을 **가리키기만** 한다. 서버를 지워도 서브넷과 보안 그룹은 남는다.
- 실습 파일에는 `encrypted = true` 옆에 `# 디스크 암호화 파트`라는 주석만 달았다. 설정 값은 원본 그대로다.

```powershell
# AWS에 연결하지 않고 내 PC의 파일에서 세 줄만 골라 읽는다
Select-String -Path .\main.tf `
  -Pattern '^\s*(instance_type|associate_public_ip_address|volume_size)\s*='
```

### count는 "더 만들 수"가 아니다

```hcl
count = var.phase == "cleanup" ? 0 : 1    # cleanup이면 0대, 아니면 1대
```

**끝났을 때 남아 있어야 할 대수**다. 그래서 같은 `v2`를 넣어도 지금 무엇이 있느냐에 따라 할 일이 달라진다.

| 지금 있는 서버 | 입력 | 일어날 일 |
| --- | --- | --- |
| 이름 끝이 `v1`인 A 한 대 | `phase=v2` | 이름만 변경. 같은 A |
| 없음 | `phase=v2` | 새로 한 대 생성. 새 ID |
| 이름 끝이 `v2`이고 설정도 같은 한 대 | `phase=v2` | 변경 없음 |

- 셋째 줄처럼 몇 번을 요청해도 결과가 같은 성질을 **멱등성**이라고 한다.
- 관리 주소 `aws_instance.practice[0]`의 `[0]`은 0대가 아니라 **첫 번째 항목**이라는 번호다.

### 팀 파일 여섯 개의 역할

| 파일 | 비유 |
| --- | --- |
| `main.tf` | 설계도 본문 |
| `versions.tf` | 도구 버전 조건과 장부 보관 방식 |
| `lab.json` | 현장 정보(비공개 입력값) |
| `팀코드.tfbackend` | 우리 팀 장부의 위치 |
| `.terraform.lock.hcl` | 시공사(공급자) 버전 기록 |
| `review.py` | 견적서 검사기 |

## 5-2. 적용 전에 변경 계획 읽기

> **왜 하나:** 서버를 만들거나 지운 뒤에 알아차리면 늦다. 실제로 바꾸기 전에 무엇이 몇 개 바뀌는지 본다.
>
> **가능해지는 것:** 계획의 주소 · 동작 · 속성 · 숫자를 읽고 적용할지 멈출지 정한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  C["설계도 = 코드<br/>원하는 모습: v1 한 대"]
  S["장부 = 상태(state)<br/>S3에 있는 팀 기록<br/>코드 주소 ↔ 실제 ID"]
  W["현장 = 실제 AWS<br/>지금 있는 서버"]
  P["견적서 = terraform plan<br/>셋을 견주어 차이만 적는다"]
  F["저장한 계획 create.tfplan<br/>추가 1 · 변경 0 · 삭제 0"]
  C --> P
  S --> P
  W --> P
  P -->|"-out으로 저장"| F
  classDef a fill:#dbe9ff,stroke:#36c,color:#111
  classDef b fill:#fff3c4,stroke:#c90,color:#111
  classDef c fill:#d9f2dd,stroke:#3a3,color:#111
  classDef d fill:#e8d9ff,stroke:#73c,color:#111
  class C a
  class S b
  class W c
  class P,F d
```

### 장부가 비면 있는 서버도 못 알아본다

| 상황 | 코드 | 상태 | AWS | 계획 |
| --- | --- | --- | --- | --- |
| 첫 생성 | v1 한 대 | 비어 있음 | 없음 | 추가 1 |
| 이름 변경 | v2 한 대 | A의 ID | A(이름 끝 v1) | 변경 1 |
| **장부를 잘못 읽음** | v1 한 대 | 비어 있음 | **A가 있음** | 추가 1 → **멈춘다. 두 대가 된다** |

- Terraform은 이름표가 아니라 **장부에 적힌 ID**로 자기가 맡은 서버를 알아본다.
- 장부를 각자 PC에 두면 사람마다 달라진다. 그래서 S3에 두고(원격 상태, 백엔드) 팀마다 **키**를 나눈다.

### 이름이 비슷한 잠금 두 가지

| | S3의 `.tflock` | 내 PC의 `.terraform.lock.hcl` |
| --- | --- | --- |
| 막는 것 | 두 사람이 같은 상태를 동시에 바꾸는 일 | 공급자 버전이 달라지는 일 |
| 언제 | 명령이 도는 동안만. 끝나면 풀린다 | 늘 있는 파일 |

- **plan이 끝나고 검토하는 동안은 잠겨 있지 않다.** 그래서 한 번에 한 명만 실행한다는 약속이 따로 필요하다.
- `-lock-timeout=60s`는 **내가** 60초까지 기다린다는 뜻이다. 남의 잠금이 60초 뒤에 풀리는 것이 아니다.

### 팀 역할로 로그인하고 장부를 연다

콘솔에서 팀 역할을 골라도 터미널의 로그인은 따로다.

```powershell
aws login --profile team-0N --region ap-northeast-2
$env:AWS_PROFILE = "team-0N"; $env:AWS_REGION = "ap-northeast-2"

# 교안의 준비 블록을 마치면 $team · $run · TF_DATA_DIR이 이 창에 생긴다
terraform init "-backend-config=$run/state.tfbackend" `
  -input=false -lockfile=readonly
terraform workspace show    # default
terraform validate
terraform state list        # 처음에는 관리 중인 서버가 없어야 한다
```

| 명령 | 성공하면 아는 것 | 아직 모르는 것 |
| --- | --- | --- |
| `init` | 장부 위치와 공급자 준비 완료 | 서버가 이미 있는지 |
| `workspace show` | 작업 공간이 `default` | 그 값만으로 어느 팀인지 |
| `validate` | 코드 구성이 유효함 | AWS가 생성을 허용하는지 |
| `state list` | 장부에 적힌 관리 주소 수 | 장부 밖에 남은 서버가 있는지 |

- `AWS_PROFILE`은 "이 창에서는 이 로그인을 써라"라는 표시다. `terraform` 명령에는 프로필 이름이 없어서 이 값이 필요하다. **창을 새로 열면 다시 넣는다.**
- 교안 블록은 조회에 성공했을 때만 `State read OK`를 붙인다. 이 문구 없이 비어 보이는 화면은 0건이 아니라 **미확인**이다.
- `data.`로 시작하는 줄은 조회용이라 세지 않는다.

### 계획을 파일로 저장하고 네 곳을 읽는다

```powershell
$create = "$run/create.tfplan"
terraform plan -input=false '-lock-timeout=60s' `
  "-var=team=$team" '-var=phase=v1' "-out=$create"
terraform show $create

# 검사기로 팀 · 대상 · 변경 종류를 확인한다. 한 줄을 통째로 실행한다
terraform show -json $create | python -B review.py check $team create
```

```text
# aws_instance.practice[0] will be created
+ resource "aws_instance" "practice" {
    + instance_type = "t3a.medium"
    + id            = (known after apply)
    ...
  }
Plan: 1 to add, 0 to change, 0 to destroy.
```

1. **주소** — 우리가 아는 서버 한 건인가
2. **동작** — 아래 표의 어느 표시인가
3. **속성** — 팀 코드, 크기, 디스크, 공인 IP가 맞나
4. **숫자** — 추가 1 말고 다른 숫자가 있나

| 표시 | 뜻 |
| --- | --- |
| `+` will be created | 새로 만든다 |
| `~` updated in-place | 같은 서버를 그 자리에서 고친다 |
| `-` will be destroyed | 지운다 |
| `-/+` **must be replaced** | 지우고 새로 만든다. 보이면 **멈춘다** |

- `+`가 세 번 보여도 세 대가 아니다. 주소가 한 건이고 나머지는 그 안의 속성이다.
- `known after apply`는 AWS가 만들면서 정하는 값이다. 새 서버의 ID가 그렇다.
- 숫자가 맞아도 다른 팀 서버를 만드는 계획일 수 있다. **숫자는 시작점이고 승인 근거는 대상이다.**

## 5-3. 연습용 서버를 만들고 콘솔에서 대조하기

> **왜 하나:** "만들 예정"과 "만들어졌다"는 다르다. 실제로 만든 뒤 현장에서 같은 ID를 찾아야 한다.
>
> **가능해지는 것:** 이름이 바뀌어도 같은 서버라는 것을 ID로 보여 준다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  P["① 견적서 만들기<br/>terraform plan -out=파일"]
  R["② 검토하고 승인하기<br/>review.py 통과 + 팀원 확인"]
  A["③ 그 파일 그대로 시공<br/>terraform apply 파일<br/>Terraform은 다시 묻지 않는다"]
  W["④ 현장과 장부가 같이 바뀐다<br/>AWS의 서버 A + 상태의 A의 ID"]
  X["검토하는 사이 장부가 바뀌었다<br/>Saved plan is stale"]
  P --> R
  R --> A
  A --> W
  R -.-> X
  X -.->|"낡은 견적서는 버리고<br/>처음부터"| P
  W -->|"다음 변경은<br/>새 파일로"| P
  classDef read fill:#dbe9ff,stroke:#36c,color:#111
  classDef real fill:#ffe3c2,stroke:#d70,color:#111
  classDef bad fill:#ffdede,stroke:#c33,color:#111
  class P,R read
  class A,W real
  class X bad
```

### 저장한 계획만 적용해 A를 만든다

```powershell
# 교안 블록: 역할 · 폴더 · 작업 공간 · 검사기를 다시 확인하고
# 확인란에 CREATE를 입력해야 아래 줄이 실행된다
terraform apply $create
# Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

$idA = terraform output -raw practice_id    # 이 서버를 A라고 부른다
```

- 계획 파일을 주면 Terraform이 `yes`를 묻지 않는다. **승인은 apply 전에 끝낸다.**
- `to add`는 예고, `added`는 결과다. 마지막 요약까지 봐야 끝난 것이다.
- 끊겼거나 요약을 못 봤으면 다시 적용하지 않는다. 상태와 콘솔에서 무엇이 생겼는지부터 본다.

### 추가는 1건, 생긴 것은 세 개다

서버 · 루트 볼륨 · 기본 네트워크 인터페이스가 같이 생긴다. 계획의 숫자는 관리 주소만 센다. **세 ID를 따로 적어 둔다.** 지운 뒤에는 연결 정보를 못 볼 수 있다.

```powershell
aws ec2 describe-instances --region ap-northeast-2 --instance-ids $idA `
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,PublicIpAddress,BlockDeviceMappings[0].Ebs.VolumeId,NetworkInterfaces[0].NetworkInterfaceId]' `
  --output json --no-cli-pager
```

- 셋째 칸의 `null`은 오류가 아니라 공인 IP가 없다는 뜻이다. 사설 주소와 인터페이스는 있다.

### 이름만 바꾼다

```powershell
$rename = "$run/rename.tfplan"    # 새 변경은 새 파일
terraform plan -input=false '-lock-timeout=60s' `
  "-var=team=$team" '-var=phase=v2' "-out=$rename"
terraform show -json $rename |
  python -B review.py check $team rename --id $idA

# 확인란에 RENAME을 입력하면 실행된다
terraform apply $rename
$after = terraform output -raw practice_id
if ($idA -ceq $after) { 'Same ID' } else { 'STOP' }
```

| | 제자리 변경 | 교체 |
| --- | --- | --- |
| 표시 | `will be updated in-place` | `must be replaced` |
| 추가 · 변경 · 삭제 | 0 · 1 · 0 | 1 · 0 · 1 |
| 서버 ID | 그대로 A | 새 ID |
| 디스크 | 그대로 | 새 디스크. 파일은 사라짐 |
| 끝나고 남는 대수 | 1대 | 1대 |

- **둘 다 끝나면 한 대라서 대수로는 구별할 수 없다.** 삭제 숫자와 ID를 본다.
- 이름을 바꾼 뒤 `v1`로 검색하면 0건이다. 삭제된 것이 아니라 옛 이름으로 찾았기 때문이다. ID로 다시 찾는다.

| 부르는 말 | 누가 정하나 | 이름을 바꾸면 |
| --- | --- | --- |
| 이름(Name 태그) | 코드 | `v1` → `v2` |
| 관리 주소 `aws_instance.practice[0]` | 코드 | 그대로 |
| 인스턴스 ID | AWS가 만들 때 | 그대로 |

## 5-4. 연습 환경을 정리하기

> **왜 하나:** 팀 서버는 저절로 꺼지지 않는다. 서버만 지우고 디스크가 남으면 요금이 계속 나간다.
>
> **가능해지는 것:** "지웠다"를 서버 · 볼륨 · 인터페이스 세 가지로 나눠 확인한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["A를 다시 찾는다<br/>state list 1건 + output의 ID = A"]
  P["0대짜리 견적서<br/>phase=cleanup → remove-A.tfplan<br/>0 to add, 0 to change, 1 to destroy"]
  D["적용한다<br/>terraform apply → 1 destroyed"]
  S["장부<br/>관리 주소 0건"]
  E["서버 A<br/>terminated"]
  V["루트 볼륨<br/>InvalidVolume.NotFound"]
  N["기본 네트워크 인터페이스<br/>InvalidNetworkInterfaceID.NotFound"]
  F{{"넷 다 확인해야 정리 완료"}}
  A --> P --> D
  D --> S --> F
  D --> E --> F
  D --> V --> F
  D --> N --> F
  classDef read fill:#dbe9ff,stroke:#36c,color:#111
  classDef real fill:#ffe3c2,stroke:#d70,color:#111
  classDef ok fill:#d9f2dd,stroke:#3a3,color:#111
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  class A,P read
  class D real
  class S,E,V,N ok
  class F chk
```

### 실행자가 바뀌면 새로 읽고 새로 계획한다

- 넘기지 않는 것: 로그인, 계획 파일. 같이 쓰는 것: **같은 S3 상태.**
- 다음 사람은 자기 역할로 상태를 읽어 관리 주소 1건과 A의 ID를 맞춘 뒤 새 계획을 만든다.

### 삭제도 plan → 검토 → apply다

```powershell
$plan = "$run/remove-A.tfplan"
terraform plan -input=false '-lock-timeout=60s' `
  "-var=team=$team" '-var=phase=cleanup' "-out=$plan"
terraform show -json $plan |
  python -B review.py check $team remove --id $idA

# 확인란에 REMOVE-A를 입력하면 실행된다
terraform apply $plan
terraform state list    # aws_instance.practice[0]이 없어야 한다
```

- 지우는 명령이 따로 있는 것이 아니다. `cleanup`은 **0대짜리 설계도**이고, 1대 → 0대의 차이가 삭제 1이 된다.
- `--id` 뒤에 A의 실제 ID를 넣어 엉뚱한 서버를 지우는 실수를 막는다.
- 콘솔의 종료 버튼으로 지우지 않는다. 장부와 현장이 어긋난다.
- 종료한 서버는 다시 켤 수 없고, 루트 디스크의 파일도 사라진다.

### 적어 둔 ID로 남은 것을 확인한다

```powershell
$volume = Read-Host 'Recorded volume ID'
$eni = Read-Host 'Recorded network interface ID'
aws ec2 describe-volumes --region ap-northeast-2 --volume-ids $volume `
  --query 'Volumes[].State' --output text --no-cli-pager
aws ec2 describe-network-interfaces --region ap-northeast-2 `
  --network-interface-ids $eni `
  --query 'NetworkInterfaces[].Status' --output text --no-cli-pager
```

| 결과 | 뜻 | 기록 |
| --- | --- | --- |
| `NotFound` 계열 | 그 ID의 자원이 없다 | 정리됨 |
| `available` | 서버에서 떨어진 채 **남아 있다** | 정리 대기 |
| `AccessDenied` | 볼 권한이 없다 | **미확인** |

- 여기서는 `NotFound` 오류가 성공이다. 리전과 ID가 맞는지는 먼저 본다.
- 어느 결과든 삭제를 다시 실행하지 않는다. 남은 항목만 같은 ID로 다시 조회한다.
- S3의 팀 상태는 지우지 않는다. 연결 기록을 잃을 뿐이다.

## 확인 문제

**1.** 연습 서버 A(이름 끝 `v1`)가 한 대 있다. `phase=v2`로 계획을 만들면 예상되는 결과는?

① 한 대가 더 생겨 두 대가 된다 ② 같은 A의 이름만 바뀐다 ③ 아무것도 바뀌지 않는다 ④ A가 지워진다

<details>
<summary>정답</summary>

②. `count`는 남아 있어야 할 대수라 이미 한 대면 더 만들지 않는다. 다른 것은 이름 끝뿐이므로 변경 1이다. (5-1)

</details>

**2.** 처음 만드는 계획이 `1 to add`로 나왔는데, 콘솔에는 우리 팀 연습 서버가 이미 한 대 있다. 어떻게 할까?

① 숫자가 맞으니 적용한다 ② 콘솔의 서버를 먼저 지운다 ③ 이름을 바꿔 다시 계획한다 ④ 멈추고 어느 상태를 읽었는지 확인한다

<details>
<summary>정답</summary>

④. 상태가 비어 있어서 있는 서버를 못 알아본 것이다. 적용하면 두 대가 된다. 상태 키, 작업 공간, 역할부터 본다. (5-2)

</details>

**3.** 계획을 저장한 뒤 팀원들이 10분 동안 검토한다. 그동안의 상태 잠금은?

① 검토가 끝날 때까지 잠겨 있다 ② 60초 뒤에 풀린다 ③ plan이 끝날 때 이미 풀렸다 ④ `.terraform.lock.hcl`이 막아 준다

<details>
<summary>정답</summary>

③. 잠금은 명령이 도는 동안만 걸린다. 그사이 다른 사람이 적용하면 내 계획은 `Saved plan is stale`이 된다. 그래서 한 번에 한 명만 실행한다. (5-2)

</details>

**4.** 이름만 바꾸려는데 계획에 `must be replaced`가 보인다. 맞는 판단은?

① 기존 서버와 디스크를 잃으니 멈춘다 ② 끝나면 한 대니까 적용한다 ③ 제자리 변경과 같은 뜻이다 ④ 적용한 뒤 ID를 비교한다

<details>
<summary>정답</summary>

①. 교체는 A를 지우고 새로 만드는 것이다. 끝나고 한 대라는 점은 같아도 ID와 디스크가 바뀐다. (5-3)

</details>

**5.** A를 지운 뒤 적어 둔 볼륨 ID로 조회했더니 `available`이 나왔다. 뜻은?

① 정리가 끝났다 ② 서버에서 떨어진 채 남아 있다 ③ 볼 권한이 없다 ④ 서버가 다시 켜졌다

<details>
<summary>정답</summary>

②. 연결만 풀렸고 디스크는 남아 보관료가 나갈 수 있다. 정리됐다고 쓰려면 `InvalidVolume.NotFound`여야 한다. (5-4)

</details>

**6. (서술형)** 이름을 `v2`로 바꾼 뒤 콘솔에서 `v1`로 검색하니 0건이다. 서버가 삭제되지 않았다는 것을 어떻게 보여 줄까?

<details>
<summary>정답</summary>

⑴ 적용 결과가 0 added, 1 changed, 0 destroyed다. ⑵ `terraform output`의 `practice_id`가 바꾸기 전에 적어 둔 A와 같다(`Same ID`). ⑶ 콘솔에서 이름 대신 A의 ID로 찾으면 이름 끝이 `v2`인 같은 서버가 나온다. ⑷ 볼륨과 기본 인터페이스의 ID도 그대로다. 0건은 검색 조건이 옛 이름이었기 때문이다. (5-3)

</details>
