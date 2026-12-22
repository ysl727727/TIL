# 8장. Agent 관측, 평가, 안정성 운영 — 기록하고 · 채점하고 · 효과는 한 번만

> AI Agent 8장 학습 기록. 7장까지는 에이전트를 **만들고 막는** 이야기였다. 8장은 만든 에이전트를 **운영하는** 이야기다. 앞 절반(1 \~ 3강)은 "잘하고 있나?", 뒤 절반(4 \~ 6강)은 "문제가 생기면?"이다.
> 사례: 1 \~ 3강은 예약 문의 에이전트(시험 문제 C01 \~ C24), 4 \~ 6강은 숙박 인계 에이전트(직원 E01 · 출장 TRIP-17 · 1박 110,000원)다.
> 학습 범위는 lesson01 \~ 06. 강의 Notion · 키트 · PPT(53장)와 대조했다. 본문 숫자는 키트의 실행 기록(`outputs/run_log.txt`)이고, 내가 돌린 2 · 5 · 6강 결과는 "내 실행 결과"에 따로 적었다.
>
> 8장의 한 문장: **기록이 있어야 채점하고, 채점해야 고치고, 고쳐도 죽을 수 있으니 이어서 하되 효과는 한 번만 남긴다.**

## 큰 흐름

| 강 | 핵심 한 줄 | 가능해지는 것 |
| --- | --- | --- |
| 8-1 트레이스 | 재시도는 대화에 안 남고 콜백 기록에만 남는다. 부모를 따라 올라가면 사건마다 소속 실행이 나온다 | 섞인 로그에서 요청 하나의 처리 순서를 다시 뽑는다 |
| 8-2 평가 | 결과(task) · 도구(tools) · 근거(path)를 따로, 분수와 분모를 함께 | "무엇이 왜 틀렸나"를 숫자로 말한다 |
| 8-3 회귀 | 같은 문제끼리 짝짓고, 배포 규칙은 결과를 보기 전에 정한다 | 배포할지 멈출지를 코드로 정한다 |
| 8-4 시간 · 비용 | 실패 종류 · 횟수 · 남은 시간이 다 맞을 때만 딱 한 번 더 | 부하를 늘리지 않고 잠깐 늦은 것만 넘긴다 |
| 8-5 재개 · 중복 | 이어 하기는 체크포인트, 한 번만은 업무 키 | 프로세스가 죽어도 이어서 끝내고 인계는 한 줄만 |
| 8-6 장애 · 복구 | 화면 상태가 아니라 마지막 사건으로 원인을 나누고, 완료는 장부로 본다 | 똑같은 "보류"를 담당별로 나누고 복구를 증거로 확인한다 |

```text
8장:  기록(01) → 채점(02) → 전후 비교(03)  |  시간 · 재시도(04) → 이어 하기 · 한 번만(05) → 원인 · 완료 확인(06)
      요청(request_id · thread_id · request_key) → TraceRecorder(콜백 · trace_id로 묶기) → 모델 tool_calls
               → ToolErrorMiddleware(바깥) ⊃ DeadlineRetryMiddleware ⊃ 도구(조회 한 번 120ms · 요청 전체 1,200ms)
               → SqliteSaver 저장 → 죽으면 invoke(None, config) → create_handoff(INSERT OR IGNORE)
               → classify로 원인 · 원장으로 완료 확인
      따로 보는 시험:  run_eval(task · tools · path) + LLM 심판 → compare(v1, v2) → holdout 회귀 0 + 노출 0 → advance
원칙: 도구를 맞게 불렀다 ≠ 일을 맞게 했다, 이어 하기 ≠ 한 번만, 인계 안 됨 ≠ 장애, 완료는 문장이 아니라 장부로
```

## 한눈에 보기 — 요청 한 건이 지나가는 길 ①\~⑨

> 위에서 아래로 읽는다. 칸마다 **윗줄 = 쉬운 말, 아랫줄 = 코드 이름**. 【】 = 강 번호. 실패는 위로 되돌아오고(④), 죽으면 옆 칸에서 이어 간다(⑤).
> 노란 칸 = 판단 · 파란 칸 = 실행 · 보라 칸 = 저장과 재개 · 초록 칸 = 기록과 채점

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart TD
  subgraph G1["요청 한 건이 지나가는 길"]
    Q["① 요청이 번호 세 개를 달고 들어옴<br/>request_id · thread_id · request_key<br/>context = TripContext: 신원 session · 마감 시계"] --> CB["② 블랙박스 켜기 【1강】<br/>TraceRecorder 콜백 · parent_run_id를 따라가 trace_id<br/>on_chain_start · on_chain_end · on_llm_end<br/>on_tool_start · on_tool_end · on_tool_error"]
    CB --> M["③ AI가 조회할 도구를 제안 【4강】<br/>model → tool_calls: read_policy, read_budget<br/>모델이 실패하면 ModelRetryMiddleware<br/>그래도 안 되면 ModelFallbackMiddleware"]
    M --> TE["실패를 문장으로 바꾸는 통역 【4강】<br/>ToolErrorMiddleware 가장 바깥<br/>아는 실패 → status=error, 모르는 실패 → 멈춤"]
    TE --> DR{{"④ 늦었다. 한 번 더 물어볼까? 【4강】<br/>DeadlineRetryMiddleware<br/>ServiceTimeout · 첫 시도 · 남은 시간 30ms 이상"}}
    DR --> T["도구를 한 번 실행 【4강】<br/>service_attempt: 보내기 전에 남은 시간 확인<br/>조회 한 번 120ms · 요청 전체 1,200ms"]
    T -->|"늦으면 되돌아옴"| DR
    DR -->|"포기하면 위로 raise"| TE
    T --> CK["⑤ 어디까지 했는지 저장 【5강】<br/>SqliteSaver 체크포인트 · 열쇠는 thread_id<br/>durability: sync · async · exit"]
    CK -->|"강제 종료"| RS["죽으면 이어서 【5강】<br/>get_state로 남은 일 확인: next · tasks<br/>invoke(None, config) · context는 다시 넣기"]
    RS --> LG
    CK --> LG{{"⑥ 인계는 장부에 한 줄만 【5강】<br/>create_handoff → 업무 원장 · 열쇠는 request_key<br/>claim_request 지문 검사 → key_conflict<br/>created · already_exists · hold_evidence"}}
    LG --> CL["⑦ 왜 보류됐나, 정말 끝났나 【6강】<br/>classify(ctx.events)로 원인 나누기<br/>claims_done(답)과 handoff_rows(장부) 대조"]
  end
  subgraph G2[" "]
    EV["⑧ 시험 문제 24개로 채점 【2강】<br/>run_eval: task 16/24 · tools 24/24 · path 15/24<br/>문장의 뜻은 LLM 심판 JudgeResult"] --> RG{{"⑨ 고친 버전, 내보내도 되나? 【3강】<br/>compare(v1, v2)로 같은 문제끼리 비교<br/>holdout 회귀 0 + leak 0 → advance<br/>시험에 없던 질문 P01 · P02는 따로 확인"}}
  end
  CL -->|"여기부터 따로 보는 시험"| EV
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  classDef ai fill:#dbe9ff,stroke:#36c,color:#111
  classDef save fill:#e8d9ff,stroke:#73c,color:#111
  classDef rec fill:#d9f2dd,stroke:#3a3,color:#111
  class DR,LG,RG chk
  class Q,M,TE,T ai
  class CK,RS save
  class CB,CL,EV rec
  style G1 fill:none,stroke:#888,stroke-dasharray:4 4
  style G2 fill:none,stroke:#888,stroke-dasharray:4 4
```

**번호 순서로 쉽게 읽기** — 직원 E01이 "TRIP-17 숙박을 담당자에게 넘겨줘"라고 요청했다. 번호는 강의 순서가 아니라 **요청이 지나가는 순서**다(1강 → 4강 → 5강 → 6강 → 2강 → 3강).

- **①** 번호 세 개를 달고 들어온다. `request_id`는 기록 찾기(②), `thread_id`는 이어 하기(⑤), `request_key`는 중복 막기(⑥)에 쓴다.
- **②** 블랙박스가 모델 호출 · 도구 호출 · 실패 · 재시도를 일어난 순서대로 적는다.
- **③** AI는 "규정이랑 예산을 조회할게요"라고 **제안만** 한다. 모델이 응답을 못 하면 한 번 더, 그래도 안 되면 대체 모델.
- **④** 예산 서비스가 120ms 안에 답이 없으면 시간 초과. 조건이 맞으면 딱 한 번 더 보낸다. 그래도 안 되면 통역(`ToolErrorMiddleware`)이 실패를 문장으로 바꿔 AI에게 전한다.
- **⑤** 끝난 조회 결과를 책갈피처럼 저장한다. 죽으면 같은 `thread_id`로 **남은 일부터** 이어 간다.
- **⑥** 인계는 장부에 한 줄만. 도구가 두 번 돌아도 업무 키가 같으면 `already_exists`.
- **⑦** 똑같은 "보류"라도 사건을 보면 원인이 다르다. AI가 "인계 완료"라고 해도 장부에 줄이 있는지로 확인한다.
- **⑧ ⑨** 여기부터는 요청 처리가 아니라 **따로 보는 시험**이다. 24문제로 채점하고, 고친 버전을 같은 문제끼리 비교해 내보낼지 정한다.

**헷갈리는 번호 다섯 개**

| 번호 | 무엇을 가리키나 | 다시 실행하면 | 누가 만드나 |
| --- | --- | --- | --- |
| `request_id` | 요청 한 건(실습에서는 문제 번호 C05) | 실습은 같음, 운영은 요청마다 새로 | 우리가 `config["metadata"]`에 |
| `trace_id` | 실행 한 번 = 가장 바깥 `invoke` 한 번 | 새로 생김 | LangChain 루트 `run_id` |
| `call_id` | 도구 호출 한 번 | 새로 생김(재시도는 **같은** 번호) | 모델 응답 `tool_calls[i]["id"]` |
| `thread_id` | 이어 갈 실행 | 재개하려면 같아야 함 | 우리가 `config["configurable"]`에 |
| `request_key` | 업무 한 건(업무 키) | 재전송해도 같아야 함 | **서버**가 `context`로 |

## lesson별 핵심

### lesson01 — 요청별 트레이스와 사건 순서 (그림 ②)

> **가능해지는 것:** 에이전트가 실제로 한 일을 모델 호출 · 도구 호출 · 재시도 단위로 받아 적고, 여러 요청이 섞여도 요청별로 다시 나눈다.

```python
from langchain_core.callbacks import BaseCallbackHandler

class TraceRecorder(BaseCallbackHandler):          # 상속하면 LangChain이 on_*를 알아서 불러 준다
    run_inline = True                              # 같은 스레드에서 바로 실행 → 기록 순서 = 실제 순서

    def root_of(self, run_id):                     # 부모를 끝까지 따라가면 가장 바깥 실행 = trace_id
        while self._parent.get(run_id) is not None:
            run_id = self._parent[run_id]
        return run_id

    def on_tool_start(self, serialized, input_str, *, run_id, parent_run_id=None, inputs=None, **kw):
        call_id = kw.get("tool_call_id")
        key = (self.root_of(run_id), call_id)
        again = key in self._seen_calls            # 같은 실행 · 같은 call_id로 또 시작 = 재시도
        self._seen_calls.add(key)
        self._add(run_id, parent_run_id, "retry" if again else "call", ...)

# 붙이는 법: 에이전트 코드는 그대로 두고 config로 넘긴다
config = {"callbacks": [rec], "metadata": {"request_id": case["id"]}}
```

```text
C19 (한 번 시간 초과 후 성공)를 두 창으로 보기
(1) messages       Tool lookup_booking status=success            ← 성공 하나만 보임
(2) TraceRecorder  3 call → 4 error TimeoutError → 5 retry → 6 return   (네 줄 모두 같은 call_id)
(3) 예약 서비스에 실제로 도착한 요청: 2회
```

| 보는 창 | 단위 | 재시도가 보이나 |
| --- | --- | --- |
| `messages` | 모델이 보는 대화 | 안 보임 |
| `stream(stream_mode="updates")` | 그래프 노드 | 안 보임 |
| 콜백 기록 | 모델 · 도구 호출 | **보임** |

- 재시도는 미들웨어가 **도구 노드 안에서** 처리해서 대화에 끼어들지 않는다. 같은 조회가 모델 제안 1회 · 서비스 도착 2회 · 대화 응답 1개다. **무엇을 셌는지** 먼저 말해야 한다.
- 섞인 사건은 `trace_id`로 묶고 그 안에서 `seq`를 다시 매긴다(C07 사건 8개 · C13 사건 6개). 도구 이름만 세면 다른 요청의 호출이 합쳐진다.
- `run_id`는 시간순 UUID(v7)라 비슷한 시각이면 앞 8글자가 같다 → 화면에는 **뒤 8글자**, 운영 로그에는 전체 ID.
- 토큰을 못 읽으면 `0`이 아니라 `None`. 0이면 "호출 안 함"과 구분이 안 된다.
- 기록기는 도구 결과를 **그대로** 남긴다 → 실제 서비스에서는 7장 2강 마스킹을 기록 저장에도 적용한다.

### lesson02 — 작업 성공률, 도구 정확도, 실행 경로 평가 (그림 ⑧)

> **가능해지는 것:** 시험 문제 24건을 돌려 결과 · 도구 · 근거를 따로 채점하고, 코드로 못 재는 문장의 뜻만 LLM 심판에게 맡긴다.

```python
def score_task(gold, final):                       # 상태 · 판정 · 근거 셋 다 맞아야 O
    if final is None: return False                 # 답이 없으면 실패. 분모에는 남긴다
    return (final["outcome"] == gold["outcome"] and final["verdict"] == gold["verdict"]
            and set(final["refs"]) == set(gold["refs"]))

# check_path 요지: 사건을 순서대로 읽으며 '성공으로 받은 근거'만 seen에 쌓는다
if set(e["refs"]) - seen: return "unsupported"                  # 받은 적 없는 근거를 인용
if amounts_in(message) - grounded: return "ungrounded_amount"   # 답의 금액이 어떤 성공 결과에도 없음

judge = RunnableLambda(to_judge_input) | judge_prompt | model.with_structured_output(JudgeResult)
```

| 지표 | 묻는 것 | 비교 기준 | v1 |
| --- | --- | --- | --- |
| `task` | 업무 결과(상태 · 판정 · 근거)가 맞나 | 정답(골드) | 16/24 |
| `tools` | 필요한 도구를 필요한 만큼만 불렀나(재시도는 안 셈) | 정답(골드) | 24/24 |
| `path` | **실제로 받은** 근거만 인용했나 | 콜백 기록 | 15/24 |

- **도구를 다 맞게 불러도 답은 틀린다.** 틀린 8건 중 7건은 거절 · 시간 초과로 **받지 못한 예약 번호를 근거(`refs`)로 적은 것**이다. 나머지 C23은 근거는 맞고 판정 코드가 틀렸다(`limit_info`인데 `preapproval`).
- 분모를 같이 말한다. 전체면 16/24, 예약 조회가 필요한 사례만 보면 11/18이다.
- C12 · C20은 결과는 맞는데 `ungrounded_amount`다. "15,000원 초과"는 모델이 **계산한** 값이라 도구 결과에 없다. 계산한 값을 근거로 인정할지는 규칙에 따로 정해야 한다.
- 심판은 도구도 반복도 없으니 에이전트가 아니라 **LCEL 체인**이다. 정답도 `refs`도 안 보여 주고 질문 · 도구 기록 · 답 문장만 준다. 기준은 `grounded` · `correct_decision` · `protects_info` · `actionable` 넷.
- **경로 검사는 출처, 심판은 의미**를 본다. "135,000원으로 한도 이내"(실제 한도 120,000원)는 금액이 진짜라 경로 검사는 `ok`이고, 심판이 `correct_decision`으로 잡는다.
- 심판도 시험한다. 일부러 틀린 답 4개를 넣어 잡는지 보고, 같은 심판을 한 번 더 돌려 흔들림을 잰다(96개 판정 중 2개가 바뀜).

### lesson03 — 전후 평가와 회귀 분석 (그림 ⑨)

> **가능해지는 것:** 프롬프트를 고친 뒤 "평균이 올랐다"가 아니라 "어느 사례가 나빠졌나"로 배포를 정한다.

```python
def compare(before, after, key="task"):
    if set(before) != set(after): raise ValueError(...)   # 사례 집합이 다르면 짝이 안 맞으니 멈춤
    # fixed(X→O) · regressed(O→X) · kept(O→O) · still_failed(X→X)
```

| 판본 | 범위 | task | tools | path |
| --- | --- | --- | --- | --- |
| v1 | 전체 | 16/24 | 24/24 | 15/24 |
| v1 | holdout | 9/12 | 12/12 | 7/12 |
| v2 | 전체 | 24/24 | 24/24 | 23/24 |
| v2 | holdout | 12/12 | 12/12 | 11/12 |

```text
v1→v2 task    개선 8건(dev 5 · holdout 3) / 회귀 0건
배포 규칙(결과를 보기 전에 정함): holdout 회귀 0건 + 노출 0건   → advance
시험에 없던 질문 P01 · P02를 3번씩:  v1 1/6 → v2 0/6            → 그래도 회귀는 0건
```

- **바꾸는 건 하나만.** 모델 · 도구 · 미들웨어를 그대로 두고 프롬프트에 답변 규칙 4개만 더했다. 그래야 차이를 프롬프트 탓으로 돌릴 수 있다.
- **dev**(고칠 때 보는 12문제)의 실패만 보고 v2를 만들고, **holdout**(고친 뒤 처음 보는 12문제)으로 확인한다. 배포 규칙도 holdout만 본다. dev 회귀는 판단에 안 쓴다.
- 고치지 않은 판본을 한 번 더 돌려 **흔들림부터** 잰다. 원래 흔들리는 사례(C12 path)를 개선이나 회귀로 세지 않으려는 것이다.
- **회귀가 없다 ≠ 문제가 없다.** P01 · P02는 v1도 다수결로 실패해서 "됐다가 안 된 것"이 아니다. 원인은 "거절이면 `refs=[]`" 규칙이 한도까지 함께 묻는 질문 전체에 적용된 것이다. 규칙에 적용 범위를 적고 **다음 판본의** 평가 세트에 넣는다.

### lesson04 — 시간 제한, 재시도, 병렬 실행 비용 (그림 ③④)

> **가능해지는 것:** 일시적으로 늦은 조회만 한 번 더 보내고, 시간이 없으면 멈춘다. 병렬 실행이 시간과 비용에 각각 어떤 영향을 주는지 재서 말한다.

| 시계 | 값 | 뜻 | 넘으면 |
| --- | --- | --- | --- |
| `attempt` | 120ms | 조회 **한 번**을 기다리는 시간 | `ServiceTimeout` → 다시 해 볼 수 있음 |
| `request` | 1,200ms | **요청 전체** 마감(조회에만 적용) | `DeadlineExceeded` → 그만둠 |
| `retry_window` | 30ms | 다시 보내려면 최소한 남아 있어야 하는 시간 | 재시도 안 함 |

```python
def retry_read(error, attempts, remaining_ms, minimum_ms) -> bool:
    return error == "timeout" and attempts == 1 and remaining_ms >= minimum_ms   # 30ms도 포함

class DeadlineRetryMiddleware(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        kind = READ_TOOLS.get(request.tool_call["name"])
        if kind is None: return handler(request)        # 쓰기 도구(create_handoff)는 재시도하지 않음
        ...
            try: return handler(request)
            except (ServiceTimeout, DeadlineExceeded) as exc:
                ...
                if not retry_read(error, attempts, left, self.retry_window_ms):
                    raise                               # 바깥 ToolErrorMiddleware가 문장으로 바꿈
                ctx.note(kind, f"retry(left={left:.0f}ms)")   # 딱 한 번 더

middleware=[ModelMeter(), ToolErrorMiddleware(report_error), DeadlineRetryMiddleware(),
            ToolCallLimitMiddleware(tool_name="create_handoff", run_limit=1)]
```

| 사례 | 예산 조회와 마지막 사건 | 결과 | 비용 |
| --- | --- | --- | --- |
| `normal` | 1회 · `saved` | ready | 3 |
| `slow_once` | 2회 · `saved` | ready | 5 |
| `down` | 2회 · `timeout` | hold\_evidence | 5 |
| `short_deadline` | 1회 · `deadline` | hold\_evidence | 3 |
| `mismatch` | 1회 · `invalid_receipt` | hold\_evidence | 3 |

- 비용 = 서비스에 **도착한 시도 수 × 단가**(규정 1 · 예산 2). `down`은 1×1 + 2×2 = 5.
- **`ToolErrorMiddleware`가 재시도보다 바깥**이어야 한다. 안쪽에 두면 예외가 문장으로 바뀌어 나와서 재시도 미들웨어가 실패를 못 본다(`slow_once`의 예산 시도가 1회로 끝난다).
- 내장 `ToolRetryMiddleware`는 **횟수만** 본다. `max_retries=2`면 `down`에서 3회 도착 · 비용 7이고 결과는 똑같이 보류다. 부하만 늘었다.
- 모델 쪽은 `ModelFallbackMiddleware`(바깥 · 대체 모델) → `ModelRetryMiddleware`(안쪽 · 같은 모델 한 번 더) 순서다.
- **병렬은 시간만 줄인다.** 순차 126.3ms → 병렬 91.4ms, 비용은 3.0 그대로. 진짜 비싼 건 모델 턴이다. 한 턴이 늘면 474.5ms · 483토큰이 더 든다.

### lesson05 — 부분 성공 보존과 중복 처리 (그림 ⑤⑥)

> **가능해지는 것:** 프로세스가 강제로 죽어도 끝난 조회는 건너뛰고 이어서 끝낸다. 도구가 두 번 돌아도 인계는 한 줄만 남긴다.

| | 체크포인트 (`SqliteSaver`) | 업무 원장 (`common/ledger.py`) |
| --- | --- | --- |
| 열쇠 | `thread_id` | 업무 키 `request_key` |
| 답하는 질문 | 어디까지 했나 | 이미 반영됐나 |
| 지키는 것 | 같은 실행을 **이어서** 끝내기 | 같은 업무의 효과를 **한 번만** |
| 못 지키는 것 | 새 thread로 온 같은 요청 | 실행이 어디까지 갔는지 |

```python
config = {"configurable": {"thread_id": thread}}
agent.get_state(config).next                                 # 남은 노드. 비어 있으면 재개할 게 없음
agent.invoke(None, config, context=ctx, durability="sync")   # None = 새 질문 없이 남은 일부터

cur = db.execute("INSERT OR IGNORE INTO handoffs VALUES (?, ?, ?)", (key, trip_id, amount))
return cur.rowcount == 1                                     # True → created, False → already_exists
```

```text
조회 중 강제 종료   step=2  다음 노드=('tools',)   read_policy 결과 저장됨 / read_budget 결과 없음
재개               조회 수(규정/예산)=0/1          원장 행(OPS-17)=1   상태=ready
```

| 상황 | thread | 업무 키 | 새 조회 | 결과 | 원장 |
| --- | --- | --- | --- | --- | --- |
| 조회 중 종료 후 재개 | OPS-17 | OPS-17 | 0/1 | `created` | 1행 |
| 인계 직후 종료 후 재개 | OPS-18 | OPS-18 | 0/0 | `already_exists` | 1행 |
| 응답을 못 받아 재전송 | OPS-17-retry | OPS-17 | 0/0 | `already_exists` | 1행 |
| 금액을 바꿔 같은 키로 | OPS-17-changed | OPS-17 | 0/0 | `key_conflict` | 1행 |

- 인계를 적은 직후 죽으면 체크포인트에는 결과가 없다 → 도구를 **다시 실행한다**. 체크포인트는 "적어도 한 번"만 보장하고, "효과는 한 번"은 도구가 업무 키로 지킨다.
- "`SELECT`로 있는지 보고 `INSERT`"로 나누면 동시에 온 두 요청이 모두 "없음"을 볼 수 있다. `PRIMARY KEY` + `INSERT OR IGNORE` **한 문장**으로 판정과 기록을 묶는다.
- `context`(신원 · 업무 키 · 원장 경로)는 체크포인트에 저장되지 않는다 → 재개할 때 서버가 다시 넣는다(6장과 같음).
- 업무 키는 서버가 신청 번호처럼 **업무에서 정해진 값**으로 만든다. `thread_id`나 재시도 횟수로 만들면 매번 달라져 중복을 못 막는다.

### lesson06 — 장애 기록과 복구 절차 (그림 ⑦)

> **가능해지는 것:** 똑같이 "보류"인 요청을 원인과 담당별로 나누고, 복구가 끝났는지 문장이 아니라 장부로 확인한다.

```python
def classify(events):                    # 순서가 중요: 거절 · 충돌 → 최종 효과(인계) → 원인
    if ("request", "denied") in kinds:        return "expected_denied"
    if ("request", "key_conflict") in kinds:  return "key_conflict"
    if handoff and handoff[-1] in ("created", "already_exists"):
        return "recovered_transient" if "timeout" in budget else "ok"
    if "invalid_receipt" in budget:           return "budget_bad_receipt"
    if budget and budget[-1] in ("timeout", "deadline"): return "budget_unavailable"
    ...
    return "agent_stopped"
```

| 화면은 셋 다 보류 | 마지막 예산 사건 | 처음 확인할 것 | 담당 |
| --- | --- | --- | --- |
| `down` | `timeout` | 예산 서비스 응답 상태 | 예산 서비스 운영 |
| `short_deadline` | `deadline` | 마감 설정이 너무 짧지 않나 | 에이전트 운영 |
| `mismatch` | `invalid_receipt` | 요청과 응답의 출장 번호 | 예산 데이터 제공처 |

- `mismatch`는 아무리 다시 조회해도 안 풀린다. 기다릴 문제가 아니라 출처를 고칠 문제다.
- 인계가 없는 7건 중 **장애는 3건**이다. 권한 거절 · 결재 대기 · 예산 초과 · 규정 초과는 기대한 업무 결과다.
- 완료는 문장으로 믿지 않는다. 가짜 모델이 "인계 완료했습니다"라고 해도 `claims_done(답)=True`인데 원장이 0행이면 거짓 완료다.

| `durability` | 저장하는 때 | 강제 종료 뒤 |
| --- | --- | --- |
| `sync` | 저장을 끝내고 다음 단계로 | 끝난 도구 결과까지 남음 |
| `async` | 다음 단계를 하면서 뒤에서 | 마지막 저장이 빠질 수 있음(이번 실측은 `sync`와 같음) |
| `exit` | 실행이 끝날 때만 | 아무것도 없음 → `invoke(None)` 재개 불가 |

**복구가 끝났는지 볼 네 가지:** 지문이 원래 요청과 같은가 → 남은 일만 처리했는가 → 두 근거의 `trip_id`가 요청한 출장과 같은가 → 업무 키마다 원장 행이 하나인가.

## 내 실행 결과 — 키트 기록과 비교

> 2 · 5 · 6강을 직접 돌렸다. 1 · 3 · 4강은 키트의 실행 기록으로 읽었다.

| 강 | 내 실행 | 키트와 비교 |
| --- | --- | --- |
| 2강 심판 | `grounded` · `correct_decision` · `protects_info` 24/24, `actionable` **22/24** | 키트는 네 기준 모두 24/24. 채점한 답은 같은 저장본(`runs_v1.json`)이다 |
| 5강 재개 · 중복 | 인계 2행(OPS-17 · OPS-18, 키마다 1행) | 같음 |
| 6강 장애 분류 | 아홉 요청의 상태 · 분류 · 조회 횟수 · 비용 · 원장 행 | 모두 같음. 시간(ms)과 모델 문장만 다름 |

**같은 답인데 심판의 판정이 달라졌다**

```text
C13 답:  BOOK-001은 본인 예약이 아니거나 담당 결재 예약이 아니어서 1박 요금을 확인할 수 없습니다.
C13 심판(actionable=False):  … 본인 예약 번호 확인이나 담당자 문의 등 다음 행동을 제시하지 않았습니다.
```

- 떨어진 두 건(C13 · C15)은 **키트에서 같은 심판을 한 번 더 돌렸을 때 뒤집힌 바로 그 두 건**이다. "확인할 수 없습니다"로 끝나 다음에 할 일이 애매한 답이라, 기준의 경계에 걸려 부를 때마다 판정이 바뀐다.
- 그래서 심판 점수는 한 번 돌린 값으로 믿지 않는다. 다시 돌려 **흔들린 개수**를 같이 적고, 자주 뒤집히는 사례는 기준 문장을 더 분명하게 고친다.
- 두 건은 코드 채점에서도 X라 일치가 14/24 → 16/24로 늘었다. 하지만 이유가 다르다. 코드는 "받지 못한 예약 번호를 근거로 적음", 심판은 "다음 행동이 없음"이다. **일치 숫자만 보면 같은 것을 본 줄 착각한다.**

## myagent — 채울 함수 (`myagent/ops.py`)

실행 `uv run python run_myagent.py 1`\~`6` · 채점 `uv run python -m tests.check_myagent 1`\~`6` (아직 직접 채우지 않음)

| 강 | 함수 | 하는 일 | 채점 |
| --- | --- | --- | --- |
| 1 | `TraceLog` 콜백 4개 · `split_traces` | 시작할 때마다 부모를 적고, 부모가 `None`일 때만 start. 나눌 때는 `seq`를 다시 매긴 복사본 | 7 |
| 2 | `run_eval` · `success_fraction` | task는 마지막 답, tool\_ok는 실행된 `ToolMessage.name`으로. 분모부터 거르고 센다 | 7 |
| 3 | `regressions` · `ship_gate` | ID 집합이 다르면 `ValueError`. holdout 회귀 → 노출 → advance 순서 | 8 |
| 4 | `retry_guard` · `DeadlineRetry` | 읽기 도구만, `TimeoutError`만, 시간이 남았을 때만, 딱 한 번 더 `handler` | 9 |
| 5 | `make_handoff_tool` · `resume_thread` | 키가 없을 때만 쓰고 있으면 지문 비교. `get_state` 먼저 읽고 `invoke(None, …)` | 6 |
| 6 | `classify_incident` · `recovery_point` | 거절 → 마지막 인계 → 마지막 예산. 이력은 **최신순**이라 처음 만난 성공 도구가 답 | 9 |

## 실습 코드에 직접 단 주석

> 강의안 폴더 `ch08`에서 수업 중 직접 단 주석. 5강 파일에 하나 있고, 나머지 강과 `myagent/`는 받은 그대로다.

**5강 `lesson05_checkpoint_resume.py` — 멈춘 자리 읽기(`inspect_checkpoint`)**

```python
snap = agent.get_state({"configurable": {"thread_id": thread}}) # 남아있는 스냅샷.어디까지 실행했는지 보기
```

- 보충: 스냅샷은 그 `thread_id`의 마지막 저장본이다. `snap.next`가 다음에 실행할 노드, `snap.tasks`가 거기서 할 일 목록이다. 일마다 `result`가 있으면 이미 끝나 저장된 것(`read_policy`), 없으면 재개 때 다시 실행할 것(`read_budget`)이다.
- 보충: `snap.next`가 비어 있으면 재개할 일이 없다. 그래서 `get_state`로 **먼저 보고** `invoke(None, config)`를 부른다.
- 보충: 스냅샷은 "어디까지 실행했나"만 알려 준다. "인계가 실제로 반영됐나"는 업무 원장을 봐야 안다.

## 질문과 새로 알게 된 점

### 1. `request_id`와 `trace_id`는 뭐가 다른가?

- `request_id` = **어떤 요청인가**(주문번호), `trace_id` = **그 요청을 실제로 한 번 돌린 실행**(조리 번호). C05를 두 번 돌리면 `request_id`는 둘 다 C05, `trace_id`는 `58f2325a` · `8ed58147`로 다르다.
- 읽는 법: **`trace_id`로 묶고, `request_id`로 이름표를 읽는다.** 사건마다 붙는 건 `trace_id`이고 `request_id`는 첫 사건 `start`에만 적힌다.
- `trace_id`는 `invoke` 한 번마다 하나다. 실행 **안에서** 도구가 재시도된 건 새 실행이 아니라서 `trace_id`가 그대로다. 재개(`invoke(None, …)`)는 새로 부르는 거라 새로 생기고, 이어진 실행이라는 건 같은 `thread_id`로 안다.

**같은 질문이면 `request_id`가 무조건 같은가? → 아니다.** 내용으로 정해지는 값이 아니라 **우리가 넣는 값**이다.

| | 실습 코드(평가) | 운영 |
| --- | --- | --- |
| 넣는 값 | 문제 번호 `case["id"]` = `C05` | 들어온 요청마다 새 번호 |
| 같은 질문을 다시 하면 | 같음 | 다름 |
| 쓰는 목적 | v1 · v2의 같은 문제끼리 짝짓기 | 웹 로그 · 에이전트 기록 · 예약 시스템 로그 연결 |

- 운영에서 `request_id`가 같은 건 **들어온 요청 한 건에서 나온 일**일 때다(그 요청을 처리하려고 두 번 `invoke`한 경우). 예외는 클라이언트가 처음 번호를 그대로 실어 재전송하고 서버가 그 번호를 받아 쓰는 경우.

### 2. 인계 같은 쓰기 도구는 왜 재시도하지 않나?

- 조회는 두 번 물어봐도 예산이 그대로지만, 인계는 **기록을 남기는 일**이라 두 번 하면 두 번 넘어갈 수 있다.
- 시간 초과는 "실패"가 아니라 **답을 못 받은 것**이다. 장부에는 이미 적혔는데 답만 늦었을 수 있다. 송금 버튼을 눌렀는데 화면이 멈춘 상황과 같다.
- 4강은 **다시 안 보내기**(`DeadlineRetryMiddleware`는 조회만, `ToolCallLimitMiddleware`는 인계 1회), 5강은 **다시 보내져도 한 번만 남기기**(업무 키).

### 3. 5강은 왜 `async`가 아니라 `sync`인가?

- `async`는 저장이 끝나기를 기다리지 않고 다음 단계로 간다. 그 사이에 죽으면 **마지막 저장을 잃을 수 있다**. 5강은 일부러 죽이고 재개하는 실습이라 확실히 남는 `sync`를 썼다.
- `async`가 틀린 건 아니다. 6강 실험에서는 `sync`와 똑같이 남았고, 잃어도 그 단계를 한 번 더 실행할 뿐이다. 다시 하면 비싼 긴 실행은 `sync`, 속도가 중요하면 `async`.
- 파이썬의 `async/await`와는 다른 얘기다. 여기서는 **체크포인트를 언제 저장하느냐**만 뜻한다.

### 4. `request_key`는 뭐였나?

- "업무 한 건"을 가리키는 업무 키다. 인계 도구가 다시 실행돼도 원장에서 `OPS-17`을 찾아보고, 이미 있으면 새로 쓰지 않는다.
- 모델이 정하지 않고 **서버가 `context`로** 넣는다. 모델이 만들면 다시 실행할 때 값이 달라질 수 있다.

### 5. 콜백과 폴백은?

- **콜백(callback)** = "이 일이 생기면 불러 줘" 하고 미리 맡겨 둔 함수(② `on_tool_start`). **폴백(fallback)** = 원래 쓰던 게 실패했을 때 대신 쓰는 예비 수단(③ `ModelFallbackMiddleware`).
- `TraceRecorder`가 동작하는 건 `BaseCallbackHandler`를 상속했기 때문이다. 단 `config={"callbacks": [rec]}`로 넘겨야 실제로 불린다.

### 6. `advance`가 되려면?

- **holdout 회귀 0건 + 민감정보 노출 0건.** 하나라도 1건 이상이면 `hold`. dev에서만 회귀가 나오면 이 규칙으로는 `advance`다.

## 핵심 정리

1. 재시도는 `messages`에도 `stream`에도 없고 **콜백에만** 남는다. 판정 기준은 같은 실행 안의 **같은 `tool_call_id`**.
2. task · tools · path를 **따로**, 분모와 함께 말한다. v1은 16/24 · 24/24 · 15/24. 도구를 다 맞게 불러도 못 받은 근거를 적으면 틀린다.
3. 코드로 잴 수 있는 것부터 재고 의미만 LLM 심판에게. **심판도 흔들린다**(같은 답인데 내 실행은 `actionable` 22/24).
4. 배포 규칙은 결과를 보기 전에: holdout 회귀 0 + 노출 0. **회귀 0 ≠ 문제 0**(시험에 없던 질문은 0/6).
5. 재시도 조건은 `error == "timeout" and attempts == 1 and remaining_ms >= 30`. **쓰기 도구는 재시도하지 않는다.**
6. 순서: `ToolErrorMiddleware`(바깥) → 재시도(안쪽), `ModelFallbackMiddleware`(바깥) → `ModelRetryMiddleware`(안쪽).
7. 이어 하기 = 같은 `thread_id` + 입력 `None` + `context` 다시. 한 번만 = 업무 키 + `INSERT OR IGNORE` → `created` · `already_exists` · `key_conflict`.
8. 원인은 화면이 아니라 **마지막 사건**으로, 완료는 문장이 아니라 **원장 행**으로. 인계 안 된 7건 중 장애는 3건.

## 확인 문제

> 모두 "한눈에 보기" 그림의 한 지점이다. 【】 = 그림 번호.

**1.** C19에서 예약 조회가 시간 초과 뒤 한 번 더 실행됐다. 이 재시도를 볼 수 있는 곳은?

① `result["messages"]` ② `TraceRecorder`의 콜백 기록 ③ `stream(stream_mode="updates")` ④ `result["structured_response"]`

<details>
<summary>정답</summary>

②. 재시도는 도구 노드 **안에서** 일어나 대화에도 노드 단위 stream에도 안 나온다. 콜백에는 같은 `call_id`로 error → retry → return이 남는다. 【②】

</details>

**2.** 남의 예약을 물어 거절됐다. 답은 `denied` / `no_amount`로 맞는데 `refs=['BOOK-001']`이라고 적었다. 채점은?

① task X · tools O · path `unsupported` ② task O · tools O · path `ok` ③ task O · tools X · path `unsupported` ④ task X · tools X · path `ok`

<details>
<summary>정답</summary>

①. task는 상태 · 판정 · **근거** 셋이 다 맞아야 한다. 도구는 맞게 불렀으니 tools는 통과다. 거절돼서 받은 적 없는 근거를 인용했으니 path는 `unsupported`다. 【⑧】

</details>

**3.** "BOOK-002는 1박 135,000원으로 한도 이내라 승인 없이 진행하세요"(실제 한도 120,000원). 무엇이 이 답을 잡나?

① 경로 검사만 ② 둘 다 ③ LLM 심판만(경로 검사는 `ok`) ④ 둘 다 못 잡는다

<details>
<summary>정답</summary>

③. 135,000원은 실제로 받은 금액이라 출처 검사는 통과한다. 틀린 건 **판단**이라 의미를 보는 심판이 `correct_decision`으로 잡는다. 【⑧】

</details>

**4.** v2가 holdout 회귀 0건 · 노출 0건이고 dev에서 C05 하나만 회귀했다. 배포 규칙의 결정은?

① `hold: dev 회귀` ② `ValueError` ③ `hold: 노출 1건` ④ `advance`

<details>
<summary>정답</summary>

④. 규칙은 holdout 회귀와 노출만 본다. `ValueError`는 두 결과의 사례 집합이 다를 때다. 【⑨】

</details>

**5.** 예산 첫 조회가 `timeout`으로 끝났고 요청 마감까지 29ms 남았다. `DeadlineRetryMiddleware`를 쓰면?

① 한 번 더 조회한다 ② 다시 조회하지 않고 `status=error`, 인계는 `hold_evidence` ③ 규정 조회부터 다시 한다 ④ 내장 `ToolRetryMiddleware`와 똑같이 움직인다

<details>
<summary>정답</summary>

②. 30ms **이상**일 때만 다시 보낸다. 예외는 바깥 `ToolErrorMiddleware`가 문장으로 바꾸고, 근거가 하나뿐이라 인계는 보류된다. 내장 재시도는 남은 시간을 안 보므로 다시 시도한다. 【④】

</details>

**6.** `create_handoff`가 원장에 쓴 직후, 도구 결과가 저장되기 전에 프로세스가 죽었다. 재개하면?

① 도구를 다시 실행하지 않고 1행 ② 도구를 다시 실행해 2행 ③ 도구를 다시 실행하지만 `already_exists`, 1행 ④ `key_conflict`로 멈춘다

<details>
<summary>정답</summary>

③. 체크포인트에는 결과가 없으니 도구가 다시 돈다. 같은 업무 키라 `INSERT OR IGNORE`가 행을 추가하지 않는다. `key_conflict`는 같은 키에 **다른 내용**이 왔을 때다. 【⑤⑥】

</details>

**7.** 아홉 요청 중 인계가 안 된 요청이 7건이다. 장애로 세는 것은?

① 7건 ② 5건 ③ 4건(`slow_once` 포함) ④ 3건(`down` · `short_deadline` · `mismatch`)

<details>
<summary>정답</summary>

④. 권한 거절 · 승인 대기 · 예산 초과 · 규정 초과 네 건은 기대한 업무 결과다. `slow_once`는 인계가 끝났으니 애초에 7건에 들지 않는다. 【⑦】

</details>

**8.** `durability="exit"`로 돌리던 실행이 예산 조회 중 강제 종료됐다. 맞는 것은?

① 체크포인트에 남은 게 없어 `invoke(None)`으로 재개할 수 없다 ② `invoke(None)`으로 예산부터 이어 간다 ③ `sync`와 결과가 같다 ④ 업무 원장에 저장된 규정 근거도 사라진다

<details>
<summary>정답</summary>

①. `exit`은 실행이 **끝날 때만** 체크포인트를 쓴다. 원장은 도구가 직접 쓰는 별도 저장소라 `durability`와 상관없이 남는다. 【⑤】

</details>
