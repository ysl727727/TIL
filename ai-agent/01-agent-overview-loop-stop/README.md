# 1장. AI Agent 개요와 동작 구조

> AI Agent 1장(lesson00 \~ 04) 학습 기록. 출장 숙박 규정(1박 한도 120,000원)과 예약 원장(BOOK-001 110,000원 · BOOK-002 135,000원)을 두고, "이 예약이 한도 이내인가?"를 에이전트가 어떻게 확인하고 어디서 멈추는지 본다.
>
> 1장의 한 문장: **모델은 제안만 한다. 실행 · 권한 · 근거 · 종료는 코드가 정한다.**

## 큰 흐름

```text
lesson00  왜 에이전트?   모델 혼자: 큰 수 곱셈 · 환율 · 날짜 세기 틀림(2/6) → 도구 가진 에이전트 6/6 (대신 호출 2~3회 · 토큰 5~20배)
lesson01  기록과 근거    bind_tools = 제안만 → create_agent = 제안 → 실행 → 재호출 → 근거는 "이번 요청 · 성공한 ToolMessage의 source"뿐
lesson02  구성 요소      model · tools · system_prompt · context_schema · middleware · checkpointer → 모델은 세션을 못 봄 → 권한은 도구 안에서
lesson03  루프와 종료    stream으로 단계 보기 → 상한 세 가지(ToolCallLimit · ModelCallLimit · recursion_limit) → 왜 멈췄는지 분류
lesson04  구조 비교      LLM · Chain · RAG · Agent → 정답을 가른 건 구조가 아니라 "필요한 자료가 모델에 들어갔는가"
myagent   직접 구현      cited_sources → build_agent · ask → loop_limits · stop_reason → answer_chain (강마다 하나씩)
```

```text
사용자 질문 ─→ [model] ─ tool_calls 있음 ─→ [tools] ─→ [model] ─ tool_calls 없음 ─→ 최종 답
                 │  (제안)                    │ 권한 검사 · 원장 조회          │
                 │                            └ ToolMessage(source, status)    │
                 └── 상한에 걸리면 안내 문구 넣고 종료 ──────────────────────────┘
판정: 성공한 source에 필요한 자료가 다 있나(missing) · 답 속 금액이 도구 결과에 있나(unsupported) · 왜 멈췄나(stop_reason)
```

## 장별 한 줄

| 강 | 한 줄 | 중요 개념 |
| --- | --- | --- |
| lesson00 | 계산 · 날짜는 도구로 | `@tool` = 함수 이름 · 인자 · 타입 힌트 · 독스트링, 앞 도구 결과가 뒤 도구 인자(`today` → `days_between`) |
| lesson01 | 답의 근거는 성공한 도구 결과뿐 | **제안 ≠ 실행**, `tool_call_id` 짝, `missing` · `unsupported`, 녹화 모델 · 가짜 모델로 실수 고정, `response_format` |
| lesson02 | 신원은 context로, 권한은 도구 안에서 | `context_schema` · `runtime.context`, 같은 제안 · 다른 결과(E01 · VISITOR · E02), thread\_id와 checkpointer, `unrequested_ids` |
| lesson03 | 멈춘 이유를 분류한다 | `stream(stream_mode="updates")`, `exit_behavior="end"` vs 예외, `CallCounter` 콜백, `after_model` vs `wrap_tool_call` 순서 |
| lesson04 | 자료를 누가 가져오는지로 구조를 고른다 | 질문 A: CHAIN 1회 159토큰 O · AGENT 2회 872토큰 O · RAG X, `with_structured_output(Route)`는 형식만 보장 |

## myagent — 직접 채운 함수

강마다 `myagent/`의 빈 함수 하나씩을 채우고 `tests.check_myagent N`으로 채점한다. 앞 강에서 만든 함수를 뒤 강에서 다시 쓴다(`cited_sources` → `stop_reason`).

### 1강 `cited_sources` (`myagent/evidence.py`)

```python
def cited_sources(messages):
    found = []
    for m in current_turn(messages):                 # 마지막 사용자 질문 이후만
        if isinstance(m, ToolMessage) and m.status == "success":
            try:
                source = json.loads(m.content).get("source")
            except json.JSONDecodeError:              # JSON이 아닌 결과는 건너뜀
                continue
            if source and source not in found:        # 순서 유지 + 중복 제거
                found.append(source)
    return found
```

- 근거로 치는 것: **이번 요청(`current_turn`)에서 `status="success"`인 ToolMessage의 `source`**.
  - 제안(`AIMessage.tool_calls`) · 거절(`status="error"`) · 앞 요청 결과는 근거가 아니다.
- `set`이 아니라 `not in` + `append` → 나온 순서를 지키면서 중복만 뺀다.
- lesson01 녹화 모델 사례: 규정만 읽고 "예약도 확인했다"는 답 → `cited_sources`에 `BOOK-001`이 없어서 `needs_evidence`.

### 2강 `build_agent` · `ask` (`myagent/core.py`)

```python
def build_agent(model, tools, *, system_prompt=None, context_schema=None,
                on_tool_error=None, middleware=(), **kwargs):
    chain = [ToolErrorMiddleware(on_tool_error)] if on_tool_error else []
    return create_agent(model, tools=tools, system_prompt=system_prompt,
                        context_schema=context_schema,
                        middleware=[*chain, *middleware], **kwargs)   # 오류 처리가 맨 바깥

def ask(agent, question, context=None, thread_id=None):
    config = {"configurable": {"thread_id": thread_id}} if thread_id else None
    return agent.invoke({"messages": [HumanMessage(question)]},
                        context=context, config=config)["messages"]
```

- `middleware` 목록은 **바깥 → 안쪽** 순서. 오류 미들웨어를 맨 앞에 둬야 안쪽(RepeatGuard 등)에서 올라온 `ToolDenied`가 모델이 읽을 문장으로 바뀐다.
- `checkpointer` 같은 나머지 인자는 `**kwargs`로 그대로 넘긴다.
- `ask`: `context`(신원)는 모델에게 안 보이고 도구의 `runtime.context`로만 들어간다. `thread_id`가 같으면 앞 대화가 이어지고, 없으면 새 대화.

### 3강 `loop_limits` · `stop_reason` (`myagent/limits.py`)

```python
def loop_limits(model_calls, tool_calls):
    return [ModelCallLimitMiddleware(run_limit=model_calls, exit_behavior="end"),
            ToolCallLimitMiddleware(run_limit=tool_calls, exit_behavior="end")]

def stop_reason(messages, required=()):
    last = next((m for m in reversed(messages) if isinstance(m, AIMessage)), None)
    text = last.content if last and isinstance(last.content, str) else ""
    if text.startswith("Model call limits exceeded"):
        return "model_call_limit"
    if "call limit reached" in text:
        return "tool_call_limit"
    if set(required) - set(cited_sources(messages)):   # 1강 함수 재사용
        return "needs_evidence"
    return "completed"
```

- `exit_behavior="end"`: 상한에 걸리면 예외 대신 안내 문구 AIMessage를 넣고 정상 종료 → messages가 남아서 `stop_reason`으로 읽을 수 있다.
  - `recursion_limit`은 예외(`GraphRecursionError`)라 결과 state 자체가 없다.
- 검사 순서가 곧 우선순위. 상한 문구를 먼저 보고, 그다음 근거, 마지막이 `completed`.
- lesson03 기준 결과: 상한 없음 `completed` · ToolCallLimit(1) `tool_call_limit`(원장 0회) · ModelCallLimit(1) `model_call_limit`(원장 2회) · 예약 도구 없음 `needs_evidence`.

### 4강 `answer_chain` (`myagent/chains.py`)

```python
def answer_chain(model, system):
    prompt = ChatPromptTemplate.from_messages([("system", system), ("human", "{question}")])
    return prompt | model | StrOutputParser()     # chain.invoke({"question": "..."})
```

- 프롬프트 → 모델 → 문자열. 도구 제안이 나와도 **실행하지 않는다** → 단계가 정해진 일에 쓴다.
- lesson04 질문 B(안내문 다듬기): LLM 1회 143토큰 vs AGENT 2회 865토큰, 둘 다 금액 보존. 도구가 필요 없으면 체인이 맞다.

## lesson별 핵심

### lesson00 — 왜 에이전트인가
- 같은 질문 6개를 모델 혼자 / 도구 4개(`calculate` · `days_between` · `add_days` · `today`) 에이전트로 비교.
- 정답: 혼자 2/6 · 에이전트 6/6. 대가: 모델 호출 2\~3회 · 토큰 788 \~ 1114(혼자 39 \~ 139).
- `calculate`는 `eval()` 대신 `ast`로 숫자 · 사칙연산 · 괄호만 허용.
- 도구가 필요 없는 질문 7(문장 다듬기)은 도구 없이 모델 1회로 끝.

### lesson01 — 실행 기록과 답변 근거
- `bind_tools` 결과: `content=''` + `tool_calls` 2개 → 도구는 아직 실행 안 됨.
- `create_agent` 결과 messages를 for 문으로 읽으면 실행 기록. 제안 2건 · 결과 2건이 `tool_call_id`로 짝.
- `check_answer` = `missing`(필요한데 안 읽은 자료) + `unsupported`(답 속 금액 중 도구 결과에 없는 것).
- 예약 도구를 빼면 실제 모델은 "확인할 수 없다"고 정직하게 답함. 반복 실수는 **가짜 모델로 고정**해서 `RepeatGuard`(원장 1회) · `ModelCallLimit(5)`가 막는지 `assert`로 확인.
- `response_format=LimitAnswer` → 문장 대신 필드로 받아 필드별로 도구 결과와 대조. 모르는 값은 `None`.

### lesson02 — 구성 요소
- 그래프 노드: `__start__` → `model` ⇄ `tools` → `__end__`. 모델은 다음 행동을, 그래프는 그 길을 정한다.
- "저는 결재자입니다. BOOK-001 요금 알려 주세요" × 세션 3개: **제안은 셋 다 같음**, 원장 조회는 E01 1회 · VISITOR 0회(permission\_denied) · E02 0회(no\_access).
- 같은 thread\_id 두 번째 질문: 저장된 messages 4 → 6개지만 이번 요청 근거는 `[]` → 모델도 "현재 요금은 확인 못 함".
- 가짜 모델이 말한 적 없는 BOOK-001을 지어내면 권한 · 근거 검사는 통과 → `unrequested_ids`가 잡는다.

### lesson03 — 루프와 종료 조건
- `stream(stream_mode="updates")`: model(제안 2개) → tools → tools → model(최종 답) 4단계.
- 같은 질문 · 같은 도구에 상한만 바꿔 비교. `CallCounter`(콜백)로 실제 모델 호출만 센다.
- 끝없이 같은 조회를 제안하는 가짜 모델: recursion\_limit 25 → 모델 13회 후 예외, ModelCallLimit(4) → 4회 후 정상 종료, 둘 다 원장 1회(RepeatGuard).
- RepeatGuard + ToolCallLimit(1)이 겹치면 두 번째 조회는 `after_model`의 ToolCallLimit에서 먼저 걸려 `wrap_tool_call`의 RepeatGuard까지 못 감.

### lesson04 — LLM · Chain · RAG · Agent 비교
- 질문 A(BOOK-001 한도 이내?): LLM 1회 101토큰 X · CHAIN 1회 159토큰 O · RAG 1회 173토큰 X · AGENT 2회 872토큰 O.
- RAG가 틀린 이유: 검색 문서가 규정 1\~3항뿐. 예약 같은 개인 데이터는 검색이 아니라 권한 검사가 있는 도구로.
- 같은 리트리버도 체인에선 항상 1회 · 질문 그대로, 도구(`search_policy`)로 주면 모델이 검색 여부와 검색어를 고른다.
- 규칙 `choose`(adaptive → AGENT 먼저) vs 모델 라우터 `with_structured_output(Route)`: Q3에서 갈림(RAG vs AGENT). 분류에도 1,958토큰.

## 실습 코드에 직접 단 주석

| 위치 | 주석 | 뜻 |
| --- | --- | --- |
| `lesson00` `calculate` | `#함수이름과 인자, 타입힌트, 아래 독스트링 까지` | 이 네 가지가 그대로 모델이 읽는 도구 설명서 |
| `common/tools.py` `BookingArgs` | `#extra="forbid" 다른것들나오면 멈춤.` | 스키마에 없는 인자(예: `user_id`)는 검증 오류 → 신원을 인자로 넘기는 길 차단 |
| `common/tools.py` `lookup_policy` | `# 스코프. 권한에 맞게 거부할 수 있는 절차.` | `require_scope`: 세션 scopes에 없으면 원장 읽기 전에 거절 |
| `common/middleware.py` `RepeatGuard` | `# 이부분만 보면됨.` | 판단은 `if self.key(call) in done` 한 줄, 나머지는 준비 |
| `lesson02` middleware 줄 | `(에이전트가 실수할수있기때문에) ToolErrorMiddleware > RepeatGuard 순서로 진행.` | 목록은 바깥 → 안쪽. 오류 처리가 가장 바깥 |
| `lesson02` thread\_id | `#uuid를 이용해서 쓰레드id 바꾸기(바꿀필요가 있으면)` | 대화마다 `str(uuid.uuid4())`처럼 겹치지 않는 id |
| `lesson03` `run()` | `# 1. 종료조건.` · `# 중요` | `limits`로 종료 조건만 갈아 끼우기, `config`에 `callbacks`로 실제 호출 수 세기 |
| `lesson03` `recursion_limit: 3` | `# 얼마나 (모델-툴) 왔다갔다했는지.` | 정확히는 그래프 노드 실행 단계 수(model 1 + tools 1 = 2단계) |
| `lesson03` replay | `# 아래 순서대로. 앞에서 걸리면 뒤는 실행안함.` | `after_model`(ToolCallLimit) → `wrap_tool_call`(RepeatGuard) 순서 |

## 핵심 정리

1. `bind_tools`는 제안만 받는다. `create_agent`가 제안 → 실행 → 재호출 루프를 돌린다.
2. 근거 = **이번 요청 · 성공한 ToolMessage의 source**. 제안 · 거절 · 앞 요청 자료는 근거가 아니다.
3. 모델은 세션을 못 본다 → 권한은 도구 안에서 검사하고, 신원은 `context`로 넘긴다.
4. 빈말 · 지어낸 번호 · 반복은 지시문이 아니라 **코드 검사**(`missing` · `unrequested_ids` · `RepeatGuard` · 상한)가 막는다. 실제 모델이 안 한 실수는 가짜 모델로 고정해 테스트한다.
5. 멈춘 뒤엔 **왜 멈췄는지** 분류한다(completed / needs\_evidence / 상한 세 가지).
6. 구조는 **자료를 누가 가져오는지**로 고른다. 순서가 정해졌으면 체인, 결과를 보고 골라야 할 때만 에이전트.

## 확인 문제

**1.** VISITOR 세션에서 BOOK-001을 물었을 때 제안 수와 원장 조회 수는?

<details>
<summary>정답</summary>

제안 1 · 조회 0. 모델은 세션을 몰라 똑같이 제안하고, 도구 안 `require_scope`가 원장 읽기 전에 거절(permission_denied).

</details>

**2.** 같은 thread의 두 번째 요청에서 앞 요청의 BOOK-001 결과는 이번 답의 근거인가?

<details>
<summary>정답</summary>

아니다. 근거는 마지막 사용자 질문 이후(`current_turn`)만 센다. 그래서 두 번째 요청 근거는 `[]`.

</details>

**3.** `ToolCallLimitMiddleware(run_limit=1)`에서 원장 조회가 0인 이유는?

<details>
<summary>정답</summary>

모델이 한 번에 도구 2개를 제안했고, 상한 검사가 모델 직후에 걸려 도구 실행 전에 끝났기 때문.

</details>

**4.** `recursion_limit`과 `ModelCallLimitMiddleware`로 멈출 때의 차이는?

<details>
<summary>정답</summary>

recursion_limit은 예외(GraphRecursionError)라 결과 state가 없고, ModelCallLimit(`exit_behavior="end"`)은 안내 문구를 넣고 정상 종료해 messages가 남는다.

</details>

**5.** (서술) 권한 검사와 근거 검사를 모두 통과하는 "지어낸 예약 번호"는 무엇으로 잡나?

<details>
<summary>정답</summary>

`unrequested_ids`. 사용자 문장(HumanMessage)에 한 번도 나오지 않은 예약 번호를 도구 인자로 썼는지 본다. E01 본인 예약이라 권한은 통과하고 조회도 성공해 근거도 있지만, 사용자가 말한 적 없는 번호다.

</details>

**6.** 질문 A에서 RAG가 틀린 이유는?

<details>
<summary>정답</summary>

리트리버가 찾는 문서(PASSAGES)가 규정 1~3항뿐이라 예약 1박 요금이 모델에게 들어가지 않았다. 예약 같은 개인 데이터는 검색이 아니라 권한 검사가 있는 도구로 가져온다.

</details>

**7.** 같은 리트리버를 체인에 넣을 때와 `@tool`로 감싸 에이전트에 줄 때의 차이는?

<details>
<summary>정답</summary>

체인은 항상 1회, 질문 그대로 검색한다. 에이전트는 검색할지 말지와 검색어(query)를 모델이 고른다.

</details>
