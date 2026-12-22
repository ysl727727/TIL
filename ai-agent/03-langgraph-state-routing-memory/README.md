# 3장. LangGraph 상태와 실행 제어

> AI Agent 3장(lesson01 \~ 05) 학습 기록. 1 · 2장은 `create_agent`가 만든 루프를 썼고, 3장은 그 루프를 **StateGraph로 직접 조립**한다.
> 사례는 그대로: 출장 도우미가 BOOK-001(1박 110,000원)이 숙박 한도(120,000원) 이내인지 답한다.
>
> 3장의 한 문장: **판정은 노드가 상태에 남기고, 길은 라우터가 고르고, 멈춘 이유는 status 하나로 읽는다.**

## 큰 흐름

```text
START → agent → check ─(allowed)→ tools → record → agent …
                  └─(그 밖)→ finish → END

lesson01 리듀서      노드는 바뀐 필드만 반환 → 필드마다 합치는 규칙(교체 · 이어 붙이기 · id 기준)
lesson02 조건부 edge  check 노드가 판정 → after_check가 길 이름만 고름
lesson03 종료 조건    권한 → 한도(attempts) → 반복(call_key), 완료는 evidence로
lesson04 실행 기록    체크포인터 사진으로 처음 갈라진 곳 찾기 → 그 사진부터 설정만 바꿔 재실행
lesson05 요약 · 기억  긴 대화는 요약(비용 주의), 사용자 선호는 Store(신원은 세션에서)
```

| 강 | 핵심 한 줄 | 가능해지는 것 |
| --- | --- | --- |
| 3-1 리듀서 | 노드는 바뀐 필드만 반환, 리듀서가 필드마다 합친다 | 여러 노드가 같은 상태를 고쳐도 값이 사라지거나 중복되지 않음 |
| 3-2 조건부 edge | check 노드가 판정하고, 라우터는 경로만 고른다 | 도구 실행 전에 권한을 판정하고 길을 나눔, 판정이 기록으로 남음 |
| 3-3 종료 조건 | 권한 → 한도 → 반복 순서로 막고, 완료는 근거로 판정 | 반복 · 과다 호출 · 근거 부족을 업무 규칙으로 멈추고 이유를 남김 |
| 3-4 실행 기록 | 체크포인트로 갈라진 지점을 찾고 거기서 재실행 | 증상이 같은 두 실패를 구분하고, 처음부터가 아니라 그 지점부터 다시 돌림 |
| 3-5 요약과 기억 | 긴 대화는 요약, 사용자 선호는 Store | 긴 대화를 줄이고, 새 대화에서도 그 사람의 선호를 꺼냄 |

공용 재료(`common/`)
- 세션 `SESSIONS`: E01 · E02 · A01 · E01\_POLICY\_ONLY(`policy:read`만)
- 도구 `lookup_policy` · `lookup_booking`, 요청 문맥 `TripContext(session, limit, calls)`
- `ctx.calls` 길이 = 원장(규정 · 예약 장부)에 실제 도착한 횟수
- `plan_model("POLICY", "BOOKING", "FINAL")` = 키 없이 같은 경로를 재현하는 녹화 모델

## myagent — 채울 함수 (`myagent/graph.py`, 정답 기준)

실행 `uv run python run_myagent.py 1`\~`5` · 채점 `uv run python -m tests.check_myagent 1`\~`5`

### 1강 `keep_unique` · `build_chain`

```python
def keep_unique(old, new):           # 나만의 리듀서: 처음 보는 것만 붙임
    merged = list(old)               # 원본은 건드리지 않고 복사
    for item in new:
        if item not in merged:
            merged.append(item)
    return merged

class EvidenceState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]   # id 기준 추가 · 교체
    ids: Annotated[list[str], keep_unique]                # 중복 없이 누적
    trace: Annotated[list[str], operator.add]             # 그냥 이어 붙임
    status: str                                           # 리듀서 없음 → 교체

def build_chain(steps, schema=EvidenceState):
    g = StateGraph(schema)
    for name, node in steps:
        g.add_node(name, node)
    names = [name for name, _ in steps]
    g.add_edge(START, names[0])
    for a, b in zip(names, names[1:]):   # 이웃끼리 짝: [a, b, c] → (a, b), (b, c)
        g.add_edge(a, b)
    g.add_edge(names[-1], END)
    return g.compile()                   # 조립 마무리. 실행은 invoke
```

- `keep_unique(["A", "B"], ["B", "C", "C"])` → `["A", "B", "C"]`. `operator.add`면 `["A", "B", "B", "C", "C"]`.
- `keep_unique`를 쓰면 노드가 실수로 전체를 반환해도 중복이 안 생긴다.

### 2강 `after_check` · `build_gated_graph`

```python
def after_check(state):
    return "tools" if state.get("status") == "allowed" else "finish"

def build_gated_graph(nodes, state_schema, context_schema=None, checkpointer=None):
    g = StateGraph(state_schema, context_schema=context_schema)
    for name in ("agent", "check", "tools", "finish"):
        g.add_node(name, nodes[name])
    g.add_edge(START, "agent")
    g.add_edge("agent", "check")                     # agent 다음엔 무조건 검사
    g.add_conditional_edges("check", after_check, {"tools": "tools", "finish": "finish"})
    g.add_edge("tools", "agent")
    g.add_edge("finish", END)
    return g.compile(checkpointer=checkpointer)
```

- **허용 목록 방식**: `"allowed"`일 때만 tools. 빈 값 · 처음 보는 값 · status 없음까지 전부 finish.
- `state["status"]`가 아니라 `state.get("status")` → 키가 없어도 에러 없이 finish.
- `context_schema` = 실행할 때 받을 context 모양 선언 → check가 `runtime.context`로 세션을 읽는다.

### 3강 `block_reason` · `limit_check`

```python
def block_reason(sent, call, limit):
    if len(sent) >= limit:                               # ① 한도 먼저
        return "budget_reached"
    if call_key(call) in [call_key(s) for s in sent]:    # ② 그다음 반복
        return "repeat_blocked"
    return "allowed"

def limit_check(get_limit=lambda ctx: ctx.limit):        # check 노드를 만들어 주는 공장
    def check(state, runtime: Runtime):
        ai = state["messages"][-1]
        if not ai.tool_calls:
            return {"status": "final_requested", "attempts": [], "trace": ["check/final_requested"]}
        limit = get_limit(runtime.context)               # 한도는 서버 context에서
        new = []
        for call in ai.tool_calls:
            reason = block_reason([*state["attempts"], *new], call, limit)
            if reason != "allowed":
                return {"status": reason, "attempts": [], "trace": [f"check/{reason}"]}
            new.append({"name": call["name"], "args": call["args"]})
        return {"status": "allowed", "attempts": new, "trace": ["check/allowed"]}
    return check
```

- `[*state["attempts"], *new]` = 지금까지 보낸 것 + 이번 메시지에서 방금 통과시킨 것 → 한 메시지의 여러 호출도 **하나씩** 센다.
- 막히면 `attempts: []`: 이번 호출은 실행되지 않으니 시도 기록에 안 넣는다.
- 통과하면 `attempts: new`만: `operator.add`라 전체를 반환하면 중복으로 쌓여 한도에 일찍 걸린다.

### 4강 `checkpoint_before` · `rerun_from`

```python
def checkpoint_before(app, config, node):
    for snap in app.get_state_history(config):   # 최신 사진부터
        if snap.next == (node,):                 # next는 튜플
            return snap
    return None

def rerun_from(app, snapshot, context):
    return app.invoke(None, snapshot.config, context=context)   # None = 이어서
```

- `snap.next == "check"`로 쓰면 튜플과 문자열이라 절대 같지 않다 → 항상 `None`.
- lesson04 강의 코드는 `reversed()`로 오래된 것부터 뒤집고 `[-1]`을 골랐다. 같은 사진을 찾는 다른 방법.

### 5강 `summary_middleware` · `make_memory_tools` · `read_prefs`

```python
def summary_middleware(model, trigger_tokens=400, keep_messages=10, **kwargs):
    return SummarizationMiddleware(model=model, trigger=("tokens", trigger_tokens),
                                   keep=("messages", keep_messages), **kwargs)

def make_memory_tools(prefix="travel_prefs"):
    @tool
    def remember_preference(key: Literal["lodging", "seat", "meal"], value: str,
                            runtime: ToolRuntime) -> str:
        """사용자가 앞으로의 출장에도 적용해 달라고 한 선호를 저장합니다. ..."""
        runtime.store.put((prefix, runtime.context.session["actor"]), key, {"text": value})
        return json.dumps({"saved": key}, ensure_ascii=False)

    @tool
    def recall_preferences(runtime: ToolRuntime) -> str:
        """..."""
        items = runtime.store.search((prefix, runtime.context.session["actor"]))
        return json.dumps({i.key: i.value["text"] for i in items}, ensure_ascii=False)

    return [remember_preference, recall_preferences]

def read_prefs(store, session, prefix="travel_prefs"):
    items = store.search((prefix, session["actor"]))
    return {i.key: i.value["text"] for i in sorted(items, key=lambda i: i.key)}
```

- 서랍 이름(namespace) = `(prefix, 사번)`, 사번은 **`runtime.context`에서만**.
- `recall_preferences`에는 모델이 채울 인자가 없다. `runtime`은 LangChain이 채우고 모델 스키마에서 빠진다(2장 `ToolRuntime`과 같음).
- `Literal[...]` = key를 세 값 중에서만 고르게 막음. docstring = 모델이 읽는 도구 설명서.

## lesson별 핵심

### lesson01 — 리듀서

```text
 교체 ['BOOK-001']                      ← ids: list[str]
 누적 ['POL-LODGE-01', 'BOOK-001']      ← ids: Annotated[list[str], operator.add]
```

- 리듀서 = 노드가 반환한 변경분을 기존 값과 합치는 규칙. `Annotated[타입, 리듀서]`로 필드마다 정한다. 반환하지 않은 필드는 그대로.
- `add_messages`: 새 id → 뒤에 추가, 같은 id → 그 자리에서 교체, `RemoveMessage(id=...)` → 삭제.
- `stream_mode="updates"` = 노드별 변경분, `"values"` = 합친 뒤 전체 상태.
- `record`는 직전 ToolMessage 중 `id` 있는 결과만 **새 근거로** 반환, `finish`는 `required - 모은 id`로 `complete` / `needs_evidence`.

### lesson02 — 조건부 edge와 권한 분기

```text
E01 / A01        → complete, 원장 도착 2회
E02              → permission_denied (남의 예약)
E01_POLICY_ONLY  → permission_denied (booking:read 없음)
```

- `tools_condition`만 쓰면 모델이 제안한 호출이 전부 실행된다(E02도 BOOK-001 금액을 받음) → check를 ToolNode **앞에**.
- `check_permission`: 도구 이름 등록 여부 → scope → 예약이면 본인 또는 담당 결재자.
- finish는 막힌 호출에도 같은 `tool_call_id`로 `"차단됨: ..."` 오류 ToolMessage를 붙여 짝을 맞춘다.

### lesson03 — 중복 호출 차단과 종료 조건

| 사례 (녹화 모델) | 결과 |
| --- | --- |
| 같은 규정 두 번 (limit 2) | `repeat_blocked`, 도착 1회 |
| 규정만 읽고 완료 제안 | `needs_evidence` |
| 같은 도구, 다른 topic (limit 3) | 반복 아님 → `complete` |
| 없는 예약 BOOK-009 | 시도 2회 · 근거 1건(`not_found`는 id 없음) → `needs_evidence` |
| 한도 1 + 같은 규정 두 번 | 한도를 먼저 봐서 `budget_reached` |

- 종료 조건 없는 그래프 + 같은 호출만 반복하는 모델 → 25스텝 `GraphRecursionError`까지 원장 12번, status도 답도 없음.

### lesson04 — 실행 기록으로 종료 원인 분석

```text
G02 사진: step 1 next=('check',) … step 5 next=('check',) 근거 [POL] → step 6 next=('finish',) permission_denied
G01 vs G02: ('check/allowed', 'check/permission_denied')
G01 vs G05: ('check/allowed', 'check/budget_reached')
G05 step 5부터 limit=2: complete, 이번에 원장 도착 [('lookup_booking', 'BOOK-001')]
G05 체크포인트 수(원래 실행 + 갈래 두 개): 19
```

- G02(권한 없음)와 G05(한도 1)는 결과(예약 금액 없음 · 근거 `[POL]` · 도착 1회)가 같다 → trace를 처음부터 비교해 갈라진 줄로 원인 구분.
- 재실행해도 원래 기록은 남고 갈래가 추가된다.
- LCEL 진단 체인(`with_structured_output(Diagnosis)`)은 사람용 설명, 판정은 그래프 status.
- `create_agent`도 `CompiledStateGraph`, 미들웨어가 노드로 들어간다. `ToolCallLimitMiddleware(run_limit=1)`은 한 메시지의 병렬 호출 2개를 **한꺼번에** 세서 둘 다 막음(도착 0). 우리 check는 하나씩 센다.

### lesson05 — 대화 요약과 장기 기억

- `SummarizationMiddleware(trigger=("tokens", 400), keep=("messages", 10))`: 마지막 호출 입력 1146 → 871토큰. 그런데 **전체**는 8806 → 11770으로 증가(요약 호출 9번 · 거의 매 턴 요약 · 요약 뒤 재조회).
- Store: 새 thread에서도 E01 선호가 읽히고, E02는 같은 도구로 자기 칸 `{}`을 읽는다.
- 나쁜 예 `recall_preferences_by_id(employee_id)`: 모델이 사번을 고르니 E02가 E01 선호를 가져감.
- 규정 금액 · 예약 요금 같은 원장 값은 어디에도 저장하지 않고 매번 조회.

## 실습 코드에 직접 단 주석

| 파일 · 위치 | 내 주석 | 메모 |
| --- | --- | --- |
| `lesson01_reducer.py` `record` | `for m in reversed(state["messages"]): #거꾸로돌면서` | 맨 뒤(방금 붙은 ToolMessage)부터 보다가 ToolMessage가 아니면 `break` → 직전 도구 결과만 |
| `lesson01_reducer.py` `build_graph` | `return g.compile() # compile = 실행.` | 정정: `compile()`은 조립 마무리, 실행은 `.invoke()` |
| `lesson01_reducer.py` `record` | `new.append(-` (`-` 한 글자 들어감) | 문법 오류는 아니지만 실행하면 dict에 단항 마이너스 → `TypeError`. 지워야 함 |
| `lesson04_history.py` `__main__` | `load_dotenv() # 중요한부분.` | 실제 모델 실행 전 `.env`의 API 키를 읽어 오는 줄 |
| `lesson04_history.py` 2절 | `#   config = {"configurable": {"thread_id": tid}} 에 들어가있고 invoke를 했기때문에 가능` | `get_state_history`로 G02 사진을 꺼낼 수 있는 건 1절에서 그 thread\_id로 invoke했고 체크포인터가 저장했기 때문 |
| `lesson04_history.py` 4절 | `invoke(None, before_check.config, context=ctx) # 따로 llm안넣고 before_check.config` | 새 입력 없이 사진 주소(config)만 주면 저장된 상태에서 이어 간다. 모델은 그래프에 이미 들어 있음 |

## 질문과 새로 알게 된 점

### 1. `messages`는 왜 `add_messages`고 나머지는 `operator.add`인가

| 필드 | 리듀서 | 합치는 방식 |
| --- | --- | --- |
| `messages` | `add_messages` | 뒤에 붙임. 단 **같은 id면 교체**, `RemoveMessage`면 삭제 |
| `evidence`, `trace` | `operator.add` | `기존 + 새것`. 무조건 붙임 |
| `required`, `status` | 없음 | 새 값으로 **덮어씀** |

```python
old = [AIMessage(id="a1", content="초안")]
new = [AIMessage(id="a1", content="수정본")]
operator.add  → [초안, 수정본]   # 같은 메시지가 두 번
add_messages  → [수정본]         # id가 같으니 교체
```

- 메시지는 id가 있는 대화 기록 → 수정(사람이 tool call을 고쳐 다시 넣기), 삭제(요약의 `RemoveMessage`), 편의(`("user", "안녕")`도 Message로 바꾸고 id 부여)가 필요하다.
- evidence · trace는 그냥 dict · 문자열이라 쌓기만 하면 된다. 대신 중복을 안 거르니 **새 항목만** 반환해야 한다. 전체를 반환하면 `기존 + (기존 + 새것)`.
- required · status는 현재 값 하나만 의미가 있어서 덮어쓰기.

### 2. `record` · `finish`는 무엇을 하나

```text
record 전 evidence: [R-101]
이번 ToolMessage:   R-102 (id 있음), 오류 메시지 (id 없음)
new = [R-102]  →  record 후 evidence: [R-101, R-102]

required = [R-101, R-102, R-103], evidence = [R-101, R-102]
missing = {R-103}  →  status = "needs_evidence"
```

- `{e["id"] for e in evidence}` = 모은 id 집합(중복은 하나로), `set(required) - 모은 id` = 아직 없는 id(차집합).
- 모델이 "다 확인했다"고 해도 믿지 않고 **원장에서 실제로 받은 id**로만 완료를 판단하는 구조.

### 3. ToolMessage가 무엇인가

| 종류 | 누가 만드나 | 내용 |
| --- | --- | --- |
| `HumanMessage` | 사용자 | 질문 |
| `AIMessage` | 모델 | 답변, 또는 "이 도구를 이렇게 불러 줘"(`tool_calls`) |
| `ToolMessage` | 도구 노드 | 도구를 실제로 실행한 **결과** |

```python
AIMessage(content="", tool_calls=[{"id": "call_1", "name": "get_reservation", "args": {"rid": "R-102"}}])
ToolMessage(tool_call_id="call_1", content='{"id": "R-102", "hotel": "서울호텔", "date": "12-20"}')
```

- 모델은 도구를 직접 실행하지 못한다 → 요청만 하고, 도구 노드가 실행해 결과를 ToolMessage로 붙인다. `tool_call_id`로 요청과 짝(2장 pairing).
- record는 그 `content`를 열어 `id`가 있으면 근거, `{"error": ...}` · `[]`처럼 id가 없으면 버린다. id가 있다 = 원장에서 실제 기록을 찾아왔다.

### 4. `ToolNode`와 `tools_condition`의 차이

| | `ToolNode` | `tools_condition` |
| --- | --- | --- |
| 정체 | **노드** (`add_node`) | **라우터 함수** (`add_conditional_edges`) |
| 하는 일 | `tool_calls`를 실제로 실행 | 마지막 메시지에 `tool_calls`가 있는지 확인 |
| 결과 | ToolMessage를 messages에 붙임 | `"tools"` 또는 `END`라는 **이름만** |
| 상태 변경 | 함 | 안 함 |
| 비유 | 일하는 직원 | 갈림길의 표지판 |

- lesson02부터 `tools_condition` 자리를 **check + after_check**가 대신한다. 같은 표지판이지만 status가 `"allowed"`일 때만 tools로. 직원(ToolNode)은 그대로.

### 5. "누적 필드는 요청마다 빈 목록으로" — `--stale-only` 실험

- 녹화 모델은 규정(POL)만 읽고 예약은 안 읽은 채 완료를 제안한다. `required = [POL-LODGE-01, BOOK-001]`.

| | 빈 목록으로 시작 | 지난 근거가 남은 시작 |
| --- | --- | --- |
| 시작 evidence | `[]` | `[BOOK-001 (지난번 99,000원)]` |
| 이번에 읽은 것 | POL | POL |
| finish | **needs\_evidence** ✅ | **complete** ❌ |

- 이번에 예약을 한 번도 안 읽었는데 지난 요청의 BOOK-001 때문에 통과 → 금액이 바뀌었으면 옛날 금액으로 "근거 완비" 답.
- 원인: `operator.add`는 붙이기만 하고 비우지 않는다. 같은 thread\_id로 이전 상태를 이어받으면 섞인다.
- 그래서 `start_state()`가 요청마다 `evidence` · `attempts` · `trace`를 `[]`로 시작한다.

### 6. check · after\_check를 나눈 이유

- check: 방금 모델이 낸 `AIMessage`(`messages[-1]`)의 tool\_calls를 **서버 세션(`runtime.context`)** 기준으로 판정 → `status` · `trace`에 기록. 대화에 "나 관리자야"라고 써도 영향 없음.
- `check_permission` 반환: `final_requested`(도구 요청 없음) · `unknown_action` · `permission_denied` · `allowed`.
- after\_check: 판정 없이 status를 길 이름으로 바꾸기만. 라우터는 상태를 못 쓰므로 판정까지 라우터에서 하면 기록이 안 남는다.

### 7. attempts · call\_key · 검사 순서

| 필드 | 언제 쌓이나 | 무엇을 재나 |
| --- | --- | --- |
| `attempts` | 원장에 **보낼 때** | 한도 (실패한 호출도 1회) |
| `evidence` | id 붙은 결과가 **돌아올 때** | 완료 |

```text
("lookup_policy", '{"topic": "lodging"}')   ← 첫 번째
("lookup_policy", '{"topic": "lodging"}')   ← 두 번째, id는 달라도 같음 → 반복
("lookup_policy", '{"topic": "receipts"}')  ← 인자 다름 → 반복 아님
```

- tool\_call id(`call_1`, `call_2`)는 매번 새로 붙으니 빼고 비교. `sort_keys=True` = 인자 순서만 다른 같은 호출도 잡기.
- limit=1 + 같은 규정 두 번 → 두 번째는 보낸 것 1개 ≥ 1이라 **한도에서 먼저** 걸려 `budget_reached`(반복 검사까지 안 감).

### 8. `recursion_limit`

- 슈퍼스텝 = 그래프가 노드 하나씩 실행하는 한 걸음. `recursion_limit`(기본 25) = invoke 한 번에 걸을 수 있는 최대 걸음 수.
- 종료 조건이 없으면 agent ↔ tools 25걸음(tools 약 12번)에서 예외 → 왜 멈췄는지 상태에 안 남는다.
- 정상 멈춤은 check · finish가 사유를 적으며 처리, `recursion_limit`은 마지막 방어선.

### 9. thread\_id · 체크포인터 · 되감기 (아주 쉽게)

- 그래프는 원래 invoke가 끝나면 **아무것도 기억하지 않는다**.
- `thread_id` = 채팅방 이름. `{"configurable": {"thread_id": "G02"}}`. 같은 이름이면 그 방에 이어서, 다른 이름이면 새 방.
- 체크포인터 = 그 방의 자동 저장. 노드가 한 칸 움직일 때마다 **상태 전체 + 다음 갈 노드**(`next`)를 사진으로 저장. 체크포인터가 없으면 thread\_id도 의미 없음.
- 사진 활용 ① 원인 찾기: 정상 방(G01)과 trace를 비교해 처음 달라진 장면. ② 세이브 불러오기: `invoke(None, 사진.config, context=새 설정)` → 앞 단계는 건너뛰고 막힌 곳부터, 원래 사진은 남고 갈래 추가.

### 10. 요약 미들웨어의 함정

- 최근 N개만 원문, 그 전은 요약 한 덩어리로 바꿔 입력을 줄인다.
- 요약도 LLM 호출이라 기준이 낮으면(400토큰) 거의 매번 요약 → 전체 비용 증가. 대화가 정말 길 때만.

### 11. Store와 "사람(사번)이면 context인가"

- 맞다. 사번은 `runtime.context.session["actor"]`에서 꺼낸다.

| | 비유 | 예시 | 누가 정하나 |
| --- | --- | --- | --- |
| **context** | 지금 로그인한 사람의 신분증 | `actor: "E01"`, 권한, 한도 | 서버 |
| **thread\_id** (config) | 채팅방 이름 | `"G02"` | 서버 |
| **state** | 그 방에서 진행 중인 작업 메모 | messages, evidence, status | 노드들 |
| **Store** | 사람별 메모장 | E01의 선호 | 도구가 저장 · 조회 |

- 체크포인터는 thread\_id로 "이 방 기록"을, Store는 context의 사번으로 "E01 메모장"을 연다 → E01이 어느 방에서 물어도 같은 메모장.
- context는 저장되지 않는다. invoke마다 새로 넘기는 신분증.

### 12. (사이드 질문) 1장 lesson02 `memo_agent` — checkpointer와 thread\_id

```python
memo_agent = create_agent(..., checkpointer=InMemorySaver())   # 저장소
cfg = {"configurable": {"thread_id": "lesson02"}}              # 어느 방인지
memo_agent.invoke({"messages": [HumanMessage("질문1")]}, context=ctx, config=cfg)
memo_agent.invoke({"messages": [HumanMessage("질문2")]}, context=ctx, config=cfg)  # 질문1 기록 이어짐
memo_agent.get_state(cfg).values["messages"]                    # 그 방에 저장된 내용
```

- invoke만 쓰면 매번 새 대화. checkpointer + thread\_id를 주면 invoke가 끝날 때마다 그 방의 state(messages 전체)가 저장되고, 다음 invoke는 저장된 기록 뒤에 새 질문을 붙여 이어 간다 → lesson02에서 저장된 messages가 4개 → 6개.
- `InMemorySaver` = 파이썬 프로세스 메모리에 저장, 프로그램이 끝나면 사라짐(실습 · 테스트용). 실서비스는 `SqliteSaver` · `PostgresSaver`처럼 DB.
- 기록이 이어져도 근거는 이번 요청 것만: `current_turn`이 마지막 질문 이후만 봐서 두 번째 요청의 근거가 `[]`.
- 새 thread\_id = 앞 기록 없는 새 방, 보통 uuid로 만든다.
- **checkpointer에 thread\_id만 주는 게 아니라 context도 매번 같이 넘긴다.**

| | context | config의 thread\_id |
| --- | --- | --- |
| 내용 | 세션(actor, scopes), calls | 대화 방 번호 |
| 저장 | 안 됨 | checkpointer가 messages 저장 |
| 빼면 | 도구가 신원을 못 읽음(권한 검사 불가) | 새 대화처럼 기록이 안 이어짐 |

- context를 저장하지 않는 이유: 신원은 기록에서 꺼내 믿으면 안 되는 값. 대화 기록은 이어 가도 "지금 묻는 사람이 누구인지"는 요청마다 로그인 세션에서 다시 받는다.

## 핵심 정리

1. 노드는 바뀐 필드만 반환한다. 리듀서 없음 = 교체, `operator.add` = 이어 붙이기, `add_messages` = id 기준 추가 · 교체 · 삭제.
2. 누적 필드에는 새 항목만 반환하고, 요청마다 빈 목록으로 시작한다.
3. 판정은 check 노드, 이동은 라우터. check를 ToolNode 앞에 두고 세션은 `runtime.context`에서 읽는다.
4. 권한 → 한도(attempts) → 반복(call\_key) 순서로 막고, 완료는 finish가 evidence로 판정한다. `recursion_limit`은 마지막 방어선.
5. 체크포인터 + thread\_id로 상태가 기록되고, `invoke(None, snapshot.config)`로 그 지점부터 재실행한다.
6. 요약은 비용이 들 수 있고, Store namespace는 모델 인자가 아니라 세션 신원으로만 만든다.

## 확인 문제

**1.** `operator.add` 필드에 record가 `state["evidence"] + new`를 반환하면?

① 새 근거만 추가 ② new로 교체 ③ 기존 근거가 한 번 더 쌓임 ④ 오류

<details>
<summary>정답</summary>

③. `operator.add`는 기존 값 + 반환값이라 기존 근거가 중복된다. 새 항목만 반환한다.

</details>

**2.** `add_messages` 필드에 이미 있는 id의 메시지를 반환하면?

① 그 자리에서 교체 ② 뒤에 추가 ③ 삭제 ④ 무시

<details>
<summary>정답</summary>

①. 같은 id는 순서를 유지한 채 교체된다.

</details>

**3.** `after_check({"status": "approved_by_admin"})`의 반환값은?

① `"tools"` ② `KeyError` ③ `None` ④ `"finish"`

<details>
<summary>정답</summary>

④. `"allowed"`만 tools, 나머지는 전부 finish(허용 목록 방식).

</details>

**4.** limit=1에서 `POLICY, POLICY, FINAL`을 제안하면 status는?

① repeat\_blocked ② budget\_reached ③ permission\_denied ④ needs\_evidence

<details>
<summary>정답</summary>

②. 반복이기도 하지만 한도를 먼저 보므로 `budget_reached`.

</details>

**5.** check 노드와 after\_check 라우터를 나눈 이유는?

<details>
<summary>정답</summary>

라우터는 경로 이름만 돌려주고 상태를 쓰지 못한다. 판정을 노드에 둬야 status · trace가 상태와 체크포인트에 남아 나중에 왜 멈췄는지 추적할 수 있다.

</details>

**6.** Store namespace를 도구 인자로 받으면 안 되는 이유는?

<details>
<summary>정답</summary>

모델이 남의 신원을 인자로 넣을 수 있어 다른 사용자의 기억이 샌다(E02가 E01 선호를 가져감). 신원은 서버가 넣은 `runtime.context`에서만 읽는다.

</details>
