# AI Agent

> AI Agent 과정 기록. RAG · Context Engineering이 "무엇을 넣을까"였다면, AI Agent는 **"모델이 도구를 고르게 두되, 실행 · 권한 · 근거 · 종료는 코드가 쥐는 것"**이다.
> 같은 출장 숙박 예제(규정 1박 한도 120,000원 · 예약 BOOK-001 / BOOK-002 · 로그인 세션 E01 · E02 · A01 · VISITOR)를 1 \~ 8장 내내 쓴다(6장은 신청 R1 · R2 · R3 · Q17 · TRIP-7 · 결재자 A01, 7장은 세션 E01 · E02 · A01 · E03과 업무 화면 booking · policy · share, 8장은 시험 문제 C01 \~ C24와 인계 요청 TRIP-17).
> 강마다 `myagent/`의 빈 함수를 직접 채우고 `tests.check_myagent N`으로 채점한다.

## 큰 흐름

```text
1장 AI Agent 개요와 동작 구조
  lesson00  왜 에이전트    모델 혼자 2/6 → 도구 가진 에이전트 6/6, 대신 호출 · 토큰 증가
  lesson01  기록과 근거    bind_tools = 제안만 · create_agent = 제안 → 실행 → 재호출, 근거 = 성공한 ToolMessage의 source
  lesson02  구성 요소      context_schema로 신원, 권한은 도구 안, thread_id로 대화 이어 가기
  lesson03  루프와 종료    상한 세 가지 → 왜 멈췄는지 분류(completed · needs_evidence · 상한)
  lesson04  구조 비교      LLM · Chain · RAG · Agent → 자료를 누가 가져오는지로 고른다
  myagent   cited_sources → build_agent · ask → loop_limits · stop_reason → answer_chain
      ↓  "도구 하나를 어떻게 안전하게 부르게 하나?"
2장 Tool Calling 기본 구조
  lesson01  인자 모양      @tool(args_schema) · extra="forbid" · runtime은 모델 스키마에서 빠짐 → 도착 0
  lesson02  권한           scope → 존재 → 관계, 호출마다 현재 원장 → 도착 0
  lesson03  응답 · ID     tool_call_id 짝, 실패에도 오류 ToolMessage, verify_reply → 도착 1
  lesson04  오류 · 재시도  Error(바깥) → Retry(TimeoutError만) → CallLimit(after_model) → 최대 도착 6
  myagent   make_schema · make_tool → access_guard → answer_call · pairing_problems → build_retry · tool_guards
      ↓  "create_agent가 돌리던 루프를 직접 조립하면?"
3장 LangGraph 상태와 실행 제어
  lesson01  리듀서        노드는 바뀐 필드만 반환 · 교체 / operator.add / add_messages · 요청마다 빈 목록
  lesson02  조건부 edge   check 노드가 판정(runtime.context) → after_check는 길 이름만 · allowed만 tools
  lesson03  종료 조건     권한 → 한도(attempts) → 반복(call_key) · 완료는 evidence · recursion_limit은 마지막 방어선
  lesson04  실행 기록     체크포인터 사진으로 첫 차이 찾기 → invoke(None, snapshot.config)로 그 지점부터
  lesson05  요약 · 기억   SummarizationMiddleware 비용 주의 · Store namespace = (prefix, 세션 사번)
  myagent   keep_unique · build_chain → after_check · build_gated_graph → block_reason · limit_check
            → checkpoint_before · rerun_from → summary_middleware · make_memory_tools · read_prefs
      ↓  "도구가 다른 프로그램(서버)에 있으면?"
4장 MCP 연동 — 클라이언트와 서버
  lesson01  연결 · 목록    initialize → tools/list(메뉴판) → tools/call, session + load_mcp_tools = 기동 1회
  lesson02  공개 범위      발견 목록 ≠ 공개 메뉴, TASK_MENUS + schema_ok
  lesson03  도구 고르기    29개 → 질문마다 k개(LLM · 임베딩), 점수 분포로 문턱, find_tools · tool_not_offered
  lesson04  서버 만들기    @mcp.tool()은 등록만, 신원은 lifespan → ctx, 서버에서 print() 금지
  lesson05  호출 권한      handler 앞 allow_call(공개 → 권한 → 인자) + 서버 can_view(지금 원장)
  lesson06  응답 검증      handler 뒤 read_result(오류 → 형식 → 출처), 기준은 요청 주제, 0원 vs None
  myagent   send_recorder · load_tools → menu_tools · model_view → pick_names · ToolPicker
            → make_server · registered_tools → gate_reason · CallGate → check_result · ResultGate
      ↓  "에이전트가 다른 에이전트에게 일을 맡기면?"
5장 멀티에이전트 오케스트레이션
  lesson01  역할별 입력    담당자 = 도구 하나 create_agent, Supervisor는 위임 도구를 받음, args_schema 필드만 새 메시지
  lesson02  라우팅 제어    decide_route 완료 → 필요 → 반복 → 한도, RouteGuard(wrap_tool_call)가 handler를 부를지 정함
  lesson03  보고 검증      ToolStrategy(WorkerReport)는 형식만, verify_report 원자료 → 보고 → 역할 → ID → 금액
  lesson04  구조 비교      UsageMiddleware(wrap_model_call)로 서브에이전트 토큰까지 합산, 체인 < 단일 < Supervisor
  lesson05  A2A (참고)     신원은 헤더 토큰, task completed ≠ 근거, check_envelope 원자료 → actor → task_id → 서명
  myagent   brief_messages · delegate_tool → decide_route · RouteGuard → build_worker · verify_report → UsageLog · tally
      ↓  "돈이 나가는 일 앞에서 사람이 정해야 하면?"
6장 Human-in-the-Loop
  lesson01  승인 문        쓰기 도구만 interrupt_on, when=gate(초과 > · 결재 이력), 멈추면 __interrupt__ · 원장 0행
  lesson02  멈춤과 재개    checkpointer + thread_id(신청 번호) + context, 재개하면 HITL 노드 처음부터(describe 2회)
  lesson03  회신 검사      창구 validate_reply 대기 → 결재자 → 판본 → 형식, edit 대신 reject + 새 판본
  lesson04  한 번만 반영   원장 키 (신청 번호, 판본) ON CONFLICT DO NOTHING, 크래시 뒤 invoke(None) → already_recorded
  myagent   make_gate · approval_middleware → make_form · resume → validate_reply · to_decision → record_once · make_confirm_tool
      ↓  "읽기만 해도 새는 것 · 남겨야 할 것 · 믿으면 안 되는 문서는?"
7장 Agent 보안과 권한 통제
  lesson01  범위 · 권한    TaskToolFilter(선택지) vs ToolGate(not_visible → no_scope → no_access), MCP BookingView · HTTP 401 · 403
  lesson02  민감정보       PIIMiddleware redact · mask · hash · block · apply_to_tool_results, stream tools 원문, public_event 고르기
  lesson03  감사 기록      AuditLog 가장 바깥 gate → read → use, diagnose(seq 빈 곳 먼저), 조회 도달 6/10 · 근거 채택 3/6
  lesson04  문서 신뢰      search_policy raw · marked · facts, accept_document 출처 · 판본 → limit_krw 한 건, 가짜 모델 A~D, HITL + external_recipient
  myagent   check_access · access_gate → public_event · pii_shield → audit_trail · diagnose → accept_document · fact_only
      ↓  "만든 에이전트를 믿고 운영하려면? 늦거나 죽으면?"
8장 Agent 관측, 평가, 안정성 운영
  lesson01  기록          TraceRecorder(BaseCallbackHandler) · 재시도는 콜백에만 · 가장 바깥 run_id = trace_id로 묶기
  lesson02  채점          task 16/24 · tools 24/24 · path 15/24, 경로 검사 = 출처, LLM 심판 = 의미(심판도 시험)
  lesson03  전후 비교     프롬프트만 바꿔 compare, holdout 회귀 0 + 노출 0 → advance, 시험에 없던 질문은 따로
  lesson04  시간 · 재시도  timeout · 첫 시도 · 30ms 이상만 한 번 더, ToolError 바깥 → Retry 안쪽, 병렬은 시간만
  lesson05  재개 · 중복    SqliteSaver(thread_id) + invoke(None), 업무 원장(request_key) INSERT OR IGNORE → 인계 한 행
  lesson06  원인 · 복구    classify 마지막 사건으로 분류, 인계 안 됨 7건 중 장애 3건, 완료는 원장 행, durability sync · async · exit
  myagent   TraceLog · split_traces → run_eval · success_fraction → regressions · ship_gate → retry_guard · DeadlineRetry
            → make_handoff_tool · resume_thread → classify_incident · recovery_point
```

## 장별 한 줄과 중요 개념

| 장 | 한 줄 | 중요 개념 |
| --- | --- | --- |
| [1장](./01-agent-overview-loop-stop/) | 모델은 제안만 한다. 실행 · 근거 · 종료는 코드가 정한다 | **제안 ≠ 실행**, 근거 = 이번 요청 · 성공한 source, 신원은 `context`, 가짜 모델로 실수 고정, `exit_behavior="end"` vs 예외, 구조는 자료를 누가 가져오는지로 |
| [2장](./02-tool-calling-schema-access-retry/) | 도구 하나를 네 관문으로 지키고 도착 횟수로 읽는다 | 스키마 = 설명 + 실행 전 검사, **모델이 정하는 건 인자뿐**, `tool_call_id` 짝, `status`는 전송 안 됨, 재시도는 시간 초과에만, 재호출 × 재시도 = 곱 |
| [3장](./03-langgraph-state-routing-memory/) | 루프를 StateGraph로 조립하고, 판정과 멈춘 이유를 상태에 남긴다 | 리듀서(교체 · `operator.add` · `add_messages`), **새 항목만 반환 · 요청마다 빈 목록**, 판정은 노드 · 이동은 라우터, 한도는 attempts · 완료는 evidence, 체크포인트 · thread\_id · 재실행, 요약 비용, Store는 세션 신원으로 |
| [4장](./04-mcp-client-server/) | 도구가 다른 프로그램(MCP 서버)에 있어도 메뉴 · 검사 · 검증은 호스트가 쥔다 | initialize → tools/list → tools/call, **세션 하나 재사용**, 발견 목록 ≠ 공개 메뉴, 도구 고르기(LLM · 임베딩 · 점수 분포) · `find_tools`, `@mcp.tool()`은 등록만 · 신원은 `lifespan` → `ctx`, `handler` 앞 `allow_call` · 뒤 `read_result`, 0원 vs `None` |
| [5장](./05-multi-agent-orchestration/) | 에이전트가 담당자 에이전트에게 맡겨도 허용 · 권한 · 근거 검증은 코드가 쥔다 | **위임 도구**(서브에이전트를 `@tool`로), `args_schema` 필드만 새 메시지, 입력 제한 ≠ 권한, `decide_route`(판정) · `RouteGuard`(집행) 완료 → 필요 → 반복 → 한도, `verify_report` 원자료부터, `wrap_model_call` vs `wrap_tool_call`, 서브에이전트 비용 합산, 체인 < 단일 < Supervisor |
| [6장](./06-human-in-the-loop/) | 돈이 나가는 일 앞에서 멈추고, 사람의 결정을 검사한 뒤 이어 가고, 한 번만 반영한다 | **언제 멈출지는 코드**(`when=gate` 초과 `>` · 결재 이력), 제안 ≠ 실행(`__interrupt__` · 원장 0행), 재개는 checkpointer + `thread_id` + context · **노드 처음부터**, 미들웨어는 누가 보냈는지 모름 → 창구 대기 → 결재자 → 판본 → 형식, 수정 = reject + 새 판본, 원장 키 (신청 번호, 판본) · `already_recorded` vs `ValueError` |
| [7장](./07-security-access-control/) | 보여 줄 도구 · 실행 허락 · 읽은 연락처 · 남길 기록 · 믿을 문서를 층마다 따로 막는다 | **숨기기 ≠ 막기**(필터 `wrap_model_call` vs Gate `wrap_tool_call`), 거절 코드 `not_visible` · `no_scope` · `no_access` · 도착 0회, 인증은 입구(401 · 403) · 예약별 권한은 도구 안, 모델 입력 · state · stream · 로그는 다른 경로, 로그는 **고르기**, `AuditLog` 바깥 · gate → read → use · 조회 ≠ 근거, **문서는 자료** · 사실만(`facts`) · 가짜 모델로 방어 시험 |
| [8장](./08-observability-evaluation-reliability/) | 기록해서 채점하고, 고친 뒤 나빠진 게 없는지 보고, 늦거나 죽어도 효과는 한 번만 남긴다 | 재시도는 **콜백에만**, `request_id` vs `trace_id` vs `thread_id` vs `request_key`, task · tools · path 따로 · 분모 함께, 심판도 흔들린다, **배포 규칙은 결과 보기 전에**(holdout 회귀 0 + 노출 0) · 회귀 0 ≠ 문제 0, 재시도 = timeout · 첫 시도 · 남은 시간 · 쓰기 도구 제외, **체크포인트 ≠ 업무 원장**, `created` · `already_exists` · `key_conflict`, 인계 안 됨 ≠ 장애, 완료는 원장으로 |

## 오늘의 교훈

1. **모델의 제안은 실행 허가가 아니다.** 도구 실행 · 권한 · 한도는 모델 밖 코드(도구 · 미들웨어)에 둔다.
2. **근거는 성공한 도구 결과뿐이다.** 답이 그럴듯해도 필요한 source가 빠졌으면 `needs_evidence`.
3. **신원은 모델이 못 채우는 자리에.** `runtime`은 스키마에서 빠지고, 서버가 `context`로 넣는다.
4. **실수는 지시문이 아니라 검사로 막는다.** 실제 모델이 안 한 실수는 가짜 모델로 고정해 `assert`로 확인한다.
5. **멈춘 이유를 남긴다.** 상한은 예외 대신 안내 문구로 끝내고(`exit_behavior`), 분류 함수로 읽는다.
6. **미들웨어는 훅 자리부터 본다.** 같은 `wrap_tool_call`끼리만 순서가 의미 있고, `after_model`은 역순으로 이어진다.
7. **판정은 상태에 남긴다.** check 노드가 status · trace를 쓰고 라우터는 길만 고른다. 기록이 있어야 같은 증상의 실패를 구분하고 그 지점부터 다시 돌린다.
8. **누적 필드는 새 것만, 시작은 빈 목록.** 리듀서 설계가 틀리면 모델이 맞아도 근거가 중복되거나 지난 요청 근거로 "완료"가 나온다.
9. **도구가 서버에 있어도 쥐는 쪽은 호스트.** 메뉴(무엇을 보여 줄지) · 보내기 전 검사 · 받은 뒤 검증은 호스트, 신원은 서버가 시작 때 고정한 세션에서만.
10. **점수는 신호일 뿐.** 임베딩 고르기는 분포를 찍고 문턱을 정하되, 빗나갈 때의 탈출구(`find_tools`)와 실행 차단을 같이 둔다.
11. **맡겨도 근거는 원자료뿐.** 담당자 보고 · task 완료 · 모델의 "다 했다"는 근거가 아니다. 이번 조회에서 도구가 발급한 원자료부터 대조한다.
12. **멀티에이전트는 필요할 때만.** 같은 일을 끝내는지 먼저 보고, 팀별 운영 · 자체 판단이 없으면 체인이 가장 싸다. 비용은 서브에이전트까지 모아서 잰다.
13. **사람의 회신도 검사한다.** 미들웨어는 받은 결정을 실행할 뿐 누가 보냈는지 모른다. 대기 → 결재자 → 판본 → 형식을 통과한 회신만 그래프에 보낸다.
14. **재개는 다시 실행이다.** 멈춘 노드가 처음부터 돌고 도구도 다시 돌 수 있다. 부수 효과는 `interrupt` 뒤에, 기록은 업무 키로 한 번만.
15. **숨기기와 막기는 다른 층이다.** 필터는 모델의 선택지를 줄일 뿐이고, 지어낸 호출은 실행 직전 Gate가 서버 신원으로 막는다. 거절 코드가 고칠 곳을 알려 준다.
16. **가린 곳 말고 안 가린 길을 찾는다.** 모델 입력 · state · 스트림 · 로그는 다른 경로다. 로그는 지우지 말고 공개 필드만 고른다.
17. **문서 속 지시는 명령이 아니다.** 출처 · 판본을 확인한 사실만 넘기고, 따르는 가짜 모델로 장치가 막는지 시험한다.
18. **무엇을 셌는지 먼저 말한다.** 같은 조회도 모델 제안 1회 · 서비스 도착 2회 · 대화 응답 1개다. 점수는 분자만이 아니라 분모와 함께 적는다.
19. **심판도 시험한다.** 같은 답인데 LLM 심판의 판정이 바뀐다. 코드로 잴 수 있는 것부터 재고, 심판은 틀린 답을 넣어 보고 다시 돌려 흔들림을 적는다.
20. **이어 하기와 한 번만은 다른 장치다.** 체크포인트는 어디까지 했는지만 안다. 효과를 한 번만 남기는 건 업무 키다.
21. **완료는 문장이 아니라 장부로.** 모델의 "인계 완료"도, 화면의 "보류"도 증거가 아니다. 마지막 사건으로 원인을, 원장 행으로 완료를 본다.

## 앞 과목과 이어지는 부분

| AI Agent | 앞에서 본 것 |
| --- | --- |
| 1장 `context`로 신원 · 권한은 도구 안 | LLMOps 4장 `principal`(서버 인증 결과)로만 판단 · 읽기 전 차단 |
| 1장 근거 = 성공한 source · 2장 답 금액 ⊂ 근거 | RAG 6장 `validate_answer` · `[S1]` 인용, LLMOps 4장 출처 범위 `<=` |
| 1장 `stream` · `CallCounter` 콜백 | LangChain 8장 `stream()` · `BaseCallbackHandler` |
| 1장 lesson04 체인 · `with_structured_output(Route)` | LangChain 3 · 4 · 5장 LCEL · `RunnableParallel` · 구조화 출력 |
| 1장 thread\_id · checkpointer | LangChain 7장 session별 history, CE 2장 단기 메모리 |
| 2장 `extra="forbid"` | LLMOps 4장 pydantic `Answer` 설정, 데이터 엔지니어링 6장 Pydantic 스키마 |
| 2장 재시도는 시간 초과에만 · 백오프 | LLM 실전 10장 오류 분류 · Backoff + Jitter, LangChain 9장 `with_retry` |
| 2장 가짜 시스템 지시 | CE 4장 Prompt Injection, LLMOps 4장 직접 · 간접 주입 |
| 3장 체크포인터 · thread\_id · `SummarizationMiddleware` | LangChain 7장 session별 history, CE 2장 단기 메모리 · 요약 |
| 3장 Store namespace = 세션 사번 | CE 메모리 CRUD(장기 메모리), LLMOps 4장 `principal`로만 판단 |
| 4장 임베딩 도구 고르기 · 점수 분포로 문턱 | RAG 4 · 5장 E5 코사인 · Top-k, RAG 7장 Dense는 상관없는 질문에도 결과를 돌려줌 |
| 4장 거절 문구 통일 · 요청 주제로 출처 대조 | LLMOps 4장 읽기 전 차단 · 출처 범위, RAG 6장 `validate_answer` |
| 5장 위임 메시지를 새로 만들기 · 담당자에게 필요한 필드만 | CE 1장 컨텍스트 종류 · 우선순위, CE 3장 토큰 예산 |
| 5장 체인 · 단일 · Supervisor 비교 | 1장 lesson04 LLM · Chain · RAG · Agent 구조 비교, LangChain LCEL `RunnableParallel` |
| 6장 체크포인터 · thread\_id · `invoke(None, config)` 재실행 | 3장 lesson04 체크포인트 재실행, LangChain 7장 session별 history |
| 6장 원장 키 (신청 번호, 판본) · 멱등 | CE 멱등성(같은 요청 두 번 → 결과 하나), 2장 재호출 × 재시도 = 도착 횟수 |
| 7장 `ToolGate` 서버 세션 판정 · 거절 코드 | LLMOps 4장 `principal`로만 판단 · 읽기 전 차단, 4장 `allow_call` |
| 7장 `accept_document` 출처 · 판본 · 사실 한 건 | RAG 6장 `validate_answer` · 인용, 4장 요청 주제로 출처 대조 |
| 7장 `AuditLog` · `diagnose` · 판정은 함수 | 3장 status · trace를 상태에, 6장 감사 요약(숫자는 코드 · 문장은 모델) |
| 8장 `TraceRecorder` · `trace_id` | LangChain 8장 `BaseCallbackHandler`, LLMOps 1장 Langfuse Trace · observation, 2장 재시도 도착 횟수 |
| 8장 dev / holdout · 회귀 판정 · LLM 심판 | LLMOps 2장 Golden Dataset · BLOCK · REVIEW, RAG 8장 RAGAS |
| 8장 `SqliteSaver` · `invoke(None, config)` · context 다시 넣기 | 6장 2강 재개, 3장 lesson04 체크포인트 재실행 |
| 8장 업무 키 · `already_exists` | 6장 원장 키 (신청 번호, 판본) `already_recorded`, CE 멱등성 |
