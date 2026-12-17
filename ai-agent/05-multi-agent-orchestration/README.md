# 5장. 멀티에이전트 오케스트레이션

> AI Agent 5장 학습 기록. 1 \~ 4장은 에이전트 하나가 도구를 썼고, 5장은 **에이전트(Supervisor)가 다른 에이전트(담당자)에게 일을 맡긴다**.
> 사례: 직원이 "제 예약이 숙박비 한도 안인지" 묻고, Supervisor가 규정 담당과 예약 담당에게 나눠 맡긴다.
> 학습 범위는 5-1 \~ 5-4. 5-5 A2A는 참고용으로 요점만 남겼다.
>
> 5장의 한 문장: **Supervisor는 담당자를 감싼 위임 도구를 받는다. 제안은 모델, 허용은 RouteGuard, 근거는 도구가 발급한 원자료뿐.**

## 큰 흐름

```text
 직원 ─▶ Supervisor (create_agent, 위임 도구 2개)
            ├─ ask_policy_worker ─▶ 규정 담당 (create_agent, 도구 lookup_policy 하나)
            └─ ask_booking_worker ─▶ 예약 담당 (create_agent, 도구 lookup_booking 하나)
                                       └ 5강(참고): 다른 프로세스(A2A 서비스)로 옮김
```

| 강 | 핵심 한 줄 | 가능해지는 것 |
| --- | --- | --- |
| 5-1 역할별 입력 | 담당자를 `@tool`로 감싸고, 위임 입력은 스키마 필드 하나로 제한 | 담당자에게 필요한 값만 넘기고 메모 · 상위 대화가 새지 않음 |
| 5-2 라우팅 제어 | 제안은 모델, 허용은 `RouteGuard`(완료 → 필요 → 반복 → 한도) | 같은 담당자 중복 호출 · 필요 없는 위임 · 근거 없는 완료를 막음 |
| 5-3 보고 검증 | 스키마는 형식만, 값은 원자료와 `verify_report`로 대조 | 형식은 맞지만 출처가 없는 보고를 근거에서 뺌 |
| 5-4 구조 비교 | 체인 · 단일 · Supervisor를 같은 일 기준으로 실측 | 멀티에이전트가 정말 필요한지 숫자로 판단 |
| 5-5 A2A (참고) | 담당자를 다른 프로세스로, 신원은 토큰 · 원자료는 서명 | 다른 팀 에이전트에게 맡겨도 같은 검증 기준 유지 |

| 용어 | 뜻 |
| --- | --- |
| Supervisor | 다음에 누구에게 맡길지 **제안**하는 상위 에이전트. 직접 조회하지 않음 |
| 담당자(worker, 서브에이전트) | 도구 하나만 가진 작은 `create_agent`. 맡은 조회만 하고 구조화 보고를 냄 |
| 위임 도구 | 담당자 에이전트를 `invoke`하는 `@tool` 함수. Supervisor는 담당자가 아니라 이 도구를 받음 |
| 원자료(receipt) | 조회 도구가 서버 기록 `ctx.receipts`에 남긴 값. 보고를 대조하는 기준 |
| 보고(WorkerReport) | 담당자가 돌려주는 구조화 답(역할 · 자료 ID · 금액 · 한 줄 요약) |

- 공통 사례: 규정 POL-LODGE-01(1박 한도 120,000원, 영수증 필요), 예약 BOOK-001(1박 110,000원, 소유자 E01).
- 질문 유형: `simple` = 규정만(필수 근거 policy), `both` = 예약이 한도 안인지(policy + booking).
- 원칙은 1 \~ 4장과 같다: **모델은 제안만, 신원은 서버 세션에서, 근거는 도구가 발급한 원자료만.**

## 한눈에 보기 — 요청 하나가 지나가는 길 + 미들웨어 훅

> 확인 문제 1 \~ 8번이 모두 이 길의 다른 지점을 묻는다. 【】 = 문제 번호. 노란 칸 = 검사(여기서 거절 가능), 파란 칸 = 미들웨어가 붙은 호출, 보라 칸 = 상태.

```mermaid
flowchart TD
  Q["사용자(직원 E01) 질문"] --> SUP["Supervisor 모델 호출<br/>before_model: ModelCallLimit(6)<br/>wrap_model_call: UsageMiddleware 【5번】"]
  SUP --> TE["wrap_tool_call 바깥: ToolErrorMiddleware<br/>정해 둔 예외 → 문장"]
  TE --> RG{{"① wrap_tool_call 안쪽: RouteGuard<br/>decide_route 완료 → 필요 → 반복 → 한도<br/>【3번】"}}
  RG -->|"거절: handler 안 부름<br/>이유만 돌려줌"| SUP
  RG -->|"continue: handler 호출"| BR["② 위임 도구: 메시지 새로 쓰기<br/>args_schema 필드만 전달 【1번】"]
  BR --> W["담당자 에이전트 · worker.invoke 따로 실행<br/>before_model: ModelCallLimit(3)<br/>wrap_model_call: UsageMiddleware 【5번】<br/>after_model: ToolCallLimit 조회 1회"]
  W --> LK{{"③ wrap_tool_call: ToolErrorMiddleware 안<br/>조회 도구 권한 검사 · 신원 = 소유자?<br/>【2번 첫 거절】"}}
  LK -->|"통과 → 원자료 발급"| RP["ToolStrategy(WorkerReport)<br/>구조화 보고"]
  LK -->|"거절 → 원자료 없음<br/>AccessDenied → 문장"| RP
  RP --> VR{{"④ 위임 도구 안 verify_report<br/>원자료 → 보고 → 역할 → ID → 금액<br/>【2번 · 4번】"}}
  VR -->|"accepted: 원자료 돌려줌<br/>거절: ReportRejected → 바깥 ToolError가 문장으로"| SUP
  SUP -.->|"도구 호출 없이 답 끝"| FIN{{"⑤ after_agent(RouteGuard) · check_final<br/>근거 다 있나 → 답의 값이 근거와 같나<br/>【8번】"}}
  FIN --> OUT["complete / missing_result / unverified_answer"]
  subgraph A2A["5강 참고: 담당자가 다른 팀 서버일 때 ②와 ④ 사이"]
    AU["토큰 인증 · RemoteBrief 재검사"] --> TS["task 상태 = 일을 끝냈나<br/>남의 예약이어도 completed<br/>【6번】"]
    TS --> EN{{"check_envelope<br/>원자료 → actor → task_id → 서명<br/>【6번 · 7번】"}}
  end
  BR -.-> AU
  EN -.-> VR
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  classDef hook fill:#dbe9ff,stroke:#36c,color:#111
  classDef note fill:#e8d9ff,stroke:#73c,color:#111
  class RG,LK,VR,FIN,EN chk
  class SUP,TE,W hook
  class TS note
```

**미들웨어 훅 정리 (wrap\_model\_call vs wrap\_tool\_call)**

- **wrap\_model\_call** = 모델(LLM) 호출 한 번을 감싼다. `handler(request)` 앞뒤에서 재고 기록한다. 예: `UsageMiddleware`.
- **wrap\_tool\_call** = 도구 호출 한 번을 감싼다. `handler`를 안 부르면 도구가 실행되지 않는다 → 거절할 수 있다. 예: `RouteGuard`, `ToolErrorMiddleware`.
- before\_model · after\_model · after\_agent는 감싸지 않고 **전/후에 한 번** state를 본다 → 횟수 제한 · 끝 판정처럼 "볼 것만 보는" 일.
- 같은 훅이 여러 개면 **목록 앞쪽이 바깥**. Supervisor는 `ToolErrorMiddleware`(바깥) → `RouteGuard`(안쪽) → 위임 도구 순서라, 위임 도구에서 난 `ReportRejected`를 바깥 `ToolErrorMiddleware`가 문장으로 바꾼다.
- 담당자는 `worker.invoke`로 **따로** 돌아서 자기 미들웨어를 따로 가진다 → 담당자 토큰은 Supervisor 결과에 없고, 같은 context에 모아야 한다.

| 미들웨어 | 붙은 곳 | 훅 | 하는 일 | 강 |
| --- | --- | --- | --- | --- |
| `UsageMiddleware` | Supervisor · 담당자 | **wrap\_model\_call** | 모델 호출 한 번을 감싸 토큰 · 시간을 같은 `context.usage`에 기록 | 4강(1강부터 붙어 있음) |
| `ModelCallLimitMiddleware` | Supervisor(6) · 담당자(3) | before\_model · after\_model | 모델 호출 횟수 상한, 넘으면 `end` | 1강 |
| `ToolCallLimitMiddleware` | 담당자 | after\_model | 모델 응답의 tool\_calls를 세어 조회 1회로 제한 | 1강 |
| `ToolErrorMiddleware` | Supervisor · 담당자 | **wrap\_tool\_call** | 정해 둔 예외(`AccessDenied` · `ReportRejected`)를 모델이 읽을 문장으로 | 1 · 3강 |
| `RouteGuard` | Supervisor | **wrap\_tool\_call** + after\_agent | 위임 허용 판정(①) + 끝날 때 finish 판정(⑤) | 2강 |

### 검사 순서 표

| 검사 | 언제 | 1번째 | 2번째 | 3번째 | 4번째 | 5번째 |
| --- | --- | --- | --- | --- | --- | --- |
| ① `decide_route` (RouteGuard) | 위임 전 | 완료 제안? | 필요한 담당? | 이미 맡김? | 한도? | – |
| ③ 조회 도구 권한 | 담당자가 조회할 때 | 신원 = 소유자? | – | – | – | – |
| ④ `verify_report` | 담당자 보고 뒤 | **원자료** | 보고 | 역할 | ID | 금액 |
| 5강 `check_envelope` | 원격 보고 뒤 | **원자료** | actor | task\_id | 서명 | – |
| ⑤ `check_final` | 최종 답 | **근거 다 있나** | 모르는 ID | 모르는 금액 | 한도 판정 | – |

> 공통 규칙: 모든 검사는 **근거(원자료)가 있나**를 먼저 보고, 그다음에 값이 맞는지 본다. 그래서 값이 맞아도 원자료가 없으면 `no_receipt` · `missing_result`.

## lesson별 핵심

### lesson01 — Supervisor와 역할별 입력 설계

> **가능해지는 것:** 담당자를 도구처럼 부르고, 담당자에게는 이번 일에 필요한 필드 하나만 새 메시지로 넘긴다. 인사 메모나 상위 대화는 담당자에게 가지 않는다.

```python
# 담당자 = 도구 하나만 가진 create_agent
booking_worker = create_agent(
    llm, tools=[lookup_booking],
    response_format=ToolStrategy(WorkerReport),            # 답 = 구조화 보고
    context_schema=TripContext,                            # 세션은 서버가 context로
    middleware=[UsageMiddleware("booking_worker"), ToolErrorMiddleware(report_error),
                ToolCallLimitMiddleware(tool_name="lookup_booking", run_limit=1),
                ModelCallLimitMiddleware(run_limit=3, exit_behavior="end")],
)

# 위임 도구 — Supervisor가 받는 것
class BookingBrief(BaseModel):
    model_config = ConfigDict(extra="forbid", arbitrary_types_allowed=True)
    booking_id: str = Field(pattern=r"^BOOK-\d{3}$")       # 넘길 수 있는 건 이것 하나
    runtime: ToolRuntime                                   # 모델 스키마에서 빠짐

@tool(args_schema=BookingBrief)
def ask_booking_worker(booking_id: str, runtime: ToolRuntime) -> str:
    ctx = runtime.context
    messages = BRIEF_PROMPT.format_messages(role="booking", brief=json.dumps({"booking_id": booking_id}))
    ctx.receipts.pop("booking", None)                      # 지난 위임의 원자료 비우기
    result = booking_worker.invoke({"messages": messages}, context=ctx)   # 서브에이전트 실행
    verdict = verify_report("booking", result.get("structured_response"), ctx.receipts.get("booking"))
    if verdict != "accepted":
        raise ReportRejected(verdict)                      # → Supervisor에게 status=error
    return json.dumps({"worker": "booking", "verified": True, **receipt})   # 담당자 문장 X, 원자료 O
```

```text
담당자에게 실제로 보낸 입력 (ctx.dispatch_log)
  policy   필드=['topic']      메모 포함=False
  booking  필드=['booking_id'] 메모 포함=False
evidence=['POL-LODGE-01', 'BOOK-001'] verdict=within_limit  서버 판정: complete

같은 질문, 세션 E02 (BOOK-001 소유자는 E01)
  조회 booking 오류=booking_denied → 보고 대조 no_receipt → ReportRejected
  evidence=['POL-LODGE-01'] verdict=unknown  서버 판정: missing_result
```

- **Supervisor에게 주는 건 담당자 에이전트가 아니라 그걸 invoke하는 위임 도구** = "서브에이전트를 도구로 쓴다".
- 위임 메시지는 `ChatPromptTemplate`으로 **새로** 만든다. `state["messages"]`를 통째로 넘기면 메모 · 다른 담당자 결과 · 오류 문장까지 넘어가고 토큰도 는다.
- `ToolStrategy(WorkerReport)`: 보고 스키마를 **도구 하나처럼** 보여 주고, 그 호출 인자를 `structured_response`로 꺼낸다.
- Supervisor는 첫 턴에 두 담당자를 **병렬로** 불렀다 → Supervisor 호출 2회(위임 1 + 최종 답 1).
- **입력 제한 ≠ 권한 검사.** 예약 번호는 "무엇을 찾을지", 읽어도 되는지는 "누가 요청했는지"(`ToolRuntime.context`)로 정한다. 신원은 위임 인자로 넘기지 않는다.

| 막은 장치 | 바꾼 조건 | 결과 |
| --- | --- | --- |
| 위임 스키마 `extra="forbid"` | 위임 인자에 `internal_note` 끼워 넣기 | 담당자 실행 전 거절 |
| 조회 도구 안 소유자 검사 | 같은 예약 번호를 E02 세션에서 | `booking_denied` → `no_receipt` |

### lesson02 — Supervisor 라우팅과 반복 호출 제어

> **가능해지는 것:** "한 번 더 확인시켜 줘" 같은 요청에 모델이 같은 담당자를 또 부르려 해도, 코드가 허용 여부를 정해 중복 · 불필요 위임과 근거 없는 완료를 막는다.

```python
def decide_route(proposed, required, verified, used, limit):    # 검사 순서가 곧 정책
    if proposed == "finish":
        return "complete" if set(required) <= set(verified) else "missing_result"
    if proposed not in required: return "route_denied"     # 이 질문에 필요 없는 담당자
    if proposed in verified:     return "repeat"           # 이미 맡긴 담당자
    if used >= limit:            return "limit"            # 위임 예산 소진
    return "continue"

class RouteGuard(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        role = DELEGATE_TOOLS.get(request.tool_call["name"])
        if role is None:
            return handler(request)
        ctx = request.runtime.context
        with ctx.lock:                                     # 병렬 위임에서 판정 + 차감을 한 번에
            taken = list(ctx.verified) + sorted(ctx.in_flight)   # 진행 중인 위임도 '맡긴 일'
            reason = decide_route(role, ctx.required, taken, ctx.used, ctx.max_calls)
            if reason == "continue":
                ctx.used += 1; ctx.in_flight.add(role)
        if reason != "continue":
            return ToolMessage(f"{reason}: …", tool_call_id=…, status="error")   # handler 안 부름
        return handler(request)                            # 여기서만 담당자 실행

    def after_agent(self, state, runtime):                 # 모델이 답을 끝낸 시점 = finish 제안
        decide_route("finish", …)
```

```text
가짜 모델(규정 → 규정(실수) → 예약 → 최종):
  RouteGuard 있음: 위임 ['policy', 'booking']            판정 [continue, repeat, continue, complete]
  RouteGuard 없음: 위임 ['policy', 'policy', 'booking']  (중복 위임 3회)
```

- 거절은 예외가 아니라 `ToolMessage(status="error")` → 모델이 다음 턴에 읽고 고칠 수 있다.
- `in_flight`: 첫 위임 보고가 오기 전(verified가 비어 있음)에도 같은 턴의 중복 병렬 호출을 막는다.
- 인자 형식이 틀린 호출은 판정 전에 스키마부터 확인해 **위임 예산을 쓰지 않는다**.
- stream에서 before\_model · after\_model · after\_agent는 노드로 보이지만, `wrap_tool_call`은 tools 노드 **안의** 감싸기라 안 보인다 → 판정은 `route_log`에서 읽는다.
- 실제 모델은 이번엔 반복하지 않았다 → 가드 효과는 **실수를 고정한 가짜 모델**로 확인한다.
- 반복 검사가 한도 검사보다 먼저인 이유: 순서를 바꾸면 실행 수는 같아도 통계가 "모델이 반복함" → "예산 부족"으로 바뀌어 잘못된 개선(예산 증액)으로 간다.

| 사례(녹화 모델) | 두 번째 제안 | 판정 | 고칠 곳 |
| --- | --- | --- | --- |
| repeat | policy(이미 검증) | `repeat` | Supervisor의 다음 담당자 선택 |
| limit | booking(새 역할) | `limit` | 위임 예산 설정 |
| early | finish | `missing_result` | 완료 선언 시점 |

### lesson03 — 에이전트 보고와 도구 근거 검증

> **가능해지는 것:** 담당자 보고가 형식은 맞아도 이번 조회에서 도구가 발급한 값인지 확인해서, 출처 없는 숫자나 변조된 보고를 근거에서 뺀다.

```python
class WorkerReport(BaseModel):
    worker: Literal["policy", "booking"]
    ref: str                                 # 조회 도구가 돌려준 id 그대로
    amount: StrictInt                        # "110000" · True 거절
    note: str = Field(max_length=200)

def verify_report(role, report, receipt):    # 원자료 → 보고 → 역할 → ID → 금액
    if receipt is None:                 return "no_receipt"     # 조회 거절 · 도구 안 부름
    if report is None:                  return "no_report"
    if report.worker != role:           return "wrong_worker"
    if report.ref != receipt["id"]:     return "wrong_ref"
    if type(report.amount) is not int or report.amount != receipt["amount"]:
                                        return "wrong_amount"
    return "accepted"

answer_chain = ANSWER_PROMPT | llm.with_structured_output(FinalAnswer)   # 검증 뒤 문장 = 체인 1회
```

```text
with_structured_output 보고(BOOK-001, 110000, 값은 정답과 같음) · 원자료 없음 → no_receipt
fault=ok             → accepted     서버 판정=complete
fault=wrong_ref      → wrong_ref    서버 판정=missing_result
fault=amount_changed → wrong_amount 서버 판정=missing_result
```

| 검사 단계 | 검사하는 것 |
| --- | --- |
| Pydantic 스키마 | 보고 형식 · 자료형 |
| `verify_report`(위임 도구 안) | 원자료의 역할 · ID · 금액 (note는 안 봄) |
| `check_final`(서버) | 최종 답의 근거 ID · "○○○원" 금액 · 한도 판정 |

- 스키마는 **형식**만 안다. 근거는 "맞는 숫자"가 아니라 **"이번 조회에서 도구가 발급한 숫자"**.
- 대조는 보고를 받은 즉시 **위임 도구 안에서** → 틀린 보고는 Supervisor 대화에 들어가지도 않는다.
- E02의 `ref='NONE'`이 `wrong_ref`가 아니라 `no_receipt`인 이유: 원자료부터 보기 때문. 권한 문제와 보고 문제를 통계에서 구분한다.
- 위임 시작 때 `ctx.receipts.pop()`으로 비우는 이유: 안 비우면 두 번째 조회가 거절돼도 첫 원자료로 `accepted`가 날 수 있다.
- 검증 뒤 남은 일은 "값을 문장으로 옮기기"뿐 → 에이전트 대신 LCEL 체인(모델 1회).
- `check_final`은 **틀린 값**은 잡아도 **빠진 사실**은 못 잡는다 → 영수증 조건처럼 빠지면 안 되는 문장은 서버(`compose`)가 만든다.

### lesson04 — 단일 에이전트와 멀티에이전트 비교

> **가능해지는 것:** 같은 질문을 체인 · 단일 에이전트 · Supervisor 팀으로 돌려, 같은 일을 끝냈는지 먼저 보고 호출 · 토큰 · 지연으로 운영 구조를 고른다.

```python
class UsageMiddleware(AgentMiddleware):
    def wrap_model_call(self, request, handler):           # 모델 호출 한 번을 감싼다
        start = time.perf_counter()
        response = handler(request)
        usage = getattr(response.result[0], "usage_metadata", None) or {}
        request.runtime.context.usage.append({"agent": self.agent_name, "input": usage.get("input_tokens", 0), …})
        return response
```

```text
Supervisor: result['messages']의 AIMessage 2개 → 입력 토큰 1110
            UsageMiddleware 기록 6건            → 입력 토큰 2568 (담당자 4회 1458 포함)

질문    구조        완료  모델호출  입력토큰  출력토큰  위임  지연(초)
simple  chain      3/3      1.0       487        71   0.0     1.58
simple  single     3/3      2.0       954        91   0.0     3.00
simple  supervisor 3/3      4.0      1761       179   1.0     5.42
both    chain      3/3      1.0       508        78   0.0     1.74
both    single     3/3      2.0      1027       133   0.0     2.87
both    supervisor 3/3      6.0      2568       300   2.0     5.70
```

| 구조 | 예약 조회를 정하는 곳 |
| --- | --- |
| chain | 파이썬 조건문(`BOOKING_ID.search`) |
| single | 단일 에이전트가 `lookup_booking` 직접 호출 |
| supervisor | Supervisor → `ask_booking_worker` → 담당자 |

- 담당자는 위임 도구 안에서 따로 invoke되므로 그 AIMessage가 Supervisor 결과에 없다 → **같은 context로 모으는 미들웨어**가 필요하다.
- **먼저 같은 일을 끝냈는지**(근거 · verdict · 서버 판정) 확인 → 18회 모두 complete, 조회 수도 같음. 늘어난 건 호출과 위임뿐.
- Supervisor는 단일 대비 모델 호출 2 \~ 3배, 토큰 약 1.9 \~ 2.5배, 지연 약 1.8 \~ 2.0배. 비용 순서: 체인 < 단일 < Supervisor.
- 역할을 나눌 조건: 팀별로 담당자를 따로 운영하며 각자 승인 · 감사 기록이 필요할 때, 담당자가 예외 조항 선택 · 긴 문서 요약 같은 자체 판단을 할 때.
- 지연은 한 번 잰 값으로 고르지 않는다. 운영에서는 p50 · p95.
- **내 실행**(`outputs/compare_runs.json`): 18회 모두 complete, 모델 호출 · 입력 토큰은 위 표와 같다. 지연만 달랐다(supervisor simple · both 평균 6.84초, chain 1.65 · 1.99초) → 지연은 흔들리고 호출 · 토큰은 구조가 정한다.

### lesson05 — A2A로 다른 팀 에이전트 부르기 (참고)

- A2A = 다른 서비스의 **에이전트**를 부르는 프로토콜(MCP는 다른 서비스의 **도구**). 서버 = Agent Card(누구 · 무엇 · 어디 · 어떤 인증) + `AgentExecutor`.
- 신원은 본문이 아니라 헤더 토큰, 입력은 서버가 `RemoteBrief`(`extra="forbid"`)로 재검사.
- **task 상태 ≠ 업무 판정.** 남의 예약도 task는 `completed`(담당자가 "확인 못 함"을 보고하고 일을 끝냄) → 원자료 봉투가 있어야 근거.
- `check_envelope`: 원자료 → actor → task\_id → HMAC 서명. 서명에 신원 · task까지 묶어야 "진짜 영수증 재사용"을 잡는다.
- 결과는 JSON text 파트로. data 파트는 `110000.0`이 되어 StrictInt · 서명 대조가 깨진다 → 직렬화 형식도 계약.
- Supervisor의 `ask_booking_worker`는 이름 · 스키마는 같고 안쪽만 A2A 호출로 바뀐다. `RouteGuard` · `check_final`은 그대로.

## myagent — 채울 함수 (`myagent/team.py`)

실행 `uv run python run_myagent.py 1`\~`5` · 채점 `uv run python -m tests.check_myagent 1`\~`5` (아직 직접 채우지 않음)

| 강 | 함수 | 하는 일 |
| --- | --- | --- |
| 1 | `brief_messages` · `delegate_tool` | 필드로 새 위임 메시지 · `StructuredTool.from_function`으로 담당자를 감싸 `context=runtime.context`로 invoke |
| 2 | `decide_route` · `RouteGuard` | 필요 → 반복 → 한도 판정 · 잠금 안에서 판정과 차감, 거절이면 `handler` 안 부르고 ToolMessage(error) |
| 3 | `build_worker` · `verify_report` | `ToolStrategy(report_schema)` + 호출 상한 담당자 · 원자료 → 보고 → 역할 → ID → 금액 |
| 4 | `UsageLog` · `tally` | `wrap_model_call`에서 `usage_metadata`를 공유 목록에 · 합산 |
| 5 | `make_request` · `read_task` | (참고) A2A 요청 만들기 · Task에서 상태 · JSON 파트 · 사유 읽기 |

## 실습 코드에 직접 단 주석

| 파일 · 위치 | 내 주석 | 메모 |
| --- | --- | --- |
| `lesson01` 담당자 `response_format=ToolStrategy(WorkerReport)` | `#스키마규정` | 맞다. 답을 자유 문장 대신 `WorkerReport` 형식으로 받는다. 형식만 정하고 값 대조는 3강 `verify_report` |
| `lesson01` 담당자 `ModelCallLimitMiddleware(run_limit=3)` | `# 담당자가 헛돌지 않게 Toolcall에 대한 Limit` | 정정: **모델 호출** 상한이다(담당자 모델을 최대 3번). 도구 호출 상한은 바로 위 `ToolCallLimitMiddleware(tool_name=…, run_limit=1)` |
| `lesson03` 1절 `response_format` | `# ToolStrategy: 스키마를 코드검사` | 맞다. 스키마를 도구처럼 보여 주고 받은 인자를 Pydantic이 검사한다. 단 형식까지만(`int_type` · `literal_error`), 원자료와 같은 값인지는 못 본다 |
| `lesson03` 4절 제목 | `# 간단한작업은 굳이 에이전트 안쓰고 LCEL체인으로 invoke` | 맞다. 기준은 "간단함"보다 **남은 판단이 없음**: 검증 뒤엔 값을 문장으로 옮기기만 남아 모델 1회면 된다 |
| `lesson04` 3절 평균 출력 | `# 유연한작업이면 agent, 여러개를만들어야하면 멀티 agent. 담당자가 정해져있는 명확한일이면 chain.` | 방향은 맞다. chain은 경로를 코드(정규식)로 정할 수 있을 때. 멀티는 담당자 "개수"보다 팀별 운영 · 승인 · 감사가 따로 필요하거나 담당자가 자체 판단을 할 때. 이 사례는 셋 다 complete라 chain이 가장 싸다 |

## 질문과 새로 알게 된 점

### 1. "직원 질문"은 무엇인가
- 사용자 입력 그 자체. 출장 간 직원이 "제 예약(BOOK-001)이 숙박비 한도 안인가요?"라고 묻는 문장이 Supervisor의 첫 HumanMessage다.
- E01 · E02는 그 직원의 **로그인 세션(신원)**. 질문 문장이 아니라 서버가 `context`로 넣는다. 같은 문장을 E02 세션으로 보내면 남의 예약이라 `booking_denied`.

### 2. RouteGuard와 decide\_route는 무엇이 다른가
- `decide_route` = **판정하는 함수**. (제안된 담당, 필요한 담당, 검증된 담당, 쓴 횟수, 한도)를 받아 `continue` · `repeat` · `limit` · `route_denied` · `complete` · `missing_result` 중 하나를 돌려줄 뿐 아무것도 막지 않는다.
- `RouteGuard` = 그 판정을 **집행하는 미들웨어**. `wrap_tool_call`에서 위임 도구 호출을 가로채 `decide_route`를 부르고, `continue`일 때만 `handler`를 불러 담당자를 깨운다. 아니면 이유만 담은 `ToolMessage(status="error")`.
- 비유: decide\_route = 규정집, RouteGuard = 규정집을 보고 문을 열어 주는 경비원. `after_agent`에서도 같은 규정집으로 finish 판정을 한다.

### 3. wrap\_tool\_call 말고 wrap\_model\_call도 있다
- 둘 다 "감싸기" 훅인데 감싸는 대상이 다르다. **모델 호출 한 번** = `wrap_model_call`(`UsageMiddleware`가 토큰 기록), **도구 호출 한 번** = `wrap_tool_call`(`RouteGuard` · `ToolErrorMiddleware`가 거절 · 예외 처리).
- `handler`를 부르면 실제 호출이 일어나고, 안 부르면 일어나지 않는다. 그래서 거절은 `wrap_tool_call`에서, 계측은 `wrap_model_call`에서 한다.
- 횟수 제한은 감싸기가 아니라 before\_model · after\_model(`ModelCallLimitMiddleware` · `ToolCallLimitMiddleware`). 설치된 langchain 소스로 훅 자리를 확인했다(`ToolCallLimitMiddleware`는 after\_model만).
- 위 "한눈에 보기" 그림에 훅 자리를 모두 표시해 두었다.

## 핵심 정리

1. Supervisor는 담당자 에이전트가 아니라 담당자를 invoke하는 **위임 도구**를 받는다. 담당자는 도구 하나만 가진 작은 `create_agent`.
2. 위임 입력은 `args_schema` 필드 하나로 제한하고, 위임 메시지는 새로 만든다. 상위 대화 · 메모는 넘기지 않는다.
3. 입력 제한과 권한 검사는 다른 장치다. 신원은 `runtime.context`로 담당자까지 전달하고, 권한은 조회 도구 안에서 본다.
4. 제안은 모델, 허용은 `RouteGuard`. 순서는 완료(근거) → 필요 → 반복 → 한도, 진행 중인 위임도 센다.
5. 가드 효과는 실제 모델이 아니라 실수를 고정한 가짜 모델 테스트로 확인한다.
6. 스키마는 형식만, 값은 이번 조회의 원자료와 `verify_report`로 대조한다. 대조는 위임 도구 안에서.
7. 구조 비교는 같은 일을 끝냈는지부터. 서브에이전트 토큰은 같은 context로 모은다. 비용은 체인 < 단일 < Supervisor.
8. (참고) A2A로 경계를 넘으면 신원은 헤더 토큰, 입력은 서버 재검사, 원자료는 신원 · task까지 묶어 서명. task 상태와 업무 판정은 따로 본다.

## 확인 문제

> 모두 "한눈에 보기" 그림의 한 지점이다. 그림의 【번호】를 같이 보면 된다.

**1.** Supervisor가 예약 담당에게 일을 맡길 때 담당자가 받는 메시지는?

① Supervisor 대화 전체(`state["messages"]`) ② `args_schema`를 통과한 필드로 새로 만든 메시지 한 줄 ③ 직원 요청 원문 그대로 ④ Supervisor의 시스템 프롬프트

<details>
<summary>정답</summary>

②. `BRIEF_PROMPT.format_messages`로 새로 만든다. 팀장이 회의록 전체가 아니라 쪽지 한 장("BOOK-001 요금 확인")만 주는 것. 쪽지 양식 = `BookingBrief`(칸 하나, `extra="forbid"`). 그림 ②.

</details>

**2.** 같은 질문을 E02 세션으로 보냈다(BOOK-001 소유자는 E01). 거절이 처음 일어난 곳은?

① 위임 스키마 `extra="forbid"` ② `RouteGuard` ③ `check_final` ④ 조회 도구 `lookup_booking`의 소유자 검사

<details>
<summary>정답</summary>

④. RouteGuard는 필요 · 반복 · 한도만, 스키마는 형식만 본다 → 둘 다 통과. "누구 예약인가"는 장부를 가진 조회 도구만 안다 → `booking_denied`. 그 뒤는 연쇄: `verify_report`=`no_receipt`, `check_final`=`missing_result`. 그림 ① → ② → ③(첫 거절) → ④ → ⑤.

</details>

**3.** both 질문, `max_calls=1`, policy만 검증됐고 `used=1`이다. Supervisor가 policy를 다시 제안하면 `decide_route` 판정은?

① repeat ② limit ③ route\_denied ④ continue

<details>
<summary>정답</summary>

①. 위에서부터 묻고 처음 걸린 곳에서 멈춘다: finish 아님 → 필요한 담당 맞음 → **이미 검증됨** → `repeat`. 한도까지 안 간다. 순서를 바꾸면 `limit`으로 기록돼 "예산 부족"으로 잘못 읽힌다. 그림 ①.

</details>

**4.** `with_structured_output(WorkerReport)`로 정답과 같은 값(BOOK-001, 110000)을 채운 보고를 원자료 없이 대조하면?

① accepted ② wrong\_ref ③ no\_receipt ④ wrong\_amount

<details>
<summary>정답</summary>

③. 양식만 채웠지 조회 도구를 안 불렀다. 영수증 없이 "11만 원 썼어요"라고 말만 한 것. `verify_report`는 원자료부터 보므로 값 비교까지 안 간다. 그림 ④.

</details>

**5.** Supervisor의 `result["messages"]`만 합하면 입력 토큰이 1110인데 실제로는 2568이다. 왜 차이가 나고 어떻게 재야 하나?

<details>
<summary>정답</summary>

담당자는 위임 도구 안에서 `worker.invoke`로 따로 실행되어 그 모델 호출 4회(입력 1458)가 Supervisor 결과에 안 남는다. 1110 + 1458 = 2568. 모든 에이전트에 `UsageMiddleware`(wrap\_model\_call)를 붙여 같은 `context.usage`에 모은다. 그림 파란 칸.

</details>

**6.** (5강 참고) A2A로 E02 토큰을 써서 남의 예약(BOOK-001)을 맡기면 task 상태는?

① completed ② rejected ③ auth\_required ④ failed

<details>
<summary>정답</summary>

①. 인증 · 형식은 통과, 담당자가 "확인하지 못했다"고 보고하며 일을 마친다. "배송 완료인데 상자가 빈" 상태 → `check_envelope`가 `no_receipt`. 토큰 없음 = `auth_required`, 본문에 `actor` 끼우기 = `rejected`.

</details>

**7.** (5강 참고) A2A 원자료 서명에 `receipt`만이 아니라 `actor`와 `task_id`까지 묶는 이유는?

<details>
<summary>정답</summary>

원자료만 서명하면 E01 요청에서 받은 진짜 도장 찍힌 영수증을 E02 요청이나 다른 task에 그대로 끼워도 서명이 맞는다. 신원 · task까지 묶어야 `wrong_actor` · `wrong_task`로 재사용을 잡는다.

</details>

**8.** 녹화 모델이 규정만 조회한 뒤 "한도 이내입니다"와 `verdict=within_limit`을 붙여 끝냈다(early). 서버 판정은?

① complete ② missing\_result ③ limit ④ repeat

<details>
<summary>정답</summary>

②. 완료는 모델 선언이 아니라 검증된 근거로 판정한다. 필요 {policy, booking} 중 {policy}뿐 → `after_agent` finish 판정과 `check_final` 모두 `missing_result`. (`unverified_answer`는 근거는 다 있는데 답에 확인 안 한 값이 섞인 경우.) 그림 ⑤.

</details>
