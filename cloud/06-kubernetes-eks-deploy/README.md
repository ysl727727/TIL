# 6장. Kubernetes에서 출장 도우미 배포하기

> 클라우드 인프라 6장 학습 기록. 3장에서는 멈춘 컨테이너를 내가 `docker start`로 다시 켰다. 6장에서는 **"앱 한 개를 유지해 달라"는 목표를 파일로 적어 맡긴다.** 앱이 사라지면 Kubernetes가 새로 띄우고, 답이 맞는지는 사람이 확인한다.
> 강의 PPT와 교안 Notion(6-1 \~ 6-4) 기준이다. 명령은 교안 블록의 핵심 줄만 옮겼고, 출력 값은 교안 예시다.
>
> 6장의 한 문장: **원하는 개수를 적어 두면 Kubernetes가 유지하고, 제대로 답하는지는 우리가 확인한다.**

## 진행 상황

| 항목 | 상태 |
| --- | --- |
| 6-1 \~ 6-4 내용 | 📘 정리 |
| 팀 공간 연결 → 앱 배포 → 두 길로 질문 → Pod 교체 | ✅ 팀 실습 |

## 큰 흐름 — 6-1부터 6-4까지

**6장의 질문:** 앱을 맡긴 뒤 실행 중인 Pod가 사라지면 어떤 일이 생길까? → **새 Pod가 만들어지고, Service 이름은 그대로이고, 내 PC의 연결은 내가 다시 연다.**

| 강의 | 비유(구내식당) | 마쳤는지 확인하는 방법 |
| --- | --- | --- |
| **6-1** EKS 클러스터에서 우리 팀 공간 찾기 | 우리 팀 장부 찾기 | 권한 다섯 줄이 yes 3 · no 2, 점검용 Pod `1/1`, 설정 `ch08` |
| **6-2** ECR의 출장 도우미 이미지 배포하기 | 주문서 내기 | 앱 Pod 한 개가 `1/1`, 리비전 번호를 적어 둠 |
| **6-3** 준비된 앱으로 출장 요청 보내기 | 배식 창구에서 받기 | 두 길의 판정이 같고, 추적 ID 두 개를 로그에서 찾음 |
| **6-4** Pod 하나가 사라진 뒤 복구 확인하기 | 쟁반 하나 치워 보기 | Pod의 UID만 바뀌고, 새 앱도 같은 판정을 냄 |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  A["6-1. 자리 찾기<br/>kubeconfig · 네임스페이스 · auth can-i"]
  B["6-2. 맡기기<br/>kubectl create -f 11-deployment.json<br/>created → 1/1"]
  C["6-3. 말 걸기<br/>Service travel-api<br/>내 PC(local) · 팀 안(inside)"]
  D["6-4. 하나 없애 보기<br/>kubectl delete pod<br/>새 UID → 다시 질문"]
  A -->|"어느 팀으로 가는<br/>명령인지 확인했다"| B
  B -->|"요청을 받을<br/>준비가 됐다"| C
  C -->|"교체 전 로그를<br/>모두 찾았다"| D
  classDef read fill:#dbe9ff,stroke:#36c,color:#111
  classDef real fill:#ffe3c2,stroke:#d70,color:#111
  class A read
  class B,C,D real
```

파란 칸은 조회만 하는 단계, 주황 칸은 클러스터에 무언가를 만들거나 지우는 단계다.

- **Kubernetes는 도구, EKS는 그 도구의 관리 창구를 AWS가 대신 운영해 주는 서비스다.** 노드와 앱은 여전히 우리가 준비한다.
- 앱은 3장부터 같다. 바뀐 것은 **누가 앱을 띄우고 지키느냐**이다.
- 4장의 ECR 주소와 다이제스트, 5장의 "원하는 상태를 파일에 적는 습관"이 여기서 합쳐진다.

## 6-1. EKS 클러스터에서 우리 팀 공간 찾기

> **왜 하나:** 다른 팀도 앱 이름이 `travel-api`다. 이름만 보고 명령을 보내면 어느 팀으로 가는지 알 수 없다.
>
> **가능해지는 것:** 배포하기 전에 내 명령이 갈 클러스터와 팀을 눈으로 확인한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  K["내 PC<br/>kubectl --context travel-lab -n 팀"]
  API["관리 창구<br/>API 서버 (EKS가 운영)"]
  subgraph NS1["우리 팀 장부 = 네임스페이스"]
    direction TB
    P1["앱 Pod<br/>travel-api"]
    P2["점검용 Pod<br/>course-probe"]
  end
  subgraph NS2["다른 팀 장부 = 네임스페이스"]
    direction TB
    P3["앱 Pod<br/>travel-api"]
  end
  N1["조리대 1<br/>노드 = 실제 컴퓨터"]
  N2["조리대 2<br/>노드 = 실제 컴퓨터"]
  K -->|"요청"| API
  API -->|"-n으로 고른<br/>공간에만"| NS1
  P1 -.->|"실행되는 곳"| N1
  P2 -.-> N2
  P3 -.-> N2
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef pod fill:#ffe3c2,stroke:#d70,color:#111
  classDef other fill:#eeeeee,stroke:#777,color:#111
  classDef node fill:#d9f2dd,stroke:#3a3,color:#111
  class K,API pc
  class P1,P2 pod
  class P3 other
  class N1,N2 node
```

### 먼저 나오는 이름들

| 이름 | 비유 | 뜻 |
| --- | --- | --- |
| 클러스터 | 구내식당 전체 | 여러 컴퓨터를 묶어 Kubernetes가 관리하는 환경 |
| 노드 | 조리대 | 앱이 실제로 실행되는 컴퓨터. 어느 노드에 놓을지는 Kubernetes가 고른다 |
| 네임스페이스 | 팀별 장부 | 이름과 작업 범위를 나누는 논리적인 구역 |
| Pod | 쟁반 | 컨테이너를 하나 이상 묶어 실행하는 가장 작은 단위 |
| API 서버 | 주문 창구 | 클러스터의 관리 요청을 받는 곳 |
| `kubectl` | 주문을 넣는 도구 | 내 PC에서 API 서버로 요청을 보낸다 |
| 컨텍스트 | 연락처의 별명 | 어느 클러스터에 어떤 인증으로 갈지 묶어 둔 조합 |

- **네임스페이스는 노드 안에 있지 않다.** 노드는 진짜 컴퓨터이고 네임스페이스는 이름표라서, 한 팀의 Pod가 서로 다른 노드에 놓일 수 있다.
- **별명이 같아도 실제 대상은 다를 수 있다.** `travel-lab`이라는 이름만 믿지 않고 연결된 클러스터까지 읽는다.
- `course-probe`는 질문을 보내 보려고 미리 준비한 점검용 Pod다. 앱 개수에 넣지 않는다.

### 수업 전용 연결 파일을 따로 만든다

```powershell
$env:KUBECONFIG = Join-Path $PWD.Path 'course-kubeconfig'
aws eks update-kubeconfig --name $cluster --region ap-northeast-2 `
  --alias travel-lab --kubeconfig $env:KUBECONFIG

kubectl config current-context    # travel-lab
kubectl config view --minify -o jsonpath='{.contexts[0].context.cluster}'
echo "$ns"                        # 내 팀 네임스페이스
```

| 줄 | 하는 일 |
| --- | --- |
| `$env:KUBECONFIG = …` | 이 창의 `kubectl`이 읽을 파일의 **경로만** 정한다 |
| `aws eks update-kubeconfig` | 그 경로에 접속 정보를 **적는다**. 클러스터는 바뀌지 않는다 |
| `--alias travel-lab` | 내 PC에서 부를 별명 |

- 따로 정하지 않으면 기본 파일(`~/.kube/config`)을 쓴다. 다른 프로젝트의 접속 정보와 섞이지 않게 나눈다.
- 파일은 한 번만 만든다. **창을 새로 열면 경로를 정하는 줄만 다시 넣는다.**

### 권한 다섯 가지를 묻고 실제로 읽어 본다

```powershell
kubectl --context travel-lab -n "$ns" auth can-i list pods
kubectl --context travel-lab -n "$ns" auth can-i create deployments.apps
kubectl --context travel-lab -n "$ns" auth can-i patch deployments.apps/travel-api
kubectl --context travel-lab -n "$ns" auth can-i get secrets
kubectl --context travel-lab -n "$ns" auth can-i create rolebindings.rbac.authorization.k8s.io
```

| 묻는 동작 | 정상 | 이유 |
| --- | --- | --- |
| Pod 목록 보기 | `yes` | 우리 팀 Pod를 본다 |
| 배포 만들기 | `yes` | 6-2에서 앱을 만든다 |
| `travel-api` 배포 고치기 | `yes` | 7장의 복구에 필요하다 |
| 비밀 정보 읽기 | `no` | 실습에 필요 없다 |
| 권한 연결 만들기 | `no` | 자기 권한을 스스로 바꾸지 못한다 |

- `auth can-i`는 **물어보기만** 한다. 만들어지는 것은 없다.
- 개수가 아니라 **몇 번째 줄이 yes인지** 본다. 네 번째가 `yes`면 권한이 예상보다 넓은 것이라 멈춘다.
- 시간 초과는 `no`가 아니라 **답을 받지 못한 상태**다.

```powershell
kubectl --context travel-lab -n "$ns" get pod course-probe    # 1/1, Running
kubectl --context travel-lab -n "$ns" get configmap travel-settings -o jsonpath='{.data.TRAVEL_DATASET}'    # ch08
kubectl --context travel-lab -n "$ns" get deployments,services,pods
```

배포 전이라면 마지막 결과에 `course-probe`만 있어야 한다. 이때 질문에 답할 출장 도우미는 0개다.

## 6-2. ECR의 출장 도우미 이미지 배포하기

> **왜 하나:** 실행 명령을 내리는 대신 "이 이미지로 한 개를 유지해 달라"고 맡기려면, 원하는 상태를 적은 파일이 필요하다.
>
> **가능해지는 것:** `created`와 `1/1`과 "답이 맞다"를 서로 다른 단계로 구분한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  F["주문서 파일<br/>11-deployment.json<br/>이미지 · 설정 참조 · replicas: 1"]
  D["접수된 주문서<br/>Deployment travel-api"]
  R["개수를 세는 매니저<br/>ReplicaSet"]
  P["앱 Pod<br/>노드에서 실행, 컨테이너 1개"]
  E["이미지 창고<br/>ECR 팀 저장소 @sha256"]
  M["설정값 보관함<br/>ConfigMap travel-settings<br/>TRAVEL_DATASET = ch08"]
  Q["받을 준비가 됐나<br/>준비 검사 /readyz → READY 1/1"]
  F -->|"kubectl create -f<br/>created = 접수"| D
  D --> R
  R -->|"모자라면 만든다"| P
  E -->|"노드가 내려받는다"| P
  M -->|"참조한 키의 값을 전달"| P
  P --> Q
  P -.->|"지금 몇 개인지<br/>계속 센다"| R
  classDef mine fill:#dbe9ff,stroke:#36c,color:#111
  classDef k8s fill:#ffe3c2,stroke:#d70,color:#111
  classDef src fill:#fff3c4,stroke:#c90,color:#111
  classDef ok fill:#d9f2dd,stroke:#3a3,color:#111
  class F mine
  class D,R,P k8s
  class E,M src
  class Q ok
```

내가 낸 것은 주문서 한 장이다. Pod는 ReplicaSet이 만들고, 이미지는 내 PC가 아니라 노드가 준비한다.

### docker run 한 줄이 파일의 칸으로 옮겨 갔다

| | 3장 `docker run` | 6장 파일 |
| --- | --- | --- |
| 무엇을 | 이미지 이름과 태그 | `image`: 팀 ECR 주소 `@sha256:` 전체 |
| 어떤 설정 | `-e TRAVEL_DATASET=ch08` | `configMapKeyRef`: 값은 ConfigMap에 따로 |
| 이름 | `--name` | `metadata.name`. Pod 이름은 자동 |
| 들어가는 길 | `-p` | `12-service.json`. 내 PC는 `port-forward` |
| **몇 개 유지** | 없음. 멈추면 `docker start` | **`replicas: 1`. 모자라면 새로 만든다** |

- 배포 파일에서 `ch08`을 찾아도 나오지 않는다. 파일에는 "어디서 읽어라"만 있고, 값은 ConfigMap에 있다. **값과 참조가 둘 다 있어야** 앱에 전달된다.
- ConfigMap은 비밀이 아닌 값을 두는 곳이다. 비밀번호나 키를 넣지 않는다.
- 이미지는 `@` 왼쪽(어디서 가져올지)과 오른쪽(어느 버전인지)을 모두 승인된 값과 비교한다.

### 한 번 만들고, 준비될 때까지 기다린다

```powershell
kubectl --context travel-lab -n "$ns" create -f 11-deployment.json
# deployment.apps/travel-api created

kubectl --context travel-lab -n "$ns" rollout status deployment/travel-api --timeout=180s
kubectl --context travel-lab -n "$ns" get deployment travel-api
kubectl --context travel-lab -n "$ns" get pods -l app=travel-api -o wide
```

| 화면에 나온 것 | 뜻 | 아직 모르는 것 |
| --- | --- | --- |
| `created` | 주문서가 접수됐다 | 앱이 준비됐는지 |
| Deployment의 `1/1` | 유지할 앱 1개 중 1개가 준비됐다 | 답이 맞는지 |
| Pod의 `1/1` | 이 Pod의 컨테이너 1개 중 1개가 준비됐다 | 답이 맞는지 |

- 같은 `1/1`이라도 **뒤의 1이 세는 것이 다르다.** 위는 앱의 수, 아래는 컨테이너의 수다.
- 준비 검사는 `/readyz`의 응답 코드만 본다. 예약 판정은 `/ask`로 직접 물어야 안다.
- `--timeout=180s`는 내 창이 기다리는 시간이다. 시간이 지나도 배포는 취소되지 않는다.
- 같은 팀은 앱 하나를 함께 본다. **만드는 사람은 한 명, 조회는 전원**이다.

### 멈췄을 때는 다시 만들지 않고 어디까지 왔는지 읽는다

| 단서 | 어디서 막혔나 | 먼저 볼 것 |
| --- | --- | --- |
| `AlreadyExists` | 이미 만들어져 있다 | 지금 상태와 만든 사람 |
| `FailedScheduling` | 놓을 노드를 못 잡았다 | 이벤트의 이유 |
| `ImagePullBackOff` | 이미지를 못 가져왔다 | 팀 주소와 다이제스트 |
| `CreateContainerConfigError` | 설정을 못 읽었다 | ConfigMap의 이름과 키 |
| `Running`인데 `0/1` | 켜졌지만 준비가 안 끝났다 | 준비 검사 경로 · 포트 · 이벤트 |

### 돌아올 번호를 적어 둔다

```powershell
kubectl --context travel-lab -n "$ns" rollout history deployment/travel-api
kubectl --context travel-lab -n "$ns" get deployment travel-api `
  -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}'
```

- **리비전**은 배포의 Pod 설정이 바뀔 때마다 늘어나는 이력 번호다. 7장에서 되돌아갈 곳이 된다.
- 지금은 정상 **후보**다. 6-3에서 응답과 로그까지 맞아야 정상 번호로 확정한다.
- Deployment를 지우고 다시 만들면 이력도 새로 시작한다.

## 6-3. 준비된 앱으로 출장 요청 보내기

> **왜 하나:** Pod의 주소를 적어 두고 쓰면, Pod가 바뀌는 순간 못 찾는다. 바뀌지 않는 이름이 앞에 있어야 한다.
>
> **가능해지는 것:** 같은 질문을 두 길로 보내고, 응답 두 개를 로그 두 줄과 연결한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  L["내 PC에서 질문<br/>나 창: check_request.py local"]
  G["임시 통로<br/>가 창: port-forward 18082 → 8000"]
  X["검사 코드를 건네기<br/>나 창: kubectl exec -i"]
  I["팀 안에서 질문<br/>점검용 Pod: python - inside"]
  S["배식 창구 = 고정된 이름<br/>Service travel-api:8000"]
  P["앱 Pod<br/>출장 도우미 8000번"]
  O["로그 한 줄<br/>trace_id = X-Request-ID"]
  L -->|"① PC 길"| G
  G -->|"고른 Pod 하나에<br/>바로 잇는다"| P
  X -.->|"코드만 전달"| I
  I -->|"② 팀 안 길"| S
  S -->|"라벨이 맞고<br/>준비된 Pod로"| P
  P --> O
  classDef pc fill:#dbe9ff,stroke:#36c,color:#111
  classDef team fill:#ffe3c2,stroke:#d70,color:#111
  classDef ok fill:#d9f2dd,stroke:#3a3,color:#111
  class L,G,X pc
  class I,S,P team
  class O ok
```

### Service는 라벨이 맞고 준비된 Pod만 고른다

| 이름 | 뜻 |
| --- | --- |
| Service | 바뀌는 Pod 앞에 두는 고정된 이름과 주소 |
| 라벨 · selector | Pod에 붙은 이름표 · Service가 찾는 이름표 조건 |
| EndpointSlice | Service가 고른 Pod의 주소와 준비 여부를 모은 명단 |
| ClusterIP | 클러스터 안에서만 쓰는 주소를 주는 Service 유형. `EXTERNAL-IP`가 비어 있어도 정상 |

팀에 Pod가 세 개 있는 예(교안 연습용)로 보면 관문이 두 개다.

| Pod | ① 라벨 `app=travel-api` | ② 준비 | 요청을 받나 |
| --- | --- | --- | --- |
| 점검용, `1/1` | 다름 | – | 받지 않음 |
| 앱 나, `0/1` | 맞음 | `ready: false` | 받지 않음 |
| 앱 가, `1/1` | 맞음 | `ready: true` | **받음** |

```powershell
# 두 파일의 팀과 라벨이 같은지 내 PC에서 비교한다 → True True ClusterIP
python -c "import json; d=json.load(open('11-deployment.json')); s=json.load(open('12-service.json')); print(d['metadata']['namespace']==s['metadata']['namespace'], s['spec']['selector']==d['spec']['template']['metadata']['labels'], s['spec']['type'])"

kubectl --context travel-lab -n "$ns" create -f 12-service.json    # 팀에서 한 명만
kubectl --context travel-lab -n "$ns" get service travel-api
kubectl --context travel-lab -n "$ns" get pods -l app=travel-api -o wide
kubectl --context travel-lab -n "$ns" get endpointslices -l kubernetes.io/service-name=travel-api -o yaml
```

- `-o wide`를 붙이면 Pod의 `IP` 열이 보인다. 이 값이 EndpointSlice에서 `ready: true`인 항목의 `addresses`와 같아야 한다.
- Service의 `CLUSTER-IP`와 Pod의 IP는 달라도 된다. 하나는 입구, 하나는 실제 앱의 주소다.
- 배포는 됐는데 접속이 안 될 때는 라벨이 다르거나 Pod가 준비되지 않은 경우가 많다. 이 명단부터 본다.

### 같은 질문을 두 길로 보낸다

```powershell
# 가 창: 켜 두면 입력 표시가 돌아오지 않는다. 멈춘 것이 아니라 연결을 붙들고 있다
kubectl --context travel-lab -n "$ns" port-forward --address 127.0.0.1 service/travel-api 18082:8000

# 나 창 ①: 내 PC에서
python -B .\check_request.py local

# 나 창 ②: 점검용 Pod에서
& {
  $OutputEncoding = [System.Text.UTF8Encoding]::new($false)
  Get-Content -LiteralPath .\check_request.py -Raw -Encoding UTF8 |
    kubectl --context travel-lab -n "$ns" exec -i course-probe -- python - inside
}
```

| | ① PC 길 `local` | ② 팀 안 길 `inside` |
| --- | --- | --- |
| Python이 도는 곳 | 내 PC | 점검용 Pod |
| 지나는 곳 | 가 창의 통로 → 고른 Pod 하나 | Service 이름 → 준비된 Pod |
| 가 창이 필요한가 | 필요 | 필요 없음 |
| 판정 | 1박 12만 원, 한도 12만 원, `within` | 같아야 한다 |
| `X-Request-ID` | 첫 번째 값 | 달라야 한다 |

- **①이 되어도 ②가 된다고 말할 수 없다.** `port-forward`는 Service 이름으로 Pod를 고를 뿐, 질문이 Service를 지나가지는 않는다.
- 창을 둘로 나누는 이유는 가 창이 통로를 붙들고 있어 다른 명령을 받지 못하기 때문이다.
- 18082번은 3장의 로컬 컨테이너와 같은 번호다. 그 컨테이너가 살아 있으면 EKS가 아니라 **내 PC의 예전 앱이 같은 판정으로 대답할 수 있다.** 가 창의 `Forwarding` 문구와 로그의 추적 ID를 함께 본다.

### 로그에서 내 요청을 찾는다

```powershell
kubectl --context travel-lab -n "$ns" logs -l app=travel-api -c travel-api `
  --prefix --timestamps --since=10m --tail=-1 | Select-String "/ask"
```

| 알고 싶은 것 | 읽을 곳 |
| --- | --- |
| 내 요청이 맞나 | 로그의 `trace_id` = 응답의 `X-Request-ID` |
| 어느 Pod가 처리했나 | 로그 줄 앞의 출처(`--prefix`) |
| 처리에 성공했나 | `route`가 `/ask`, `status`가 200 |
| 예약 판정 | 로그에 없다. **응답 본문의 `result`** |

- `C09`는 사례 번호라 매번 같고, `X-Request-ID`는 요청 한 번의 번호라 매번 다르다.
- 팀원의 요청이 섞이므로 시각이나 줄 위치가 아니라 **ID 전체**로 찾는다.
- `/readyz` 줄이 많은 것은 노드가 준비 검사를 계속하기 때문이다. 질문 수에 넣지 않는다.

## 6-4. Pod 하나가 사라진 뒤 복구 확인하기

> **왜 하나:** "저절로 복구된다"는 말에는 저절로 돌아오는 것과 사람이 다시 해야 하는 것이 섞여 있다.
>
> **가능해지는 것:** 새 Pod가 떴다는 것과 업무가 돌아왔다는 것을 따로 보여 준다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  D["주문서와 매니저는 그대로<br/>Deployment · ReplicaSet<br/>목표 1 · 같은 UID · 같은 리비전"]
  A["앱 가: 지운 Pod<br/>옛 이름 · 옛 UID"]
  B["앱 나: 새로 생긴 Pod<br/>새 이름 · 새 UID → 1/1"]
  S["배식 창구는 그대로<br/>Service travel-api · 같은 UID"]
  F1["옛 통로<br/>처음 연 port-forward"]
  F2["다시 연 통로<br/>새 port-forward"]
  D -.->|"사라졌다"| A
  D -->|"모자란 하나를<br/>새로 만든다 (자동)"| B
  S -.->|"준비된 대상이<br/>잠시 0개일 수 있다"| A
  S -->|"준비되면<br/>새 대상으로 (자동)"| B
  F1 -.->|"옮겨 가지 않고 끊긴다"| A
  F2 -->|"사람이 다시 연다"| B
  classDef keep fill:#d9f2dd,stroke:#3a3,color:#111
  classDef gone fill:#ffdede,stroke:#c33,color:#111
  classDef fresh fill:#ffe3c2,stroke:#d70,color:#111
  classDef hand fill:#dbe9ff,stroke:#36c,color:#111
  class D,S keep
  class A,F1 gone
  class B fresh
  class F2 hand
```

초록은 그대로인 것, 빨강은 사라진 것, 주황은 자동으로 생긴 것, 파랑은 사람이 하는 일이다.

### 지우기 전에 UID 셋과 리비전을 적는다

```powershell
kubectl --context travel-lab -n "$ns" get pods -l app=travel-api -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid,OWNER:.metadata.ownerReferences[0].kind'
kubectl --context travel-lab -n "$ns" get deployment travel-api -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
kubectl --context travel-lab -n "$ns" get service travel-api -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
```

- **UID**는 Kubernetes가 자원을 만들 때 붙이는 고유한 값이다. 이름이나 IP가 같아도 UID가 다르면 새로 만든 자원이다.
- 지울 대상은 `OWNER`가 `ReplicaSet`인 앱 Pod 하나다.
- Pod가 사라지면 그 Pod의 로그를 다시 읽기 어렵다. **팀원 모두 교체 전 로그를 찾은 뒤에** 지운다.

### 한 명이 한 번만 지우고, 모두 조회한다

```powershell
# 교안 블록: 앱이 한 개이고 입력한 이름과 같을 때만 아래 줄이 실행된다
kubectl --context travel-lab -n "$ns" delete pod "$old"

kubectl --context travel-lab -n "$ns" get pods -l app=travel-api -o wide
```

- `delete pod`는 실행 중인 하나만 없앤다. 목표가 남아 있어서 새로 생긴다. `delete deployment`는 **목표까지 없애는 것**이라 다시 생기지 않는다.
- 결과를 놓쳤어도 다시 지우지 않고 조회만 한다.

| 비교할 것 | 교체 뒤 | 다르다면 |
| --- | --- | --- |
| 앱 Pod의 UID | **바뀐다** | 그대로이고 `RESTARTS`만 늘었으면 교체가 아니라 재시작 |
| 앱 Pod의 IP | 같을 수도, 다를 수도 있다 | IP로는 판단하지 않는다 |
| Deployment · Service의 UID | 그대로 | 누가 새로 만들었는지 확인 |
| 리비전 | 그대로. 주문서를 고치지 않았다 | 누가 배포 설정을 바꿨는지 확인 |

### 새 앱에 다시 질문해야 업무 복구다

1. 가 창에서 옛 통로를 닫는다(`Ctrl+C`). 새 Pod로 저절로 이어지지 않는다.
2. 나 창에서 **팀 안부터** 묻는다. PC 연결 없이도 Service 길이 돌아왔는지 따로 볼 수 있다.
3. 가 창에서 `port-forward`를 다시 열고, 나 창에서 PC로 묻는다.
4. 새 추적 ID 두 개를 **새 Pod의 로그**에서 찾는다.

- 앱이 한 개뿐이라 새 Pod가 준비될 때까지 비는 시간이 생길 수 있다. **자동 복구가 끊김 없음을 뜻하지는 않는다.** 실제 서비스는 보통 두 개 이상 띄운다.
- 보지 못한 순간은 추측하지 않고 "미확인"으로 적는다.
- `Ctrl+C`는 내 PC의 통로만 닫는다. 앱과 Service는 7장에서 이어서 쓴다.

## 확인 문제

**1.** 권한 다섯 줄을 물었더니 `yes · yes · yes · yes · no`가 나왔다. 맞는 행동은?

① `yes`가 많을수록 좋으니 배포한다 ② 비밀 정보를 열어 정말 되는지 시험한다 ③ 멈추고 네 번째 줄이 다르다고 알린다 ④ 연결 파일을 다시 만든다

<details>
<summary>정답</summary>

③. 네 번째는 비밀 정보 읽기라 `no`여야 한다. 권한이 예상보다 넓은 것이므로 열어 보지 않고 알린다. (6-1)

</details>

**2.** Deployment도 `1/1`, Pod도 `1/1`이다. 뒤의 1은 각각 무엇인가?

① 유지할 앱의 수 · Pod 안의 컨테이너 수 ② 노드의 수 · 앱의 수 ③ 둘 다 앱의 수 ④ 리비전 번호 · 재시작 횟수

<details>
<summary>정답</summary>

①. 모양은 같아도 세는 것이 다르다. 둘 다 요청을 받을 준비가 됐다는 뜻이고, 답이 맞는지는 `/ask`로 물어야 안다. (6-2)

</details>

**3.** 팀에 점검용 Pod(`1/1`), 앱 나(`0/1`), 앱 가(`1/1`)가 있다. Service `travel-api`가 요청을 보내는 곳은?

① 셋 모두 ② 앱 가와 앱 나 ③ 점검용 Pod와 앱 가 ④ 앱 가 하나

<details>
<summary>정답</summary>

④. 점검용 Pod는 라벨이 달라서, 앱 나는 준비가 안 돼서 빠진다. 앱 나도 준비 검사를 통과하면 대상이 된다. (6-3)

</details>

**4.** `check_request.py local`이 성공했다. 여기까지 말할 수 있는 것은?

① 팀의 다른 프로그램도 `travel-api`로 접속할 수 있다 ② 내 PC에서 임시 통로로 보낸 질문에 답이 왔다 ③ Service의 라벨 조건이 맞다 ④ 외부 인터넷에 앱이 공개됐다

<details>
<summary>정답</summary>

②. `port-forward`는 고른 Pod 하나에 바로 이어 준다. 팀 안의 길은 점검용 Pod에서 Service 이름으로 따로 물어야 한다. (6-3)

</details>

**5.** Pod를 지운 뒤 조회하니 IP와 리비전은 전과 같고 Pod의 UID만 다르다. 맞는 판단은?

① 교체에 실패했으니 다시 지운다 ② 컨테이너만 재시작했다 ③ 새 Pod로 교체됐다 ④ 누가 배포 파일을 바꿨다

<details>
<summary>정답</summary>

③. IP는 다시 쓰일 수 있어서 UID로 본다. 배포 설정을 고치지 않았으니 리비전은 그대로다. 재시작이라면 UID가 그대로이고 `RESTARTS`가 는다. (6-4)

</details>

**6. (서술형)** 발표 PC에서 열어 둔 연결이 끊겼다. 팀 안의 출장 도우미까지 멈췄는지 어떻게 가려낼까?

<details>
<summary>정답</summary>

⑴ 앱 Pod가 `1/1`인지, EndpointSlice에 `ready: true`인 대상이 있는지 본다. ⑵ 점검용 Pod에서 Service 이름으로 질문한다. 이 길은 PC의 통로를 쓰지 않는다. ⑶ 판정이 맞고 추적 ID가 지금 Pod의 로그에 있으면, 그 시각에 앱은 답하고 있었고 끊긴 것은 PC 연결이다. ⑷ `port-forward`를 다시 열고 PC에서도 새로 질문해 확인한다. ⑵만 확인했다면 "팀 안까지 확인, PC 시연은 미확인"이라고 말한다. (6-3, 6-4)

</details>
