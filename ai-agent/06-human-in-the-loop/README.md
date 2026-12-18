# 6장. Human-in-the-Loop — 멈추고, 사람이 정하고, 이어 간다

> AI Agent 6장 학습 기록. 1 \~ 5장은 모델이 제안하면 **코드가** 허용 · 거절을 정했다. 6장은 돈이 나가는 일 앞에서 **멈추고**, **사람(결재자)의 결정**을 받아 **이어 간다**.
> 사례: 직원 E01이 출장 예약 확정을 요청한다. 한도 120,000원을 **넘는** 신청은 지정 결재자 A01의 결재를 받아야 집행 원장에 기록된다.
> 학습 범위는 lesson01 \~ 04. 강의 Notion · 키트 ZIP · PPT(40장)와 대조했다. 출력은 키트의 `outputs/run_log.txt` 실행 기록이다.
>
> 6장의 한 문장: **멈춤 → 재개 → 검사 → 한 번만.** 언제 멈출지는 코드(`gate`)가, 계속할지는 사람이, 그 사람의 회신이 진짜인지는 창구 코드가, 반영됐는지는 원장이 정한다.

## 큰 흐름

| 강 | 핵심 한 줄 | 가능해지는 것 |
| --- | --- | --- |
| 6-1 승인이 필요한 작업 | 쓰기 도구만 `interrupt_on`, 한도 **초과(>)** 일 때만 `when=gate`로 멈춤 | 결재 없이 원장에 쓰이는 일을 실행 전에 막음 |
| 6-2 Interrupt와 재개 | 재개하면 멈춘 노드가 **처음부터** 다시 돈다 · 같은 `thread_id` + context | 몇 시간 뒤 다른 서버에서 온 회신으로도 이어 감 |
| 6-3 승인 · 반려 · 수정 | 창구가 **대기 → 결재자 → 판본 → 형식** 검사 후 전달, 수정은 reject + 새 판본 | 다른 사람 · 늦은 화면 · 끼워 넣은 금액의 승인을 거름 |
| 6-4 중복 반영 방지 | 원장 키 **(신청 번호, 판본)** + `ON CONFLICT DO NOTHING`, 크래시 뒤 `invoke(None)` | 버튼 두 번 · 재전송 · 재실행에도 원장 한 행 |

| 강 | 없으면 생기는 사고 | 비유 |
| --- | --- | --- |
| 1강 | AI가 13.5만 원 예약을 혼자 확정한다 | 결재 도장 받기 전엔 법인카드를 못 긁는다 |
| 2강 | 팀장이 3시간 뒤 답했는데 프로그램은 이미 꺼졌다 | 책갈피를 꽂고 책을 덮는다 |
| 3강 | 다른 사람이 승인하거나, 옛 서류에 승인하거나, 금액을 몰래 바꾼다 | 은행 창구 직원이 도장과 서류 날짜를 확인한다 |
| 4강 | 승인 버튼 두 번, 서버 재시작 → 장부에 두 줄 | 같은 영수증 번호는 두 번 접수하지 않는다 |

| 용어 | 뜻 |
| --- | --- |
| HITL | 정해진 작업 **실행 직전에 멈추고**, 권한 있는 사람이 보고 계속할지 정하게 하는 방식 |
| `HumanInTheLoopMiddleware` | `interrupt_on`에 적은 도구 호출을 실행 전에 멈추는 미들웨어. 훅은 **`after_model`** 하나 → 그래프에 노드 `HumanInTheLoopMiddleware.after_model`로 들어감 |
| `when` / `description` | 이 호출에서 멈출지 정하는 함수 / 결재자 화면 문구 함수. 둘 다 **재개 때 다시 불린다** |
| `__interrupt__` | 멈춘 실행의 결과에 붙는 키. `[0].value` = 결재 요청(`action_requests` · `review_configs`) |
| checkpointer · `thread_id` | 멈춘 지점을 저장하는 사물함 · 사물함 번호(= 업무 키, 신청 번호) |
| `Command(resume=...)` | `{"decisions": [결정]}`을 담아 멈춘 곳부터 다시 돌리는 입력 |
| 결재 데스크(Desk) | 결재 기록(approvals) · 집행 원장(receipts) · 사건 기록(events)을 가진 SQLite |
| 판본(revision) | 같은 신청의 결재 차수. 금액이 수정되면 판본 2가 새로 열린다 |
| 창구(`send_reply`) | 회신을 **검사한 뒤에만** 그래프에 보내는 그래프 바깥 코드 |

| 신청 | 1박 요금 | 한도와 비교 | 쓰이는 강 |
| --- | --- | --- | --- |
| R1 | 110,000원 | 낮음 | 1강 |
| R2 | 120,000원 | **같음 → 자동 반영** | 1강 |
| R3 | 135,000원 | 초과 → 결재 | 1강 멈춤 · 3강 반려 |
| Q17 | 135,000원 | 초과 → 결재 | 2강 재개 · 3강 수정 후 재승인 · 4강 승인 두 번 |
| TRIP-7 | 135,000원 | 초과 → 결재 | 2강 다른 프로세스 재개 · 4강 기록 직후 중단 |

- 신청자 E01, 지정 결재자 A01, 다른 결재자 A02, 다른 직원 E02. 도구는 `lookup_request`(조회) · `confirm_booking`(확정, 원장에 씀) 두 개.

| 기록 | 어디에 | 답하는 질문 |
| --- | --- | --- |
| 체크포인트 | `InMemorySaver` · `SqliteSaver`(`thread_id`) | 실행이 어디서 멈췄나 · 다음 노드(`next`)는? |
| 결재 기록 `approvals` | `common/desk.py` | 어느 판본이 누구를 기다리나 · 누가 정했나 |
| 집행 원장 `receipts` | `common/desk.py` | 실제로 반영된 것 · 키 (신청 번호, 판본) |
| 사건 기록 `events` | `common/desk.py` | 원장에 안 남는 일: 거절된 회신 · 재실행 |

## 한눈에 보기 — 쉬운 그림 ①\~⑨

> 위에서 아래로 읽는다. 칸마다 **윗줄 = 쉬운 말, 아랫줄 = 코드 이름**. `HumanInTheLoopMiddleware.after_model`은 HITL 미들웨어의 after\_model 훅이 만든 **노드 하나의 이름**이다(`snap.next`에 찍히는 이름 그대로). 【】 = 강 번호.
> 노란 칸 = 검사(멈추거나 버림) · 보라 칸 = 멈춤 · 이어 감 · 초록 칸 = 사람 · 창구 · 파란 칸 = AI · 실행

```mermaid
flowchart TD
  A["① 직원 E01: R3 호텔 예약 확정해 줘<br/>user message · context에 신원 E01"] --> B["② AI 비서: 확정 버튼 누를게요 — 말만 함<br/>model 응답 tool_calls: confirm_booking<br/>제안일 뿐 · 아직 실행 안 됨"]
  B --> C{{"③ 멈출까? 【1강】<br/>한도 12만 원 초과? 또는 결재 이력 있음?<br/>HumanInTheLoopMiddleware.after_model<br/>when=gate → needs_review · desk.has_history"}}
  C -->|"아니요 · R2 12만 원<br/>gate False"| G["⑧ 확정 버튼 누름<br/>tools: confirm_booking 실행<br/>안에서 승인 판본 · 금액 다시 확인"]
  C -->|"예 · R3 13.5만 원<br/>gate True"| D["④ 일시정지 ⏸ 【2강】<br/>interrupt → 결과에 __interrupt__<br/>사물함 = checkpointer<br/>사물함 번호 = thread_id = 신청 번호"]
  D --> E["⑤ 팀장 A01에게 결재 알림 · 답장<br/>desk.open_review 판본 v1 · notify_chain<br/>자연어 답장 → parse_chain → ReviewReply<br/>approve · reject · edit"]
  E --> F{{"⑥ 창구가 답장 검사 【3강】<br/>send_reply → validate_reply<br/>기다리는 건? closed → 진짜 팀장? not_reviewer<br/>→ 지금 판본? stale → 형식? bad_reply"}}
  F -->|"하나라도 아니면 답장 버림<br/>그래프에 안 보냄 · reply_refused"| E
  F -->|"통과 ok"| R["⑦ 사물함에서 꺼내 이어 감 【2강】<br/>desk.decide → Command resume decisions<br/>같은 thread_id · context<br/>HumanInTheLoopMiddleware.after_model<br/>멈춘 이 노드를 처음부터 다시"]
  R -->|"승인 approve"| G
  R -->|"반려 reject"| X["확정 안 함<br/>도구 실행 0회<br/>ToolMessage status=error로 이유 전달"]
  R -->|"금액 바꿔 edit"| N["새 서류 판본 2 · revision 2<br/>edit 대신 reject + 새 금액으로 다시 요청해"]
  N -->|"AI가 새 금액으로 다시 요청<br/>has_history라 ③에서 또 멈춤"| B
  G --> L{{"⑨ 장부에 기록 【4강】<br/>record_receipt · 키 = request_id, revision<br/>ON CONFLICT DO NOTHING → already_recorded<br/>버튼 두 번 · 크래시 뒤 invoke None에도 한 줄"}}
  classDef chk fill:#fff3c4,stroke:#c90,color:#111
  classDef ai fill:#dbe9ff,stroke:#36c,color:#111
  classDef pause fill:#e8d9ff,stroke:#73c,color:#111
  classDef human fill:#d9f2dd,stroke:#3a3,color:#111
  class C,F,L chk
  class A,B,G,X ai
  class D,R pause
  class E,N human
```

| 번호 | 쉬운 말 | 코드에서는 | 강 |
| --- | --- | --- | --- |
| ② | AI가 "누를게요" | 모델 응답의 `tool_calls`에 `confirm_booking` | 1 |
| ③ | 멈출까? | `HumanInTheLoopMiddleware(interrupt_on=..., when=gate)` · `needs_review` · `desk.has_history` | 1 |
| ④ | 일시정지 · 사물함 | `interrupt` → `__interrupt__` · checkpointer · `thread_id` | 1 · 2 |
| ⑤ | 팀장에게 알림 · 답장 | `desk.open_review`(판본 v1) · 알림 체인 · 회신 파싱 체인(`ReviewReply`) | 1 · 3 |
| ⑥ | 창구 검사 | `send_reply` → `validate_reply`: `closed` · `not_reviewer` · `stale` · `bad_reply` | 3 · 4 |
| ⑦ | 사물함에서 꺼내 이어 감 | `desk.decide` → `Command(resume={"decisions": [...]})` · 같은 `thread_id` · context | 2 · 3 |
| ⑧ | 확정 버튼 누름 | `confirm_booking` 실행(안에서 신청자 · 승인 판본 · 금액 재확인) | 1 · 3 |
| ⑨ | 장부 한 줄 | `record_receipt` · 키 `(request_id, revision)` · `ON CONFLICT DO NOTHING` · 크래시 뒤 `invoke(None)` | 4 |

**5장 훅 그림과 이어 보기**

- 5장 그림의 `after_model` 자리에 `HumanInTheLoopMiddleware`가 들어간다. 모델 노드 바로 뒤의 **별도 노드**라서, 재개하면 이 노드부터 돈다(모델은 다시 안 부른다).
- 미들웨어 목록은 `[HumanInTheLoopMiddleware(...), ToolErrorMiddleware(report_error)]`. HITL이 목록 처음에 있어도 **실행 시점은 목록 순서가 아니라 훅 종류**가 정한다. after\_model은 모델 응답 뒤, wrap\_tool\_call은 도구 실행을 감싼다.
- 5장 RouteGuard는 **코드가** 허용했다. 6장은 허용 판단을 **사람**에게 넘기되, 그 사람의 회신도 **창구 코드가 검사**한다.

| 판단 | 들어가는 자리 | 막는 것 |
| --- | --- | --- |
| 한도 초과면 멈춤 | `HumanInTheLoopMiddleware`의 `when=gate` | 결재 없이 실행 |
| 결재 기록과 금액 대조 | `confirm_booking` 도구 안 | 미들웨어 누락, 내장 edit로 바뀐 금액 |
| 권한 · 미승인 예외를 문장으로 | `ToolErrorMiddleware(report_error)` | 예외로 실행이 끊기는 것 |
| 회신 검사 | 그래프 바깥 창구 `send_reply` · `validate_reply` | 다른 결재자 · 늦은 화면 · 끼운 금액 |
| 중복 기록 | 원장 `record_receipt`의 키 | 재전송 · 재실행 · 동시 기록 |

## lesson별 핵심

### lesson01 — 사람의 승인이 필요한 작업 (그림 ②③⑧)

> **가능해지는 것:** 조회는 그냥 두고, 원장에 쓰는 확정만 한도 초과일 때 실행 전에 멈춘다. 멈춘 결재 요청을 읽어 결재 화면 · 알림을 만든다.

```python
# common/travel.py — 비교 연산자 하나가 정책
LIMIT = 120_000
def needs_review(amount: int, limit: int = LIMIT) -> bool:
    return amount > limit            # 초과일 때만 결재. 한도와 같은 금액은 자동 반영

# common/approval.py
def gate(request):                   # 재개할 때도 다시 불리므로 같은 호출에는 같은 답
    args = request.tool_call["args"]
    desk = request.runtime.context.desk
    return needs_review(args.get("amount_krw", 0)) or desk.has_history(args.get("request_id"))

agent = create_agent(
    llm, tools=[lookup_request, confirm_booking],
    context_schema=TripContext,
    checkpointer=InMemorySaver(),                        # 멈춘 지점 저장 (없으면 재개 불가)
    middleware=[
        HumanInTheLoopMiddleware(interrupt_on={
            "confirm_booking": {"allowed_decisions": ["approve", "edit", "reject"],
                                "when": gate, "description": describe},
            # lookup_request는 목록에 없으므로 승인 없이 실행
        }),
        ToolErrorMiddleware(report_error),               # 권한 · 미승인 예외를 문장으로
    ],
)
```

```text
신청  금액     초과(>)  이상(>=)
R1   110,000   False    False
R2   120,000   False    True      ← 두 규정이 갈리는 곳은 이 한 줄
R3   135,000   True     True

[t1] R3 차액만 질문 → lookup_request                    __interrupt__ 없음, 원장 0행
[t2] R2 확정 → confirm_booking(120000) → inserted       __interrupt__ 없음, 원장 1행
[t3] R3 확정 → confirm_booking(135000) ← 여기서 끝       __interrupt__ 있음, 결재 대기 판본 1
snap.next = ('HumanInTheLoopMiddleware.after_model',)
```

- `>=`로 바꾸면 하루 결재 6건 → 26건(결재자 업무 +60분). 원화 정수끼리 바로 비교한다(초과율 % 반올림은 1원 차이를 잃음).
- `gate`와 도구 안 자동 반영 조건이 **같은 `needs_review`** 를 부른다 → 기준이 함께 바뀐다.
- `interrupt_on`에는 **쓰기 도구만**. 목록에 없는 도구는 조용히 승인 없이 실행된다 → 새 쓰기 도구를 추가하면 넣었는지 리뷰 항목으로 확인.
- `description`에 **판단 근거(금액 · 한도 · 차액 · 결재자)** 를 넣는다. 도구 이름 + 인자만 보이면 습관적 승인으로 이어진다.
- t3에서 도구가 아직 안 돌았다는 근거: 마지막이 `AIMessage.tool_calls`이고 ToolMessage가 없다 · 원장에 R3 행이 없다 · `next`가 `tools`가 아니다.
- 알림 문구는 에이전트 일이 아니다 → LCEL 체인 `notify_prompt | llm | StrOutputParser()`. 금액이 원문 그대로인지 `"135,000" in note`로 코드가 확인.
- 0원 확정은 한도 이내라 `when`이 안 멈춘다 → 도구 실행 전 `ConfirmArgs`의 `Field(gt=0)`가 거절. 가짜 모델로 고정해 검사(`check_offline` H18).

**도구 안 두 번째 확인 (그림 ⑧)**

```python
@tool(args_schema=ConfirmArgs)                       # amount_krw: Field(gt=0)
def confirm_booking(request_id: str, amount_krw: int, runtime: ToolRuntime) -> str:
    ctx = runtime.context
    row = find_request(request_id, ctx.session["actor"], allow_reviewer=False)  # 확정은 신청자 본인만
    approval = ctx.desk.current(request_id)          # 최신 판본
    if approval is None:                             # 결재 이력 없음 (R2 길)
        if needs_review(amount_krw) or amount_krw != row["night_krw"]:
            raise NotApproved("결재 기록이 없는 금액입니다.")
        revision = 1
        ctx.desk.log(request_id, 1, "policy", "auto_approved", ...)   # 자동 반영도 사건 기록에
    else:                                            # 결재 이력 있음 (R3 · Q17 길)
        if approval["status"] != "approved" or approval["amount"] != amount_krw:
            raise NotApproved(...)
        revision = approval["revision"]
    result = ctx.desk.record_receipt(request_id, revision, amount_krw)   # → ⑨
```

- HITL 미들웨어는 "멈춤"만 하고 결재 기록은 안 본다. `interrupt_on` 누락 · 내장 edit 우회(3-6)도 **원장에 쓰기 바로 앞**에서 막는 마지막 문.
- R3에서 지정 결재자 A01도 확정은 못 한다(신청자가 아님). 조회는 E01 · A01 허용, E02 거절.

### lesson02 — LangGraph Interrupt와 체크포인트 재개 (그림 ④⑦)

> **가능해지는 것:** 결재자가 내일 아침에 회신해도, 서버가 재시작돼도, 같은 `thread_id`로 멈춘 지점부터 이어 간다. 무엇이 두 번 도는지 안다.

```python
def form(state):
    visits.append("대기 전")              # 메일 · 원장 기록을 여기 두면 재개 때 한 번 더 실행
    answer = interrupt(state["amount"])   # 멈춤. 재개하면 Command(resume=...) 값이 돌아옴
    visits.append("회신 뒤")
    return {"response": answer}
```

```text
첫 실행 뒤: ['대기 전']                         __interrupt__ value: 135000
재개한 뒤: ['대기 전', '대기 전', '회신 뒤']     ← 노드 첫 줄부터 다시

실제 에이전트(Q17) 승인 재개
[HumanInTheLoopMiddleware.after_model] tool_calls: confirm_booking(Q17, 135000)
[tools] ToolMessage status=success: {"result": "inserted", ...}
[model] AIMessage: Q17 예약이 135,000원으로 확정되었습니다.
재개 뒤: 화면 문구 생성 2회 (호출 id 같음), AIMessage 3개, 원장 1행
```

| 확인할 항목 | 결재 대기 중 | 승인 후 실행 완료 |
| --- | --- | --- |
| `describe` 호출 횟수 | 1회 | **2회** (같은 호출 id) |
| AIMessage 수 | 2개 | 3개 (최종 답 1회만 추가) |
| 집행 원장 | 0행 | 1행 |

- 재개 = **멈췄던 노드의 첫 줄부터 다시**. 두 번째 `interrupt()`는 멈추지 않고 resume 값을 돌려준다. 재개는 `model`이 아니라 `HumanInTheLoopMiddleware.after_model`부터 → 모델 재호출 없음.
- 그래서 **`gate` · `describe` · `interrupt` 앞에 알림 메일을 두면 두 번 간다.** 알림은 멈춘 뒤 바깥에서 한 번만.
- `decisions`는 `action_requests`와 **같은 순서 · 같은 개수**의 목록.
- 다른 프로세스: `SqliteSaver` + **같은 파일 + 같은 `thread_id`** 면 같은 대기를 찾는다. 저장 파일은 `state.db`(어디까지 실행했나) · `desk.db`(누가 무엇을 승인했나) 둘.
- `thread_id`는 **업무 키(신청 번호)** 로 만든다. 회신 메일 · 슬랙 버튼에 실어 보낼 수 있어야 다른 서버도 찾는다.
- 틀린 `thread_id`(TRIP-8)에 `Command(resume)`를 보내면 빈 실행이 새로 시작될 수 있다 → 재개 전에 `get_state(config).interrupts`를 먼저 본다.
- **context는 체크포인트에 저장되지 않는다.** context 없이 재개하면 `runtime.context.desk`를 읽다 `AttributeError`, 대기는 그대로 남는다 → 재개할 때마다 `TripContext`를 다시 만들어 넘긴다.
- 운영에선 `InMemorySaver` 금지(재시작 시 대기 소멸). SQLite는 단일 서버 실습용, 여러 서버면 Postgres 같은 공유 저장소.

### lesson03 — 승인과 반려, 수정 후 재승인 (그림 ⑤⑥⑦)

> **가능해지는 것:** 자연어 회신을 결정으로 바꾸고, 지정 결재자 · 현재 판본 · 올바른 형식의 회신만 그래프에 보낸다. 금액을 고치면 다시 결재받는다.

| 결정 | 미들웨어 기본 동작 | 이 실습의 처리 |
| --- | --- | --- |
| approve | 원래 호출을 실행 | 그대로 `{"type": "approve"}` |
| reject | 도구 실행 없이 `status=error` ToolMessage | 사유를 담은 message와 함께 |
| edit | **수정한 인자로 바로 실행** (재결재 없음) | **쓰지 않는다** → 새 판본 + reject + 안내 문구 |

```python
class ReviewReply(BaseModel):             # 판본 번호는 모델이 아니라 결재 화면이 정한다
    action: Literal["approve", "reject", "edit"]
    amount: int | None = None             # edit일 때만
    reason: str | None = None             # reject일 때만
parse_chain = parse_prompt | llm.with_structured_output(ReviewReply)

def send_reply(thread, actor, reply):     # 창구 = 그래프 바깥
    snap = agent.get_state(config)
    if not snap.values:     return "not_found"
    if not snap.interrupts: return "closed"                   # 이미 끝난 실행에 온 회신
    row = desk.current(...)
    reason = validate_reply(row, actor, reply)
    if reason != "ok":
        desk.log(..., actor, "reply_refused", reason)
        return reason                                         # 대기를 소비하지 않음 → 다시 받을 수 있음
    decision = desk.decide(row, actor, reply)
    return after_run(agent.invoke(Command(resume={"decisions": [decision]}), config, context=ctx))

def validate_reply(row, actor, reply):    # 대기 → 결재자 → 판본 → 형식
    if row is None or row["status"] != "waiting": return "closed"
    if actor != row["reviewer"]:                   return "not_reviewer"
    revision = reply.get("revision")
    if type(revision) is not int or revision != row["revision"]: return "stale"   # True == 1을 거름
    action, keys = reply.get("action"), set(reply)
    if action == "approve" and keys == {"revision", "action"}:          return "ok"
    if action == "reject"  and keys <= {"revision", "action", "reason"}: return "ok"
    if action == "edit"    and keys == {"revision", "action", "amount"}:
        amount = reply["amount"]
        if type(amount) is int and amount > 0 and amount != row["amount"]: return "ok"
    return "bad_reply"
```

```text
Q17 ask → waiting v1 135000
회신 A01 {'revision': 1, 'action': 'edit', 'amount': 110000}   → waiting v2 110000  (모델이 110000으로 재요청 → 다시 멈춤)
회신 A01 {'revision': 1, 'action': 'approve'}                  → stale
회신 A02 {'revision': 2, 'action': 'approve'}                  → not_reviewer
회신 A01 {'revision': 2, 'action': 'approve', 'amount': 95000} → bad_reply
아직 대기 중인가: True
회신 A01 {'revision': 2, 'action': 'approve'}                  → posted v2 110000
```

- **미들웨어는 받은 결정을 실행할 뿐, 누가 보냈는지 모른다.** 그래서 회신 검사는 그래프 바깥 창구가 한다.
- 자연어 회신은 **결정 후보**일 뿐. "11만 원"이 정수 110000이 되어도 창구 검사를 거친다. 판본은 데스크가 붙인다.
- 수정은 **승인이 아니다.** `decide`가 판본 1을 `edited`, 판본 2를 `waiting`으로 만들고 모델에는 reject + "새 금액으로 다시 요청하라"를 보낸다. 110,000원은 한도 이내지만 `gate`의 `has_history` 때문에 다시 멈춘다.
- 거절된 회신 세 건도 사건 기록에 `reply_refused`로 남는다. 원장만 보면 안 보이는 일.
- 결재 화면 · 메일 · 버튼에 **판본 번호를 함께 싣는다.** "Q17 승인"만 받으면 어느 금액을 승인했는지 모른다.
- 3-6 창구를 건너뛰고 내장 edit을 보내면 미들웨어가 110,000원으로 **바로 실행** → 도구 안 재확인에서 `NotApproved`, 원장 0행. 도구 안 검사가 없었다면 아무도 승인하지 않은 금액이 원장에 들어갔다.
- 심화: `has_history`를 지우면 110,000원이 안 멈추고 도구에서 `NotApproved` → 대기 지점도 없어 나중 승인이 `closed`. 정책도 못 지키고 업무도 막힌다.

### lesson04 — 중복 반영 방지와 결재 기록 (그림 ⑨)

> **가능해지는 것:** 승인 버튼 두 번 · 웹훅 재전송 · 기록 직후 서버 다운에도 원장에 한 행만 남는다. 세 기록을 대조해 무슨 일이 있었는지 설명한다.

```python
def record_receipt(self, request_id, revision, amount):
    cur = db.execute("INSERT INTO receipts VALUES (?,?,?) "
                     "ON CONFLICT(request_id, revision) DO NOTHING", ...)   # 같은 키면 조용히 건너뜀
    stored = db.execute("SELECT amount ... WHERE request_id=? AND revision=?").fetchone()[0]
    if stored != amount:
        raise ValueError("같은 저장 키에 다른 금액이 들어왔습니다.")          # 충돌
    return "inserted" if cur.rowcount else "already_recorded"

# 기록 직후 크래시 → 재시작
ctx = TripContext(session=SESSIONS["E01"], desk=Desk(STORE))      # context는 새로
result = agent.invoke(None, trip, context=ctx)                    # 입력 None: 남은 노드(tools)부터
```

```text
110,000원 → inserted          (원장 1행)
110,000원 → already_recorded  (원장 1행)
135,000원 → 충돌 ValueError    (원장 1행)
동시 기록 ('Q17', 'Q17') → ['already_recorded', 'inserted']  (원장 1행)
동시 기록 ('Q17', 'Q18') → ['inserted', 'inserted']          (원장 2행)

TRIP-7 중단 → SimulatedCrash: 원장 기록 직후 프로세스 중단(재현)
재시작 후 상태: next=('tools',), 대기=False
회신 재전송 → closed
복구 실행  → {"result": "already_recorded", "request_id": "TRIP-7", "revision": 1}
```

| 같은 키로 또 오면 | 결과 | 원장 |
| --- | --- | --- |
| 처음 | `inserted` | 1행 |
| 같은 금액으로 다시 | `already_recorded` = **성공**(흡수된 재실행) | 그대로 1행 |
| 다른 금액으로 | `ValueError` 충돌 | 그대로 1행 |
| 판본만 다름 `(Q17, 1)` | `inserted`(다른 승인) | 2행 |

- **두 겹으로 막는다.** 버튼 두 번 → 창구가 `closed`(그래프까지 안 감). 크래시 뒤 재실행 → 원장 키가 `already_recorded`.
- 재개는 노드를 처음부터 다시 실행하므로 **도구가 두 번 도는 일은 설계에 들어 있다.** 그래서 도구 쪽이 멱등이어야 한다.
- "먼저 SELECT로 조회"만으론 부족. 두 작업자가 동시에 "없음"으로 본다 → **DB 고유 제약**이 있어야 한 행.
- 키에서 판본을 빼면 정당한 정정(판본 2 승인)이 충돌로 막힌다. 판본이 있어야 "같은 승인의 반복"과 "다른 승인"을 구분.
- `tool_call_id` · 체크포인트 ID는 재실행마다 같다는 보장이 없다 → **업무 키**를 쓴다. 외부 API가 `Idempotency-Key`를 받으면 같은 키를 넘긴다.
- 기록 **직전**에 죽어도 복구 코드는 같고 결과는 `inserted` 한 행. 서버가 시작되면 `next`가 있고 대기는 없는 스레드를 찾아 `invoke(None, config)`로 먼저 복구한다.
- 원장에는 재전송 · 재실행 흔적이 없다 → 사건 기록에서 센다. 감사 요약은 `RunnableParallel`로 **숫자를 코드가 세고** 모델은 문장만 쓴다(`{'receipts': 2, 'total': 270000, 'approved': 2, 'refused': 2, 'retried': 1}`).
- 화면 상태 줄 `posted v2 110000`은 DB 컬럼이 아니라 원장 행이 있으면 데스크가 보여 주는 표시값.

## myagent — 채울 함수 (`myagent/approval.py`)

실행 `uv run python run_myagent.py 1`\~`4` · 채점 `uv run python -m tests.check_myagent 1`\~`4` (아직 직접 채우지 않음, `tests.check_offline`은 키 없이 27/27)

| 강 | 함수 | 하는 일 | 채점 |
| --- | --- | --- | --- |
| 1 | `make_gate(limit, reviewed=None)` · `approval_middleware(...)` | `amount_krw`(없으면 0)가 limit **초과** 또는 `reviewed(request)`면 True인 `when` · `interrupt_on` 하나, describe 있을 때만 `description` | 9 |
| 2 | `make_form(sent)` · `resume(agent, thread_id, decision, context=None)` | `interrupt` **뒤에** `sent.append("메일 발송")` · `Command(resume={"decisions": [decision]})` + config + context | 7 |
| 3 | `validate_reply` · `to_decision` | closed → not\_reviewer → stale → bad\_reply · edit은 reject + 새 금액 안내 | 8 |
| 4 | `record_once` · `make_confirm_tool` | dict 원장에 (신청 번호, 판본) 키로 한 번만 · crash면 기록 직후 한 번 `SimulatedCrash` | 6 |

**실행 전에 적어 보기 (PPT 강별 질문, 답은 `tests/myagent_expected.py` 기준)**

- 1강 네 사례: 조회 → 안 멈춤 · 0행 / R2 120,000 → 안 멈춤 · 1행 / R3 → 멈춤 · 0행 / Q17 110,000(결재 이력) → 한도 이내인데도 멈춤 · 0행.
- 2강 `make_form`: `interrupt` 뒤면 `[]` → `['메일 발송']`(1번), 앞이면 2번. context 없이 재개 → `AttributeError`, 대기는 남음(True).
- 3강: 지정 결재자 아님 `not_reviewer` · 승인에 금액 `bad_reply` · 같은 금액으로 수정 `bad_reply` · 판본 1 늦은 승인 `stale`. 110,000 수정은 원장에 바로 안 씀(`waiting v2`).
- 4강: 같은 키 같은 금액 `already_recorded` / 다른 금액 충돌 / 판본만 다름 `inserted`. 크래시 복구 뒤 키 없는 도구 **2행**, `make_confirm_tool` **1행**.

## 실습 코드에 직접 단 주석

- 아직 없다. 강의안 폴더의 `ch06`(38개 파일)이 받은 ZIP과 바이트까지 같다(2026-12-18 확인). 실습하면서 단 주석은 여기에 정리한다.

## 튜터 퀴즈 — 강조한 것과 오답 보기가 노린 오해

| 문제 | 강 | 강조한 것 |
| --- | --- | --- |
| `needs_review`가 120,000원을 어떻게? → **자동 반영** | 6-1 | 경계값: 초과(`>`)냐 이상(`>=`)이냐. 같은 금액은 결재로 안 간다 |
| 재개에 필수인 구성 요소? → **checkpointer** | 6-2 | 멈춤과 재개의 전제: 저장 장소가 없으면 이어 갈 수 없다 |
| 회신을 보내기 전에 검사하는 자리? → **창구** | 6-3 | 사람의 회신도 그대로 믿지 않는다: 미들웨어는 누가 승인했는지 모르니 우리 코드가 거른다 |
| 같은 키, 같은 금액 두 번? → **`already_recorded`** | 6-4 | 멱등성: 재전송(`already_recorded`)과 충돌(`ValueError`)을 구분한다 |

**오답 보기가 노린 오해**

- **"임의로 승인 처리"(D)**: 결재가 필요 없는 것과 승인을 받은 것을 헷갈리는지 본다. `needs_review`는 **판단만** 하고 승인은 안 한다. R2는 "승인됨"이 아니라 "결재 대상 아님 → 자동 반영(`auto_approved` 사건 기록)"이다.
- **`ValueError`(C)**: 같은 금액 재전송과 다른 금액 충돌을 구분하는지 본다. 같은 키 + 같은 금액 = `already_recorded`(성공), 같은 키 + 다른 금액 = `ValueError`.
- **`duplicated_error`**: 키트에 없는 그럴듯한 이름. 실제 반환값(`inserted` · `already_recorded`)을 외웠는지 본다.

**튜터가 원하는 공부 방식**

- "대충 이런 개념"이 아니라 `common/` 파일의 **함수 이름 · 반환 문자열 · 비교 연산자**를 정확히 아는 것.
- 5장까지의 패턴과 같다: **검사 순서가 곧 정책**이고, **판단은 기록으로** 하고, **숫자는 코드가** 정한다.

| 6장에서 반복된 기준 | 나온 곳 | 1 \~ 5장의 같은 패턴 |
| --- | --- | --- |
| 제안 ≠ 실행: `tool_calls`가 있어도 ToolMessage · 원장 행이 없으면 실행 안 됨 | 1-3 t3 | 1-1 제안만 · 4-1 서버 전송 0회 |
| 기록으로 판단: `next`와 원장 행 수, 결재 · 원장 · 사건 세 기록 대조 | 2-4 · 4-4 | 5장 dispatch · route · verify · usage 로그 |
| 검사 순서 = 정책: 대기 → 결재자 → 판본 → 형식 | 3-3 | 2장 scope → 존재 → 관계, 5장 완료 → 필요 → 반복 → 한도 |
| 판단을 두 자리에: 미들웨어(`when`) + 도구 안 재확인 | 1-2 · 3-6 | 4-5 보내기 전 · 서버 열람 권한 둘 다 |
| 에이전트가 필요 없는 단계는 체인: 알림 · 회신 파싱 · 감사 요약 | 1-4 · 3-2 · 4-4 | 1-4 구조 비교 · 5-3 LCEL |
| 숫자는 코드가, 문장은 모델이 | 1-4 `"135,000" in note` · 4-4 `RunnableParallel` | 5-4 UsageLog로 실측 |

## 질문과 새로 알게 된 점

### 1. ③ "멈출까?"가 왜 after\_model인가 — 목록 처음에 있는데?
- HITL은 "모델이 무엇을 하겠다고 **말한 뒤**, 도구가 **돌기 전**"에 봐야 한다. 모델 응답(`tool_calls`)이 있어야 무엇을 멈출지 알고, 도구가 돌기 전이어야 막을 수 있다 → 그 자리가 after\_model.
- 미들웨어 **목록 순서는 실행 시점이 아니다.** 시점은 훅 종류가 정한다. 같은 종류끼리만 순서가 의미 있다: before\_\* = 목록 순서, after\_\* = **역순**, wrap\_\* = 앞쪽이 바깥.
- 6장 목록은 after\_model 하나(HITL) + wrap\_tool\_call 하나(`ToolErrorMiddleware`)라 둘의 순서는 결과에 영향이 없다.
- `HumanInTheLoopMiddleware.after_model`은 두 개가 아니라 **노드 하나의 이름**이다(미들웨어 이름.훅 이름). 그래프에 모델 노드와 도구 노드 사이의 별도 노드로 들어가서, 멈추면 `snap.next`에 이 이름이 찍히고 재개도 이 노드부터 한다.

### 2. `when=gate` → `needs_review` → `has_history`는 무엇을 보나
- `gate`는 "이번 확정 호출에서 멈출까?"를 True/False로 답하는 함수. 인자는 `request.tool_call["args"]`, 데스크는 `request.runtime.context.desk`에서 꺼낸다.
- `needs_review(amount)` = `amount > 120000`. 금액 기준.
- `desk.has_history(request_id)` = 이 신청에 결재 기록이 한 줄이라도 있나(`current(...) is not None`). **금액과 무관하게** 이미 결재를 거친 신청(수정 후 판본 2)은 다시 멈춘다.
- 재개 때 같은 호출로 한 번 더 불리므로 같은 입력에는 같은 답을 내야 하고, 안에서 메일 같은 부작용을 일으키면 안 된다.

### 3. context가 무엇인가
- 실행할 때 서버가 넣어 주는 **준비물 가방**(`TripContext`): 로그인 세션(`session`, 신원 E01), 결재 데스크(`desk`), 실습용 스위치(`crash_after_write`), `describe_calls`.
- 모델은 볼 수도 채울 수도 없다(1장 "신원은 모델이 못 채우는 자리에"). 도구 · `gate`가 `runtime.context`로 꺼내 쓴다.
- **체크포인트에 저장되지 않는다.** 그래서 재개 · 크래시 복구 때마다 `agent.invoke(..., config, context=ctx)`로 다시 넘긴다. 안 넘기면 `AttributeError`이고 대기는 남는다.

### 4. ④ \~ ⑨를 그림 번호로 한 줄씩
- ④ `interrupt` → `__interrupt__`가 붙고 checkpointer에 `thread_id`(신청 번호)로 저장. 원장 0행, `next` = HITL 노드.
- ⑤ 창구가 `desk.open_review`로 판본 v1을 열고 알림 체인을 **한 번** 부른다. 결재자 자연어 회신은 `parse_chain`이 `ReviewReply`로 바꾼다(판본은 데스크가 붙임).
- ⑥ `send_reply`: 저장 상태 → 대기 → `validate_reply`(대기 → 결재자 → 판본 → 형식). 걸리면 그래프에 안 보내고 `reply_refused`만 남김 → 대기는 그대로.
- ⑦ `desk.decide`가 결정을 만들고(edit은 판본 2 + reject) `Command(resume)`로 같은 `thread_id` · context에 보낸다. HITL 노드가 처음부터 다시 → `gate` · `describe` 2회째, 모델은 안 부름.
- ⑧ `confirm_booking` 안에서 신청자 본인 → 승인 판본 · 같은 금액 재확인. 틀리면 `NotApproved` → `ToolErrorMiddleware`가 문장으로.
- ⑨ `record_receipt`가 (신청 번호, 판본) 키로 한 번만. 버튼 두 번은 ⑥ 창구가, 크래시 뒤 재실행은 원장 키가 막는다.

## 핵심 정리

1. HITL은 **쓰기 도구만** `interrupt_on`에 두고, 언제 멈출지는 `when=gate`(한도 **초과** 또는 결재 이력)가 정한다. 비교 연산자 하나가 정책이다.
2. 멈추면 `__interrupt__`가 붙고 `next`는 `HumanInTheLoopMiddleware.after_model`. 제안(`tool_calls`)만 있고 ToolMessage · 원장 행은 없다.
3. 재개에는 **checkpointer + 같은 `thread_id` + context 다시 넘기기**가 필요하다. `thread_id`는 업무 키(신청 번호)로.
4. 재개하면 멈춘 노드가 **처음부터** 다시 돈다 → `gate` · `describe`는 2회, 부수 효과는 `interrupt` 뒤 또는 그래프 바깥에서 한 번만.
5. 미들웨어는 누가 보냈는지 모른다 → 그래프 바깥 **창구**가 대기 → 결재자 → 판본 → 형식 순으로 검사한 회신만 보낸다.
6. 금액 수정은 승인이 아니다. 내장 edit 대신 reject + 새 판본, `has_history`로 다시 멈춰 재결재. 도구 안 재확인이 마지막 방어선.
7. 원장은 (신청 번호, 판본) 키 + `ON CONFLICT DO NOTHING`. 같은 금액 = `already_recorded`(성공), 다른 금액 = `ValueError`. 크래시 뒤 `invoke(None)`에도 한 행.
8. 원장에 안 남는 일(거절된 회신 · 재실행)은 사건 기록에서 센다. 숫자는 코드, 문장은 모델.

## 확인 문제

> 모두 "한눈에 보기" 그림의 한 지점이다. 【】 = 그림 번호.

**1.** 한도 120,000원, `needs_review`는 `amount > limit`이다. R2(120,000원) 확정 요청은?

① 멈추고 결재 대기 ② 바로 원장에 반영 ③ 스키마가 거절 ④ 도구 안에서 NotApproved

<details>
<summary>정답</summary>

②. 결재 기준은 "초과"라 한도와 같은 금액은 자동 반영한다. t2는 `__interrupt__` 없이 `inserted`. "승인받은 것"이 아니라 "결재 대상이 아닌 것"이다(튜터 퀴즈의 오답 "임의로 승인 처리"). 【③ → ⑧】

</details>

**2.** t3(R3 확정)이 멈춘 직후, 도구가 **아직 실행되지 않았다**는 근거로 맞지 않는 것은?

① 마지막 메시지가 `AIMessage.tool_calls`이고 그 뒤 ToolMessage가 없다 ② 원장에 R3 행이 없다 ③ `get_state().next`가 `('HumanInTheLoopMiddleware.after_model',)`이다 ④ `result["messages"]`에 AIMessage가 있다

<details>
<summary>정답</summary>

④. AIMessage는 모델이 **제안**했다는 뜻일 뿐이다. ①②③은 모두 실행 전에 멈췄다는 근거. 【② → ④】

</details>

**3.** Q17이 멈췄다가 승인으로 재개됐다. 맞는 것은?

① 모델이 확정을 다시 제안하고 describe는 1회 ② 재개는 `HumanInTheLoopMiddleware.after_model`부터, describe는 같은 호출 id로 2회 ③ 재개는 `tools`부터라 describe는 1회 ④ 반려면 describe는 1회

<details>
<summary>정답</summary>

②. 멈춘 노드가 처음부터 다시 돌며 `when` · `description`이 한 번 더 불린다. 모델은 다시 안 부른다(AIMessage 2 → 3개는 최종 답). 반려여도 2회. 【⑦】

</details>

**4.** `make_form`에서 `sent.append("메일 발송")`을 `interrupt()` **앞**에 두고 한 번 재개했다. 누적 발송은?

① 0회 ② 1회 ③ 2회 ④ 결정에 따라 다르다

<details>
<summary>정답</summary>

③. 첫 실행 1회 + 재개 때 노드가 처음부터 다시 돌아 1회. `interrupt` 뒤에 두면 첫 실행 0회 · 재개 뒤 1회. 【④ · ⑦】

</details>

**5.** Q17 판본 2(110,000원)가 대기 중이다. (가) A01 `{"revision": 1, "action": "approve"}` (나) A02 `{"revision": 2, "action": "approve"}` (다) A01 `{"revision": 2, "action": "approve", "amount": 95000}`의 검사 결과는?

① stale · not\_reviewer · bad\_reply ② ok · not\_reviewer · ok ③ stale · ok · bad\_reply ④ closed · not\_reviewer · stale

<details>
<summary>정답</summary>

①. 대기 → 결재자 → 판본 → 형식 순서. (가) 판본 1은 이미 수정됨, (나) 지정 결재자 아님, (다) 승인에 화면에 없던 금액. 셋 다 그래프에 안 가서 대기가 남고, 마지막 A01 v2 승인이 `posted v2 110000`. 【⑥】

</details>

**6.** 결재자가 "11만 원으로 낮춰서 다시 올려 주세요"라고 했다. HITL 내장 `edit` 대신 쓰는 방법과 이유는?

<details>
<summary>정답</summary>

- 내장 edit은 수정한 인자로 **바로 실행**해 수정 금액이 재결재를 거치지 않는다.
- 그래서 `decide`가 판본 1을 `edited`로 바꾸고 판본 2(110,000원, waiting)를 연 뒤, 모델에 reject + "새 금액으로 다시 요청하라"를 보낸다.
- 모델이 110,000원으로 다시 부르면 한도 이내라도 `has_history`로 다시 멈춘다.
- 창구를 건너뛰고 내장 edit을 보내도 도구 안 재확인이 `NotApproved`로 막아 원장 0행. 【⑦ → ② → ③, ⑧】

</details>

**7.** 같은 키(Q17, 1)에 같은 금액이 두 번 들어오면 `record_receipt`의 반환은?

① inserted ② already\_recorded ③ ValueError ④ duplicated\_error

<details>
<summary>정답</summary>

②. 같은 키 + 같은 금액 = 흡수된 재실행(성공). 다른 금액이어야 `ValueError`. `duplicated_error`는 키트에 없는 이름(튜터 퀴즈의 함정 보기). 【⑨】

</details>

**8.** TRIP-7을 승인한 뒤 원장에 쓴 직후 서버가 죽었다. 재시작 뒤 맞는 것은?

① 체크포인트는 대기 상태라 회신을 다시 받으면 된다 ② `next=('tools',)` · 대기 없음, `invoke(None, config, context=ctx)`로 복구하면 `already_recorded`, TRIP-7은 원장 1행 ③ 복구하면 TRIP-7이 원장 2행 ④ context는 체크포인트에서 복원된다

<details>
<summary>정답</summary>

②. HITL 노드는 승인으로 통과했고 도구 노드는 원장에 쓴 뒤 끝나지 못했다. 회신 재전송은 `closed`, 입력 `None`으로 남은 노드를 돌리면 같은 키라 `already_recorded`. context는 저장되지 않으니 새로 만들어 넘긴다. 키 없이 추가하는 도구였다면 2행. 【⑨】

</details>
