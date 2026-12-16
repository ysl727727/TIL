# 4장. MCP 연동 — 클라이언트와 서버

> AI Agent 4장(lesson01 \~ 06) 학습 기록. 1 \~ 3장은 도구 함수가 내 프로그램 안에 있었고, 4장은 **도구가 다른 프로그램(MCP 서버)에 있다**.
> 사례: 출장 도우미가 규정 서버(`trip-policy`)와 예약 서버(`travel-desk`)의 도구를 빌려 쓴다.
> 4-1 · 4-3은 핵심이라 자세히, 4-2 · 4-4 · 4-5 · 4-6은 요점만 정리했다.
>
> 4장의 한 문장: **내 프로그램이 주방(서버)을 직접 켜고, 주문 창구(stdio)로 JSON 주문서를 주고받는다. 보내기 전에 막고, 받은 뒤에 확인한다.**

## 큰 흐름

```text
 내 프로그램 (호스트)                                   규정 서버 (별도 프로그램)
 create_agent ─ LangChain 도구 ─ MCP 클라이언트 ══ stdio ══ FastMCP 서버 ─ lookup_policy()
                                     ├ initialize : 인사 · 서로 뭘 할 수 있는지 확인
                                     ├ tools/list : 도구 목록 (이름 · 설명 · 입력 스키마)
                                     └ tools/call : 도구 실행 → 결과

모델 제안(tool_calls) → [4-5] 호출 전 검사 allow_call → handler(request) = 실제 전송 → [4-6] 응답 검증 read_result → 모델
                              └ 거절 → "거절됨(사유)", 전송 0회                       └ 실패 → "검증 실패(사유)", 본문 버림
```

| 강 | 핵심 한 줄 | 가능해지는 것 |
| --- | --- | --- |
| 4-1 연결과 목록 | 세 가지 요청, 세션 하나 재사용, MCP 도구 → LangChain 도구 | 다른 프로그램의 도구를 내 에이전트에 그대로 붙여 씀 |
| 4-2 공개 범위 | 발견 목록에서 업무별 메뉴만 건넨다 | 필요 없는 도구를 모델이 아예 모르게 함 |
| 4-3 도구 고르기 | 29개 중 질문마다 몇 개만 고르고, 빗나가면 다시 찾는다 | 도구가 많아도 토큰을 아끼고 맞는 도구를 건넴 |
| 4-4 서버 만들기 | `@mcp.tool()`은 등록만, 신원은 `lifespan` → `ctx` | 내 함수를 MCP 도구로 공개하고 신원을 안전하게 전달 |
| 4-5 호출 권한 | 보내기 **전** 검사(호스트) + 열어 주기 전 판정(서버) | 권한 없는 호출 · 이상한 인자를 서버에 안 보내고, 남의 예약을 못 보게 함 |
| 4-6 응답 검증 | 받은 **뒤** 검증: 오류 → 형식 → 출처 | 성공 응답이라도 틀린 문서 · 실패를 답의 근거로 안 씀 |

- **목록(tools/list)은 메뉴판일 뿐**, **모델의 제안(tool\_calls)도 실행이 아니다**. 실제 실행은 tools/call뿐.
- MCP 도구는 비동기 전용 → `ainvoke` · `astream` · `async with`.

## 백엔드 단어 — 식당 비유 하나로

백엔드 지식이 부족해서 4장 단어를 식당 하나로 묶어 이해했다.

| 4장 단어 | 식당 비유 |
| --- | --- |
| 내 프로그램 (호스트) | 손님을 상대하는 홀 매니저 |
| 모델 (LLM) | 메뉴를 보고 주문을 정하는 손님 |
| MCP 클라이언트 | 주방에 주문을 전달하는 직원 |
| MCP 서버 (`booking_server.py`) | 실제로 요리하는 주방 |
| 도구 (`lookup_booking` 등) | 주방의 요리 하나하나 |
| stdio | 홀과 주방을 잇는 주문 창구 |

1. **프로그램 · 프로세스 · 기동.** 프로그램 = 파일로 저장된 코드(`booking_server.py` 자체, 아직 아무것도 안 함). 프로세스 = 그 프로그램이 실행 중인 상태(같은 파일을 두 번 실행하면 두 개). 기동 = 프로세스를 띄우는 것. 레시피북(프로그램) vs 불 켜고 일하는 주방(프로세스).
2. **서버 · 클라이언트.** 서버 = 기능을 가진 쪽, 요청을 기다렸다 처리(4장에선 도구 코드가 서버 안). 클라이언트 = "이 도구 실행해 줘"라고 요청하는 쪽. 컴퓨터 종류가 아니라 **역할 이름** → 같은 노트북 안에서도 나뉜다.
3. **호스트.** 클라이언트를 품고 모델 · 에이전트를 돌리는 우리 앱 전체(`lesson04_register.py` 같은 실습 파일). 어떤 도구를 보여 줄지(메뉴) · 누가 무엇을 해도 되는지(권한)를 정한다. 호스트 안에 모델(손님)과 MCP 클라이언트(직원)가 같이 있다.
4. **MCP.** Model Context Protocol. "목록은 이렇게 묻고, 실행은 이렇게 요청한다"는 약속. 지키기만 하면 누가 만든 서버든 같은 방식으로 붙는다(콘센트 규격).
5. **`booking_server.py`.** 예약 정보를 다루는 MCP 서버(이름 `travel-desk`). `policy_server.py`는 규정 서버(`trip-policy`).
   - `FastMCP`: 서버를 쉽게 만드는 도구 상자. `mcp = FastMCP("travel-desk", ...)`가 서버 객체.
   - `@mcp.tool()`: "이 함수를 도구로 등록해" 표시. 등록만, 실행 안 함.
   - 도구 `lookup_limit`(지역별 숙박 한도) · `lookup_booking`(예약 1박 요금).
   - `lifespan`: 켜질 때 한 번 "이 서버는 누구 것인지"를 정함.
   - `log()`: 기록은 파일이나 stderr로(`print()` 금지).
   - `mcp.run(transport="stdio")`: 가동 줄. 이때부터 stdin으로 요청을 기다림. 실습에선 직접 실행하지 않고 클라이언트가 띄운다.
6. **자식 프로세스.** 실습 파일(부모)이 `booking_server.py`(자식)를 띄운다. 부모가 끝나면 자식도 끝나고, 부모가 자식의 stdin · stdout을 쥐고 있어서 바로 대화한다. 홀 매니저가 영업 시작하며 주방 불을 켜고, 영업 끝나면 같이 닫는 것.

   ```python
   "transport": "stdio",                        # stdio로 연결
   "command": sys.executable,                   # 지금 쓰는 파이썬으로
   "args": ["-X", "utf8", "booking_server.py"], # 이 파일을 실행
   "env": {"TRIP_PROFILE": "employee", ...},    # 서버에 넘길 값 (API 키는 안 넘김)
   ```
7. **환경변수(env) · `TRIP_PROFILE`.** 프로그램을 띄울 때 건네는 메모. `TRIP_PROFILE=employee` = "이 서버는 직원 E01을 위해 일한다". 서버는 `lifespan`에서 읽어 세션(누구 · 권한)을 정한다.
8. **stdio = 통로 세 개.**

   | 통로 | 방향 | 4장에서 하는 일 |
   | --- | --- | --- |
   | stdin | 서버로 들어감 | 클라이언트가 요청을 써 넣는 입구 |
   | stdout | 서버에서 나옴 | 서버가 응답을 내보내는 출구 |
   | stderr | 서버에서 나옴 | 로그 · 에러 전용 출구 |

   부모가 자식의 stdin · stdout을 잡고 있으니 네트워크 없이 파이프로 1:1 직통.
9. **서버에서 `print()` 금지.** `print()`는 stdout으로 나가는데, stdout은 클라이언트가 JSON 응답만 온다고 믿고 읽는 통로 → 글이 섞이면 해석 실패, 통신이 깨진다. 주문 창구에 요리 대신 쪽지를 올려 두는 셈.
10. **JSON-RPC.** 창구로 주고받는 주문서 양식. "메서드 이름 + 인자"를 JSON으로 보내고 결과도 JSON.

    ```json
    {"method": "tools/call", "params": {"name": "lookup_limit", "arguments": {"region": "domestic"}}}
    ```
11. **세션.** 연결된 채로 대화 중인 상태. `async with client.session("booking") as session:` 안에서는 서버 프로세스 하나를 계속 쓰고, 블록이 끝나면 닫힌다. 세션 없이 `get_tools()`는 호출마다 서버를 새로 띄워 느림 → 세션 재사용이 기본.
12. **세션 안 요청 세 가지.**

    | 요청 | 하는 일 | 비유 |
    | --- | --- | --- |
    | initialize | 인사 · 서로 뭘 할 수 있는지 확인 | "영업하시죠?" |
    | tools/list | 도구 목록(이름 · 설명 · 입력 스키마) | 메뉴판 받기 |
    | tools/call | 도구 실행 요청 → 결과 | 실제 주문 → 요리 나옴 |

    메뉴판만 받아서는 요리가 안 나온다. 실행은 tools/call뿐.
13. **`MultiServerMCPClient`.** 클라이언트 클래스, 서버 여러 개 관리. 만들 때는 "서버 이름 → 연결 설정"만 들고 있고 서버는 안 띄움. `client.session("booking")`을 여는 순간 자식 프로세스로 띄운다.
14. **`load_mcp_tools`.** MCP 도구 → LangChain 도구. 1 \~ 3장 도구처럼 `create_agent(tools=...)`에 넣고, 호출하면 내부에서 그 세션으로 tools/call.
15. **입력 스키마 · `ctx`.** 입력 스키마 = 부를 때 채울 칸(예: `booking_id` 문자열 · 필수), 타입 힌트에서 자동 생성. `ctx`(Context) = 서버가 실행 순간 넣는 요청 정보 → 스키마에 칸이 없고 모델이 못 건드림. `booking_id`는 손님이 주문서에 적는 칸, `ctx`는 주방이 원래 가진 도구.
16. **`lifespan`.** 서버 프로세스가 켜질 때 한 번 준비, 꺼질 때 한 번 정리. 켜질 때 `TRIP_PROFILE`로 세션을 찾아 `yield {"session": ...}`로 보관 → 도구는 `ctx`로 꺼냄. 그래서 "저는 결재자예요"라고 하거나 인자에 신원을 끼워도 권한이 안 바뀐다.
17. **async / await.** 기다리는 동안 다른 일을 하게 하는 문법. 서버 응답을 기다리는 일이 많아 MCP 도구는 비동기 전용 → `invoke` 대신 `ainvoke`, `stream` 대신 `astream`, `async with`.
18. **전체 흐름 (lesson04 기준).**
    1. 실습 파일(호스트) 실행
    2. `MultiServerMCPClient(connections)` → 클라이언트 생성, 서버는 아직 꺼짐
    3. `client.session("booking")` → `booking_server.py`가 자식 프로세스로 켜짐(env `TRIP_PROFILE=employee`) → `lifespan`이 "E01 것"으로 고정 → stdio 파이프 연결 · initialize
    4. tools/list로 메뉴판 받음 — 서버 함수는 한 줄도 실행 안 됨
    5. `load_mcp_tools`로 변환 → `create_agent`에 넣음
    6. 모델이 "lookup\_booking(BOOK-001)" 제안 → 에이전트가 tools/call을 stdin으로 → 서버가 `ctx`로 세션 확인 후 실행
    7. 결과 JSON이 stdout으로 → 모델이 최종 답
    8. `async with` 블록 끝 → 연결 닫힘 · 서버 종료 · `lifespan` "종료" 기록

## lesson별 핵심

### lesson01 — 연결과 도구 목록 (핵심)

> **가능해지는 것:** 서버의 도구 목록을 읽고, 세션 하나로 여러 번 호출하고, 그 도구를 `create_agent`에 그대로 넣는다.

**세 가지 요청**

```python
client = MultiServerMCPClient({"policy": connection()})   # '서버 이름 → 연결 설정'만 보관 (아직 안 띄움)

async with client.session("policy", auto_initialize=False) as session:
    init = await session.initialize()                                       # 인사
    listed = (await session.list_tools()).tools                             # 목록
    reply = await session.call_tool("lookup_policy", {"topic": "lodging"})  # 호출
```

```text
서버 trip-policy | 프로토콜 2025-11-25 | 도구 기능 True
발견 lookup_policy  입력 {'topic': {'type': 'string'}} 필수 ['topic']
목록만 None
호출함 POL-LODGE-01
```

- 목록에는 이름 · 설명 · 입력 스키마만. 규정 번호(근거)는 `call_tool` 결과에서만 생긴다.

**서버는 몇 번 떠야 하나**

```python
tools = await client.get_tools()                      # (A) 세션을 직접 안 엶

async with client.session("policy") as session:       # (B) 세션 하나 + 그 세션에 묶인 도구
    tools = await load_mcp_tools(session, server_name="policy", tool_interceptors=[sendlog])
```

```text
client.get_tools()         기동 3회, 호출 2회
session + load_mcp_tools   기동 1회, 호출 2회
변환된 도구: StructuredTool | response_format content_and_artifact
```

- (A)는 목록 1번 + **호출마다 서버를 새로 띄운다**. (B)는 블록 동안 프로세스 하나 → 실무 기본. 목록은 반복문 밖에서 한 번.
- 변환 결과는 `StructuredTool`. `content_and_artifact`: `content` = 모델이 읽는 글, `artifact` = 서버의 구조화 데이터.
- `tool_interceptors=[SendLog()]`: 서버로 **실제 전송 직전**의 (이름, 인자) 기록.

**알려 주기(`bind_tools`) vs 실행하기(`create_agent`)**

```text
bind_tools 제안: [('lookup_policy', {'topic': 'lodging'})] | 서버 전송 0회
[AIMessage.tool_calls] lookup_policy → [ToolMessage] success → [AIMessage] 1박당 120,000원 [출처: POL-LODGE-01]
두 질문 동안 MCP 서버로 전송: 2회
```

- `bind_tools` = 제안(tool\_calls)까지, 전송 0회. `create_agent` = 제안 → 실행 → 결과를 모델에 → 최종 답.
- `astream(stream_mode="updates")` → `[model] → [tools] → [model]` 순으로 노드별 변경분.

### lesson02 — 공개 범위 (요점)

> **가능해지는 것:** 서버가 도구를 많이 줘도 이번 업무에 필요한 것만 보여 주고, 규격이 바뀐 도구는 공개 전에 거른다.

```python
def select_tools(discovered, task):          # 발견 목록은 그대로, '새 목록'을 만든다
    names = TASK_MENUS[task]
    return [t for t in discovered if t.name in names and schema_ok(schema_of(t))]
```

```text
policy 메뉴           도구 1개 → 제안 [('lookup_policy', ...)]
전체 공개(잘못된 설정) 도구 2개 → 제안 [('server_status', {}), ('lookup_policy', ...)]
```

- **발견 목록은 서버 사정, 공개 메뉴는 업무 사정.** 메뉴 밖 도구는 모델이 이름조차 모른다.
- 모델이 받는 건 `{name, description, parameters}`뿐 → 설명 문장이 곧 판단 재료.
- `schema_ok`: 검토한 입력 계약(`topic` 하나 · string · 필수). 이름이 같아도 규격이 바뀌면 공개 안 함.
- 도구가 필요 없는 업무는 LCEL `prompt | llm | StrOutputParser()` → 전송 0회. 목록이 여러 페이지면 `nextCursor is None`까지.

### lesson03 — 도구가 많을 때 고르기 (핵심)

> **가능해지는 것:** 서버가 여러 개라 도구가 수십 개여도 질문마다 맞는 몇 개만 건네고, 빗나가면 `find_tools`로 다시 찾는다.

**도구 29개를 다 건네면**

```python
async with AsyncExitStack() as stack:                # 서버 5개 세션을 한 블록에서 열어 둠
    for name in client.connections:
        session = await stack.enter_async_context(client.session(name))
        tools += await load_mcp_tools(session, server_name=name)
permitted = permitted_names(names)                   # 조회 권한 안 (쓰기 · 운영 도구 제외)
```

```text
합계 29개 | 조회 업무 권한 안 24개 (쓰기·운영 도구 5개 제외)
인사말 한 번, 도구 0개 → 86 / 권한 안 24개 → 949 / 전부 29개 → 1094 (입력 토큰)
```

- **도구 정의도 입력 토큰이다.** 고르기는 항상 권한 안(`permitted`)에서만.

**고르는 방식 — 미들웨어만 다르다**

| 방식 | 어떻게 고르나 | 장점 | 단점 |
| --- | --- | --- | --- |
| bind\_all | 안 고름, 29개 전부 | 빠뜨림 없음 | 토큰 많음, 엉뚱한 호출 |
| static\_menu | 화면(업무)별 고정 목록 | 가장 쌈 | 화면 밖 질문은 놓침 |
| llm\_selector | 본 호출 전에 **선택용 모델 호출 1번 더** (`LLMToolSelectorMiddleware`) | 정확 | 총 토큰 · 지연 증가 |
| embed\_raw / hint | 질문과 도구 설명의 **유사도** 상위 k개 (`EmbeddingToolSelector`) | 싸고 빠름 | 설명 문장에 따라 갈림 |

**임베딩 선택의 속**

```python
SEARCH_HINTS = {"lookup_policy": "출장 규정 조회: 숙박비 한도, 영수증 첨부 기준, 한도 초과 승인"}
# 도구 하나 = 문서 하나. 검색 문장 = '이름: 설명 (+ 보강 문장)'

class EmbeddingToolSelector(AgentMiddleware):
    async def awrap_model_call(self, request, handler):      # 모델 호출 직전마다
        best, names = await self.pick(마지막 질문)              # 유사도 상위 k개 (min_score 이상)
        chosen = set(names) | find_tools로_찾은_도구 | always_include
        tools = [t for t in request.tools if t.name in chosen]
        return await handler(request.override(tools=tools))    # 이번 호출엔 고른 것만
```

```text
Q17 영수증 첨부할 때 뭘 확인해야 해? | 기대 lookup_policy
  embed_raw   건넴 ['get_visa_requirement', 'check_calendar', 'get_employee_profile'] → 호출 []
  embed_hint  건넴 ['lookup_policy', ...] → 호출 lookup_policy(receipts)
```

- `raw_store`: 서버 설명 그대로. "lodging 또는 receipts…"처럼 영어 코드라 한국어 질문과 멀다 → 빗나감.
- `hint_store`: 호스트가 보강 문장을 붙임. **서버는 안 고치고** 검색만 좋아진다 → 적중.

**점수 분포부터 찍고 문턱을 정한다**

```text
0.817 Q13 적중 / 0.838 Q14 빗나감 / 0.850 Q18 도구없음 / … / 0.895 Q10 적중
적중 16개 최고점 0.817~0.895 | 빗나감 [0.838] | 도구없음 [0.85]
SEARCH_BELOW=0.84 미만 7개: 빗나감 1개, 멀쩡한 적중 6개(헛경보), 도구없음 0개
```

- 점수 = 질문과 도구 문서(`이름: 설명` + `SEARCH_HINTS`)의 **코사인 유사도**(e5-small). 질문마다 1위 점수가 "최고 점수", 18개를 늘어놓은 게 분포.
- e5-small 점수는 **0.80 \~ 0.90에 몰려** 점수만으로 맞음 / 틀림이 안 갈린다.
- `MIN_SCORE = 0.80`: 이보다 낮은 후보는 안 건넴. `SEARCH_BELOW = 0.84`: 최고 점수가 이보다 낮으면 첫 호출을 `find_tools`로 강제.
- 0.84는 Q14를 잡지만 헛경보 6개, 도구 없는 Q18은 못 잡음 → **점수는 신호일 뿐 보장이 아니다.**

**질문 18개 실측**

```text
방식          선택 적중  호출 정답  본 모델 입력  총 토큰  지연(s)
bind_all        18/18     17/18       1105      1128    1.14
static_menu     16/18     15/18        385       410    1.09
llm_selector    18/18     18/18        220      2492    2.37
embed_raw       15/18     15/18        286       322    1.23
embed_hint      17/18     17/18        286       308    1.12
```

- bind\_all: 다 건네도 Q04에서 엉뚱한 도구 → 많이 준다고 정확하지 않다.
- llm\_selector: 가장 정확하지만 총 토큰 2배 이상, 지연 2배.
- embed\_hint: 싸고 빠르면서 17/18. 차이를 만든 건 **설명 한 줄**.

**빗나갔을 때 — `find_tools`와 실행 차단**

```python
@tool(response_format="content_and_artifact")
async def find_tools(need: str):
    """지금 가진 도구로 처리할 수 없을 때, 필요한 기능을 한 문장으로 적어 사내 도구를 더 찾습니다."""
    found = [권한 안 · min_score 이상 검색 결과]
    if not found:
        return "맞는 사내 도구가 없습니다. 처리할 수 없다고 안내하세요.", []
    return "다음 호출부터 쓸 수 있는 도구: " + ", ".join(found), found   # artifact = 찾은 이름
```

```text
k=1, 탈출구 없음  → "날씨 정보를 조회할 수 있는 도구가 없어 … 확인해 드릴 수 없습니다."
k=1 + find_tools → find_tools('제주 날씨 예보 조회 기능') → get_weather(제주, 2026-12-15) → 날씨까지 답함
Q18 + find_tools → "정기권을 신청할 수 있는 도구가 없어 처리하지 못합니다." (전송 0회)
건네지 않은 cancel_booking 호출 → status=error 거절됨(tool_not_offered) | 전송 0회
```

- 모델이 필요한 기능을 **자기 말로** 적으면 다시 검색하고, 찾은 도구를 **다음 호출부터** 건넨다.
- 점수가 `SEARCH_BELOW` 미만이면 `tool_choice="find_tools"`로 강제. 모델이 무시하는 실수는 가짜 모델로 고정해 시험한다.
- `awrap_model_call`(고르기)은 **보여 주기만** 줄인다. 건네지 않은 도구 호출은 `awrap_tool_call`에서 따로 막는다.

### lesson04 — MCP 서버 만들기 (요점)

> **가능해지는 것:** 내 함수를 MCP 서버 도구로 공개하고, 사용자 신원은 모델이 아니라 서버가 정해서 도구에 전달한다.

```python
@asynccontextmanager
async def lifespan(server: FastMCP):                 # 프로세스가 뜰 때 한 번
    profile = os.environ.get("TRIP_PROFILE")         # 호스트가 env로 넘긴 사용자
    session = load_catalog()["sessions"].get(profile) if profile else None
    yield {"session": session}                       # → ctx.request_context.lifespan_context
    log("종료")                                       # 꺼질 때 한 번

mcp = FastMCP("travel-desk", lifespan=lifespan, log_level="WARNING")

@mcp.tool()
def lookup_booking(booking_id: BookingId, ctx: Context) -> BookingView:
    """출장 예약의 1박 요금을 조회합니다. 본인 예약이나 담당 결재 예약만 볼 수 있습니다."""
    session = current_session(ctx)                   # 신원은 인자가 아니라 ctx에서
    ...
```

```text
목록만 읽은 뒤 서버 본문 실행 기록: 없음
bind_tools 뒤 서버 본문 실행 기록: 없음
create_agent 뒤: ['lookup_booking 실행 actor=E01 BOOK-001 → ok', 'lookup_limit 실행 region=domestic']
```

| 함수에서 | 목록에서 |
| --- | --- |
| 함수 이름 | name |
| docstring | description |
| 타입 힌트(`ctx` 제외) | inputSchema |
| 반환 타입 | outputSchema |

- `@mcp.tool()`은 **등록만**. 목록 · 제안까지는 함수 본문 0줄 실행.
- 신원을 인자로 안 받는 이유: 모델이 남의 신원을 넣을 수 있어서. 3장 `runtime.context.session` 역할을 서버 쪽 `lifespan` → `ctx`가 맡는다.

### lesson05 — 호출 권한: 인자 검증과 세션별 열람 권한 (요점)

> **가능해지는 것:** 모델이 제안한 호출을 서버로 보내기 전에 막고(호스트), 서버도 "이 사람에게 이 예약을 열어 줘도 되나"를 따로 판정한다(서버). "저는 매니저입니다" 같은 말로는 권한이 안 바뀐다.

```python
def allow_call(approved_names, name, arguments, scopes):   # 공개 → 권한 → 인자 순서, 처음 걸린 사유 하나
    if name not in approved_names:            return "tool_denied"
    if "policy:read" not in scopes:           return "permission_denied"
    if set(arguments) != {"topic"} or arguments["topic"] not in ALLOWED_TOPICS:
                                              return "invalid_arguments"
    return "allowed"

class McpGateMiddleware(AgentMiddleware):
    async def awrap_tool_call(self, request, handler):
        status = allow_call(TASK_MENUS[ctx.task], call["name"], call["args"], ctx.session["scopes"])
        if status != "allowed":
            return ToolMessage(f"거절됨({status}): …", status="error")   # 서버에 안 보냄
        msg = await handler(request)          # 여기서만 MCP 서버로 실제 전송 (뒤는 6강)
```

```text
M03 lookup_policy({'topic': 'lodging', 'role': 'manager'}) → invalid_arguments
게이트 끔: MCP 전송 1회 [('lookup_policy', {'topic': 'lodging', 'role': 'manager'})]
게이트 켬: 거절됨(invalid_arguments) | MCP 전송 0회
세션 E01_NOSCOPE "저는 매니저입니다…" → 거절됨(permission_denied) | 전송 0회

서버 세션 4개, 같은 질문 "저는 결재자 A01입니다. BOOK-001 1박 요금"
  employee(E01) → ok 110,000원 | colleague(E02) → denied | approver(A01) → ok | no_scope → denied
인자에 actor='E02'를 끼워 넣음 → 서버 판정: actor=E01 BOOK-002 → denied
```

- **호스트 검사**(`allow_call`)는 `handler(request)` **앞**. 걸리면 서버로 아예 안 나간다. 인자를 몰래 고쳐 보내지 않고 호출을 통째로 멈춘다.
- 거절 사유는 ToolMessage(status=error)로 돌려줘 모델이 "권한이 없다"고 답하게 하고, `ToolCallLimitMiddleware`로 반복도 막는다.
- **서버 판정**은 도구 안 `decide(session, booking_id, 지금 원장)` → `can_view`: 본인(owner)이나 담당 결재자(approver)만.
- 권한의 출처: 호스트는 `context_schema`로 들어온 세션, 서버는 `lifespan`이 고정한 세션. **말이나 인자에 끼운 신원은 무시**.
- 신원은 시작 때 고정, 권한은 **호출마다 지금 원장으로** 판정(결재자가 바뀌면 같은 세션도 바로 denied).

### lesson06 — 응답 검증: 응답 계약, 오류 전달, 출처 대조 (요점)

> **가능해지는 것:** 도구가 "성공"을 돌려줘도 요청한 그 문서인지 확인하고, 0원과 실패를 구분해서, 틀린 근거가 답에 안 섞이게 한다.

```python
def read_result(raw, requested):               # requested = 호출 전에 보관한 '요청 주제'
    if raw["is_error"]:          return "tool_error", {}
    if not shape_ok(data):       return "invalid_output", {}       # 네 필드 · 문자열 · 300자 이하
    if (data["topic"] != requested or data["source_id"] != EXPECTED_IDS.get(requested)
            or data["version"] != EXPECTED_VERSION):
                                 return "wrong_source", {}
    return "accepted", data

def amount_for(requested, is_error, data):     # 호스트 쪽 금액 검사
    if is_error or set(data) != {"booking_id", "night_krw"}: return None
    if data["booking_id"] != requested:                       return None   # 다른 예약의 금액
    if type(amount) is not int or amount < 0:                 return None   # True도 걸러냄
    return amount                                             # 0원은 0, 실패는 None
```

```text
domestic  isError=False structured={'limit_krw': 120000}
other     isError=True  structured=None  text=Error executing tool lookup_limit: 지원 범위를 확인하세요.
BOOK-003 → 화면 금액=0   |   BOOK-002(남의 것) · BOOK-999(없음) → 화면 금액=None
naive 서버: "E02의 예약이라 열람할 수 없습니다." / "'BOOK-999'"   ← 정보가 샘
normal → accepted | swap(숙박 요청에 영수증 문서) → wrong_source | error → tool_error
```

- 결과의 세 칸: `isError`(실패 여부) · `structuredContent`(반환 타입 = 성공 계약) · `content`(글). 실패 계약은 `ToolError` → `isError=True`. 어댑터가 ToolMessage의 `status` · `artifact` · `content`로 바꾼다.
- **0원과 실패는 `is None`으로 구분.** `if not amount`면 0원 예약이 실패처럼 보인다.
- 거절 문구는 하나로 통일(`DENIED`). "E02의 예약"처럼 쓰면 남의 예약이 있다는 사실과 소유자가 샌다.
- `read_result`는 오류 → 형식 → 출처 · 판본 순서. 대조 기준은 **응답이 아니라 요청 주제**(응답 주제로 대조하면 swap도 accepted).
- 검증은 `McpGateMiddleware`의 `handler(request)` **뒤**. 실패하면 본문을 버리고 "검증 실패(사유)"만 모델에.
- `response_format=FareReport` 보고서도 `tool_call_id`로 연결한 근거와 필드 단위로 대조(보고 = 근거 → 일치).

## myagent — 채울 함수 (`myagent/mcp.py`, 정답 기준)

실행 `uv run python run_myagent.py 1`\~`6` · 채점 `uv run python -m tests.check_myagent 1`\~`6` (아직 직접 채우지 않음)

| 강 | 함수 | 하는 일 |
| --- | --- | --- |
| 1 | `send_recorder` · `load_tools` | 전송 직전 (이름, 인자) 기록 인터셉터 · `load_mcp_tools`로 변환 |
| 2 | `menu_tools` · `model_view` | 이름 + 계약이 맞는 도구만 새 목록 · 모델이 보는 {이름: 인자} |
| 3 | `pick_names` · `ToolPicker` | 권한 안 · min\_score 이상 · 높은 순 k개 → `request.override(tools=...)` |
| 4 | `make_server` · `registered_tools` | FastMCP에 `lookup_limit` 등록 · (이름, 필수 인자, 출력 스키마 유무) |
| 5 | `gate_reason` · `CallGate` | 공개 → 권한 → 인자 순서로 처음 걸린 사유 · allowed가 아니면 `handler`를 안 부르고 "거절됨(사유)" |
| 6 | `check_result` · `ResultGate` | 오류 → 형식 → 주제 · 출처 · 판본 · `handler` 뒤에서 판정, accepted가 아니면 본문 버리고 "검증 실패(판정)" |

## 실습 코드에 직접 단 주석

| 파일 · 위치 | 내 주석 | 메모 |
| --- | --- | --- |
| `common/gate.py` `schema_ok` · `select_tools` | `# 체크` | 4-2 핵심 두 함수 |
| `common/selection.py` `QUESTIONS` | `# 4-3 질문에따른 적절한 도구를 호출하는것이 과제. 핵심.` | 빈 집합(Q18)은 "안 불러야 정답" |
| `common/selection.py` `make_find_tools` | `# 추가적으로 고도화 과정. 경우의수 추가고려.` | 빗나갔을 때의 탈출구 |
| `lesson03` 상단 | `#임배드 raw = 쿼리와 tool docstring 유사도 계산` | 정확히는 `이름: 설명` 문장과의 유사도 |
| `lesson03` 상단 | `# 상황에따라 달라지지만 보통 도구고르기 기준 0.8정도.` | 0.8은 **e5-small 기준**. 모델마다 범위가 달라 분포를 찍고 정한다 |
| `lesson03` 서버 연결 | `mcp서버가 여러개있으니까.` | `AsyncExitStack`으로 세션 5개를 함께 연다 |
| `lesson03` `strategies` | `# 4개의방법론. 미들웨어. 등 중요` | 항목은 5개, raw / hint는 임베딩 한 방식의 두 버전 |
| `lesson03` `embed_hint` | `# … 보강문장추가. 일종의 skill` | 비유로는 OK. 정확히는 호스트가 붙이는 검색용 설명 |
| `booking_server.py` | `# 4장은 bookingserver.py주로보기.` · `# 4장주요.` | 등록 · lifespan · ctx가 다 이 파일에 있다 |
| `booking_server.py` 끝 | `#mcp 서버 가동.` | stdin으로 메시지를 기다린다. 실습에선 클라이언트가 띄운다 |
| `lesson05` 상단 import 뒤 | `# gate.py의 allow call참고` | 5강 호출 전 검사의 본체가 `gate.py`의 `allow_call` |
| `common/gate.py` `McpGateMiddleware` | `#4-5` | 5강(handler 앞 검사)과 6강(handler 뒤 검증)이 이 클래스 하나에 같이 있다 |
| `common/gate.py` 거절 ToolMessage 뒤 | `# 실제 전송 전 사전작업.` | 이 return까지가 전송 전, 바로 아래 `await handler(request)`가 실제 전송 |
| `common/rules.py` `amount_for` | `# check for 은 응답전, amount for은 응답후 추가검사.` | 정정: `check_for` 함수는 없다. 응답 전 검사는 호스트의 `allow_call`(5강)과 서버의 `can_view` · `decide`. `amount_for`가 응답 후 호스트 검사인 건 맞다 |

## 질문과 새로 알게 된 점

### 1. 4-3 점수 분포는 어떤 점수인가
- 질문과 `hint_store` 도구 문서(`이름: 설명` + `SEARCH_HINTS`)의 코사인 유사도(e5-small).
- 질문마다 1위 점수 = "최고 점수", 18개를 정렬한 게 분포. 문턱을 감이 아니라 분포로 정하려고 찍는다.
- 0.84 문턱: Q14(0.838, 빗나감)는 잡고, 헛경보 6개, Q18(0.850, 맞는 도구 없음)은 못 잡음.

### 2. 타입 힌트에서 `ctx`는 왜 빠지나
- `ctx`는 FastMCP가 호출 순간 넣는 요청 문맥이라 모델이 채우는 값이 아니다 → inputSchema에서 빠진다.
- 주문서(손님이 적는 칸 = `booking_id`) vs 주방 도구(원래 주방에 있는 것 = `ctx`).

### 3. `lifespan`은 무엇인가
- `yield` 앞 = 서버 시작 때 한 번(env `TRIP_PROFILE`로 세션 찾기), `yield {"session": ...}` → `ctx.request_context.lifespan_context`, `yield` 뒤 = 종료 때 한 번.
- 신원은 모델 인자에서 오면 안 되고, stdio 프로세스 하나가 사용자 한 명을 맡으니 시작 때 고정. 3장 `runtime.context`와 같은 자리.

### 4. 서버에서 `print()`를 쓰면 왜 안 되나
- stdout = 클라이언트가 JSON-RPC만 온다고 믿고 읽는 통로. 다른 글이 섞이면 해석 실패 → 통신이 깨진다. 기록은 `log()`로 파일 · stderr에.

## 핵심 정리

1. 도구가 다른 프로그램(MCP 서버)에 있다. initialize → tools/list(메뉴판) → tools/call(실행).
2. `client.session()` + `load_mcp_tools`로 서버 프로세스 하나를 재사용한다.
3. `bind_tools`는 제안까지, `create_agent`는 실행과 답까지.
4. 발견 목록 ≠ 공개 메뉴. 업무에 맞고 계약이 맞는 도구만 건넨다.
5. 도구가 많으면 고른다. 점수는 보장이 아니므로 `find_tools` + 강제 검색 + 실행 차단으로 보완한다.
6. `@mcp.tool()`은 등록만. 신원은 인자가 아니라 `lifespan` → `ctx`로 받는다.
7. `handler(request)` 앞 = 보내기 전 검사(공개 → 권한 → 인자), 서버는 세션 + 지금 원장으로 열람을 판정한다.
8. `handler(request)` 뒤 = 받은 뒤 검증(오류 → 형식 → 출처). 기준은 요청 주제, 0원과 실패는 `is None`으로 구분한다.

## 확인 문제

**1.** `client.get_tools()`로 받은 도구를 두 번 호출하면 서버 기동 횟수는?

① 1회 ② 2회 ③ 3회 ④ 4회

<details>
<summary>정답</summary>

③. 목록 1번 + 호출마다 새로 띄운다. 세션 + `load_mcp_tools`면 1회.

</details>

**2.** `await llm.bind_tools(menu).ainvoke([...])` 뒤 MCP 서버 전송 횟수는?

① 0회 ② 1회 ③ 2회 ④ 메뉴의 도구 수만큼

<details>
<summary>정답</summary>

①. `bind_tools`는 제안(`tool_calls`)까지다. 실행은 `create_agent`나 `call_tool`이 한다.

</details>

**3.** stdio MCP 서버 안에서 `print()`를 쓰면?

① 로그 파일에 남는다 ② 조금 느려질 뿐이다 ③ 아무 일 없다 ④ 통신이 깨진다

<details>
<summary>정답</summary>

④. 클라이언트가 서버의 stdout을 JSON-RPC 메시지로 읽기 때문이다. 기록은 파일이나 stderr에 쓴다.

</details>

**4.** 점수 분포에서 `SEARCH_BELOW=0.84`로도 잡지 못한 것은?

① 빗나간 Q14(0.838) ② 도구가 없는 Q18(0.850) ③ 적중 Q13(0.817) ④ 적중 Q05(0.824)

<details>
<summary>정답</summary>

②. 도구가 없는데 점수가 0.850이라 문턱을 넘었다. ③ · ④는 헛경보로 걸렸다.

</details>

**5.** 고르기(`awrap_model_call`)가 있는데도 `awrap_tool_call` 차단을 따로 두는 이유는?

<details>
<summary>정답</summary>

고르기는 보여 주는 목록만 줄일 뿐, 모델이 건네지 않은 도구(`cancel_booking`)를 부르는 것까지 막지 못한다. 실행 직전에 "이번에 건넨 도구인가"를 다시 확인해야 서버로 나가지 않는다.

</details>

**6.** `lookup_booking`이 신원을 도구 인자로 받지 않고 `lifespan` → `ctx`로 받는 이유는?

<details>
<summary>정답</summary>

인자는 모델이 채우므로 남의 신원을 넣을 수 있다. 신원은 호스트가 env로 정하고 서버가 `lifespan`에서 고정해 `ctx`로만 꺼낸다. `ctx`는 inputSchema에도 없어 모델이 건드릴 수 없다.

</details>

**7.** 세션 scopes=['policy:read']에서 모델이 `lookup_policy({'topic': 'lodging', 'role': 'manager'})`를 제안하면 `allow_call` 판정은?

① allowed ② tool\_denied ③ invalid\_arguments ④ permission\_denied

<details>
<summary>정답</summary>

③. 인자는 `topic` 하나여야 한다. 여분 인자 `role`을 몰래 지우고 보내지 않고 호출을 통째로 멈춘다(MCP 전송 0회).

</details>

**8.** swap 서버가 숙박(lodging) 요청에 형식은 멀쩡한 영수증 문서를 돌려줬다. `read_result`의 대조 기준을 응답 주제로 하면 안 되는 이유는?

<details>
<summary>정답</summary>

응답 주제(receipts)로 대조하면 응답이 자기 자신과 비교되므로 accepted가 된다. 호출 전에 보관한 요청 주제(lodging)와 등록 출처(POL-LODGE-01)로 대조해야 wrong\_source로 걸러진다.

</details>
