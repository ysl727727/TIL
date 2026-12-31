# 📝 전체 학습 기록

> 최신 기록이 위에 옵니다. 목차와 진행 상태는 [README](./README.md), 밀린 실습은 [주말 실습 백로그](./WEEKEND_PRACTICE_BACKLOG.md)에서 확인합니다.
> 하루 단위로 다시 정리한 버전은 [날짜별 TIL](./daily/)에 있습니다.
> 날짜는 당일 기록이나 주말 백로그에 남아 있는 경우에만 적었습니다.

## 2026-12-31 · 클라우드 6장 Kubernetes에서 출장 도우미 배포하기

- 클라우드 6장(6-1 \~ 6-4) 정리 + 그림 5개(강별 흐름 · 노드와 네임스페이스 · 주문서가 앱이 되는 길 · 같은 질문의 두 길 · 교체 뒤 남는 것과 바뀌는 것) → [날짜별 TIL](./daily/261231.md) · [클라우드 목차](./cloud/) · [6장](./cloud/06-kubernetes-eks-deploy/)
- 6-1: 노드(실제 컴퓨터) vs 네임스페이스(여러 노드에 걸친 팀 구역). 수업 전용 `course-kubeconfig`와 별명 `travel-lab`, `auth can-i` 다섯 줄은 yes 3 · no 2가 제자리에 있어야 정상. 시간 초과는 `no`가 아님
- 6-2: Deployment(목표) → ReplicaSet(개수) → Pod(실행). 설정은 ConfigMap의 값과 배포 파일의 참조가 둘 다 필요. `created` = 접수, `1/1` = 준비, 리비전은 답을 확인할 때까지 정상 후보
- 6-3: Service는 라벨이 맞고 준비된 Pod로만 보냄(EndpointSlice의 `ready: true`). `port-forward`는 고른 Pod 하나로 가는 임시 통로. 두 길의 판정은 같고 추적 ID는 다름
- 6-4: 앱 Pod를 지우면 새 UID로 다시 생김. UID가 그대로이고 `RESTARTS`만 늘면 재시작. 새 앱에 다시 질문하고 로그까지 맞아야 업무 복구
- 실습: 팀 공간 연결 → 앱 배포 → 두 길로 질문 → Pod 교체와 새 Pod 확인
- 질문: `KUBECONFIG`를 정하는 줄의 뜻 · 창을 둘로 나누는 이유 · 배포 파일과 `create`의 관계 · Pod의 이름과 IP를 보는 곳 · `Ctrl+C`로 닫히는 범위

## 2026-12-30 · 클라우드 5장 Terraform으로 실습 환경 다시 만들기

- 클라우드 5장(5-1 \~ 5-3, 5-4의 1 · 2절) 정리 + 그림 5개(강별 흐름 · `main.tf` 다섯 덩어리 · 코드와 상태와 AWS 견주기 · 계획 파일의 길 · 삭제 뒤 확인) → [날짜별 TIL](./daily/261230.md) · [클라우드 목차](./cloud/) · [5장](./cloud/05-terraform-plan-apply/)
- 5-1: 콘솔 선택 = 코드 한 줄, `resource`(만들고 관리) vs `data`(조회만), `count` = 남아 있어야 할 대수. 같은 `v2`도 지금 있는 서버에 따라 이름 변경 · 새 생성 · 변경 없음
- 5-2: 상태 = 코드 주소 ↔ 실제 ID(S3, 팀마다 키). `init` → `workspace show` → `validate` → `state list` → `plan -out`. S3의 `.tflock`(동시 작업) ≠ `.terraform.lock.hcl`(공급자 버전), 검토하는 동안은 잠겨 있지 않음
- 5-3: 저장한 계획은 `yes`를 묻지 않으니 승인은 apply 전에. 추가 1건 = 서버 · 루트 볼륨 · 기본 인터페이스 세 개. 이름 변경은 0 · 1 · 0에 같은 ID, `must be replaced`는 멈춤
- 5-4: `phase=cleanup` 계획으로 A 삭제 → 관리 주소 0건 · `terminated` · 볼륨과 인터페이스 `NotFound`를 각각 확인. `available`은 남아 있음, `AccessDenied`는 미확인
- 실습: 팀 연습 서버 A 생성 → 이름 변경 → 삭제를 실행자로 진행
- 질문: 0대로 돌아왔는데 옛 계획을 못 쓰는 이유(`Saved plan is stale`) · `AWS_PROFILE`을 넣는 이유 · `main.tf`의 구성

## 2026-12-29 · 클라우드 4장 배포할 버전과 접근 권한 관리하기 · Python 보강 6주 2회차

- 클라우드 4장(4-1 \~ 4-4) 정리 + 그림 5개(강별 흐름 · 주소 나누기 · tag와 push · 두 출입증 · 세 가지 대조) → [날짜별 TIL](./daily/261229.md) · [클라우드 목차](./cloud/) · [4장](./cloud/04-ecr-image-deploy/)
- 4-1: 첫 슬래시 앞 = 레지스트리, 뒤는 끝까지 저장소 경로, 콜론 뒤 = 태그. 조회 결과 `[]`(0개) ≠ `AccessDenied`(미확인), 후보 태그는 예약이 아니라 올리기 직전에 다시 조회
- 4-2: `docker tag`(PC 안의 이름) → 임시 설정과 인증 도우미 → `docker push --platform linux/amd64` 한 번 → push 출력과 `describe-images`의 다이제스트를 따로 읽어 `MATCH`. 끊기면 다시 보내지 말고 조회부터
- 4-3: 서버는 인스턴스 역할의 임시 인증으로 요청. 내 경로 성공 + 점검용 경로 `BatchGetImage: AccessDenied` = 최소 권한 확인, 태그가 아니라 다이제스트로 pull
- 4-4: `docker run --pull=never` → 이미지 ID 대조 → 응답 `X-Request-ID` = `kant-travel-ecr` 로그 `trace_id`. 이전 컨테이너로 되돌린 것은 복구이지 새 배포 성공이 아님
- Python 보강 6주 2회차: `stoi` · 글자 쌍 세기 · `keepdim=True` · `torch.multinomial` · NLL("가나가" 0.2027, 찍으면 log 어휘 수) · 스무딩 · 원-핫 @ W — day14 기초 2 \~ 응용 2 통과 → [Python 16장](./python-basics/16-bigram-language-model/)
- 질문: 다이제스트가 같은데 `STOP`이 나온 이유(`sha256:`까지가 다이제스트) · 점검용 경로에 넣는 값 · `list(zip(…))` · `probs[out[-1]]`

## 2026-12-24 · 클라우드 3장 출장 도우미를 컨테이너로 실행하기

- 클라우드 3장(3-1 \~ 3-4) 정리 + 그림 5개(강별 흐름 · 손님과 주방 · 레시피와 밀키트 · 두 컴퓨터의 `127.0.0.1` · 멈춤과 복구) → [날짜별 TIL](./daily/261224.md) · [클라우드 목차](./cloud/) · [3장](./cloud/03-docker-image-ec2-run-recovery/)
- 3-1: `docker buildx build --platform linux/amd64 --load -t` → `docker run --rm -d --name -p -e` → `/readyz` 200 → `/ask` 200 두 번. 200(처리했다) ≠ 예약 가능, 요금 120000 = 한도 120000 → `within`. 응답 `x-request-id` = 로그 `trace_id`, C09는 사례 번호라 두 번 다 같음
- 3-2: Dockerfile의 `RUN`은 빌드 때 · `CMD`는 실행 때. 이미지(콜론) vs 컨테이너(하이픈), 모두 `CACHED`여도 이미지 ID는 바뀔 수 있고 켜져 있던 컨테이너는 옛 이미지를 씀. 이미지 지우기 `docker image rm` · `docker image prune`
- 3-3: 원본 ZIP → Base64 → SHA-256 64자리 대조 → 폴더 755 · 파일 644(앱은 10001번 사용자) → 서버에서 다시 빌드 → 같은 요금 · 한도. `127.0.0.1`은 명령을 친 컴퓨터 자신
- 3-4: `docker stop` → HTTP 000 · 종료값 7(28은 시간 초과, 422는 앱의 답) → `docker start` → 같은 컨테이너 ID · 늦어진 시작 시각 · 같은 판정 · 새 추적 ID. 마지막은 서버 직접 중지
- 질문: 이미지가 아니라 ZIP을 보내는 이유 · `CACHED`인데 이미지 ID가 바뀌는 이유 · `docker run`의 이름 충돌 · `--rm`과 `docker start`

## 2026-12-23 · 클라우드 2장 EC2에서 첫 서버 만들고 다시 접속하기

- 클라우드 2장(2-1 \~ 2-4 · 통합 실습) 정리 + 그림 ①\~⑨(윗줄 쉬운 말 · 아랫줄 실제 이름) → [날짜별 TIL](./daily/261223.md) · [클라우드 목차](./cloud/) · [2장](./cloud/02-ec2-launch-connect-restart/)
- 2-1: 서브넷과 보안 그룹은 같은 VPC여야 함께 쓰고, 지정된 자원인지는 ID 전체로 확인. 인바운드 0 · 아웃바운드 TCP 443 1개 → SSM Agent가 먼저 나가 연결하므로 SSH 22번을 열지 않음. 규칙 0개(없다) ≠ 조회 거부(모른다)
- 2-2: 필터 지운 목록 → 없을 때만 한 대. 인스턴스 · 볼륨 · 네트워크 인터페이스 × 태그 5개 = 15칸, 빠지면 생성 거부. `t3a.medium` · gp3 20 GiB 암호화 · 기존 보안 그룹 하나 · IMDSv2. `running`(전원)과 3/3 검사 통과는 따로
- 2-3: 명령은 셸이 있는 컴퓨터에서 실행(같은 `hostname`에 다른 답). 온라인(SSM Agent) → 세션 → `whoami` = `ssm-user`, 조회 경고 ≠ `StartSession` 거부. 세션을 닫아도 서버와 요금은 그대로
- 2-4: 세션 종료 · 중지 · 재부팅 · 종료 비교, `running → stopping → stopped`, 중지돼도 디스크는 연결된 채 남음. 시각 한 줄은 한 번만 쓰고 인스턴스 ID → 볼륨 ID → SHA-256 순서로 대조, 퍼블릭 IPv4 · `boot_id`는 바뀌어도 됨
- 질문: 밖에서 못 들어오는데 명령이 전달되는 이유(새 연결 시작만 막음) · 규칙 개수만 보일 때 적는 법

## 2026-12-22 · AI Agent 8장 Agent 관측, 평가, 안정성 운영 · 클라우드 0 · 1장 · Python 보강 6주 1회차

- AI Agent 8장(lesson01 \~ 06) 정리 + 그림 ①\~⑨(윗줄 쉬운 말 · 아랫줄 코드 이름, 실패는 위로 되돌아오는 화살표) → [날짜별 TIL](./daily/261222.md) · [AI Agent 목차](./ai-agent/) · [8장](./ai-agent/08-observability-evaluation-reliability/)
- 8-1: `TraceRecorder(BaseCallbackHandler)` — 재시도는 `messages` · `stream`에 안 보이고 콜백에만(같은 `call_id` = 재시도), 부모를 따라가 가장 바깥 실행 = `trace_id`로 묶고 `seq` 다시 매기기
- 8-2: task 16/24 · tools 24/24 · path 15/24. 틀린 8건 중 7건은 받지 못한 예약 번호를 `refs`에 적음. 경로 검사 = 출처, LLM 심판(LCEL 체인) = 의미. 내 실행은 같은 답인데 `actionable` 22/24(C13 · C15) → 심판도 흔들림
- 8-3: 프롬프트만 바꿔 같은 문제끼리 `compare`(fixed · regressed · kept · still\_failed), 규칙은 결과 보기 전에 holdout 회귀 0 + 노출 0 → `advance`. v2 24/24인데 시험에 없던 P01 · P02는 0/6 → 다음 판본 평가 세트로
- 8-4: `retry_read` = timeout · 첫 시도 · 30ms 이상, 조회 한 번 120ms · 요청 전체 1,200ms, 쓰기 도구는 재시도 안 함. `ToolErrorMiddleware` 바깥 → 재시도 안쪽, `ModelFallbackMiddleware` 바깥 → `ModelRetryMiddleware` 안쪽. 병렬은 시간만(126.3 → 91.4ms)
- 8-5: 체크포인트(`thread_id` · 어디까지) vs 업무 원장(`request_key` · 이미 반영됐나), `invoke(None, config, context=ctx, durability="sync")`, `INSERT OR IGNORE` → `created` · `already_exists` · `key_conflict`, 인계 직후 죽어도 한 행
- 8-6: `classify`로 `timeout` · `deadline` · `invalid_receipt` 구분, 인계 안 된 7건 중 장애 3건, 완료는 원장 행으로 확인, `durability` sync · async · exit
- 직접 단 주석(5강 `get_state` 스냅샷) 보충, 질문: `request_id` vs `trace_id`(평가는 문제 번호 고정 · 운영은 요청마다) · 쓰기 도구를 재시도 안 하는 이유 · `async`가 아닌 이유 · `request_key` · 콜백 vs 폴백 · advance 조건
- 클라우드 0 · 1장: 이미지 vs 컨테이너 · VM · 레이어 · 키는 이미지 밖, 설치 확인(WSL 2 · Docker 29.8.1 · AWS CLI 2.44.6), 역할 = 슬래시 앞, 0건 ≠ 403, ID · Owner · Team, HTTP 200 ≠ 업무 성공, `X-Request-ID` = 로그 `trace_id`, 세션 종료 ≠ 중지 ≠ 종료 → [클라우드 목차](./cloud/) · [0 · 1장](./cloud/01-container-basics-aws-login/)
- Python 보강 6주 1회차: 로짓 · softmax(`z.max()`로 nan 막기) · 크로스 엔트로피 · `F.cross_entropy`에는 로짓 그대로 · log K · `nn.Module` · `Dataset` / `DataLoader` · train / val / test · 과적합 · Dropout · 체크포인트 — day13 기초 1 \~ 응용 2 통과 → [Python 15장](./python-basics/15-classification-softmax-mnist/)

## 2026-12-21 · AI Agent 7장 Agent 보안과 권한 통제

- AI Agent 7장(lesson01 \~ 04) 정리 + 쉬운 그림 ①\~⑨(윗줄 쉬운 말 · 아랫줄 코드 이름) → [날짜별 TIL](./daily/261221.md) · [AI Agent 목차](./ai-agent/) · [7장](./ai-agent/07-security-access-control/)
- 7-1: `TaskToolFilter`(`wrap_model_call`)는 `VISIBLE[task]`로 선택지만 줄임(필터만이면 지어낸 호출 도착 1회), `ToolGate`가 `not_visible` → `no_scope` → `no_access`로 실행 직전 판정(도착 0회 · `artifact={"gate": 코드}`). MCP `BookingView(extra="forbid")` + `contract_guard`, HTTP 401 · 403 + 도구 안 `can_view`
- 7-2: `PIIMiddleware` redact · mask · hash · block, `apply_to_tool_results=True`여야 도구 결과가 가려짐. stream `tools` 이벤트는 원문 → 화면 · 로그는 별개 경로. 로그는 `public_event` 고르기 + `mask_text`
- 7-3: `AuditLog` 가장 바깥(안쪽이면 거절 누락) · gate → read → use, `diagnose` seq 빈 곳 → 기록 추가 확인, 조회 도달 6/10 · 근거 채택 3/6 · 공개 사건 21, 판정 = 함수 · 문장 = 모델
- 7-4: `search_policy` raw · marked · facts, `accept_document` metadata 출처 · 판본 → `limit_krw` 한 건. 가짜 모델 A · B 발송, C 발송만 막음(200,000원 남음), D 둘 다 막음. share 업무는 HITL + `external_recipient`
- 직접 단 주석(미들웨어 순서 · PII 전략 · `apply_to_tool_results` · `interrupt_on`) 보충, 질문: stream을 거르는 법 · `mask_text`의 자리 · facts 모드 JSON · ⑧이 ⑤를 감싸는 이유

## 2026-12-18 · AI Agent 6장 Human-in-the-Loop

- AI Agent 6장(lesson01 \~ 04) 정리 + 쉬운 그림 ①\~⑨(윗줄 쉬운 말 · 아랫줄 코드 이름) → [날짜별 TIL](./daily/261218.md) · [AI Agent 목차](./ai-agent/) · [6장](./ai-agent/06-human-in-the-loop/)
- 6-1: 쓰기 도구만 `interrupt_on`, `when=gate` = `needs_review`(`amount > 120000`) 또는 `desk.has_history`. R2 120,000원은 자동 반영(`>=`면 결재 6 → 26건). 멈추면 `__interrupt__` · `next=('HumanInTheLoopMiddleware.after_model',)` · 원장 0행. `confirm_booking` 안 재확인(신청자 · 승인 판본 · 금액)
- 6-2: 재개 = 멈춘 노드 처음부터(`describe` 2회 · 모델 재호출 없음) → 부수 효과는 `interrupt` 뒤. checkpointer 필수 · `thread_id` = 신청 번호 · `SqliteSaver`로 다른 프로세스 재개 · context는 저장 안 됨
- 6-3: 미들웨어는 누가 보냈는지 모름 → 창구 `send_reply` · `validate_reply` 대기 → 결재자 → 판본 → 형식(`closed` · `not_reviewer` · `stale` · `bad_reply`), 내장 edit 대신 reject + 판본 2 · `has_history`로 재결재
- 6-4: 원장 키 (신청 번호, 판본) + `ON CONFLICT DO NOTHING` → `inserted` · `already_recorded` · 충돌 `ValueError`, 버튼 두 번은 `closed`, 기록 직후 크래시는 `invoke(None, config, context=ctx)` → 한 행
- 튜터 퀴즈: 경계값(자동 반영) · checkpointer · 창구 · `already_recorded` / 함정 보기 "임의로 승인" · `ValueError` · `duplicated_error`. 함수 이름 · 반환 문자열 · 비교 연산자를 정확히
- 질문: ③이 왜 after\_model(목록 순서 ≠ 실행 시점) · `HumanInTheLoopMiddleware.after_model`은 노드 하나의 이름 · context = 준비물 가방(저장 안 됨)

## 2026-12-17 · AI Agent 5장 멀티에이전트 오케스트레이션 · Python 보강 5주 2회차

- AI Agent 5장(lesson01 \~ 04, 5강 A2A는 참고) 정리 + "한눈에 보기" 통합 그림(요청 길 ①\~⑤ + 미들웨어 훅) → [날짜별 TIL](./daily/261217.md) · [AI Agent 목차](./ai-agent/) · [5장](./ai-agent/05-multi-agent-orchestration/)
- 5-1: 담당자 = 도구 하나만 가진 `create_agent`, Supervisor는 위임 도구(`ask_booking_worker`)를 받음. `BookingBrief` 필드 하나 · `BRIEF_PROMPT`로 새 메시지 → 메모 안 감. 입력 제한 ≠ 권한(E02 → `booking_denied` → `no_receipt` → `missing_result`)
- 5-2: `decide_route`(판정) 완료 → 필요 → 반복 → 한도, `RouteGuard`(집행) `wrap_tool_call`에서 `continue`일 때만 `handler` · `in_flight` + lock · after\_agent finish 판정. 가짜 모델로 실수 고정(가드 없으면 policy 중복 위임)
- 5-3: `ToolStrategy(WorkerReport)` · `StrictInt`는 형식만, `verify_report` 원자료 → 보고 → 역할 → ID → 금액(값이 맞아도 원자료 없으면 `no_receipt`), 검증 뒤 문장은 LCEL 체인 1회
- 5-4: 서브에이전트 토큰은 결과 메시지에 없음(1110 vs 2568) → `UsageMiddleware`(wrap\_model\_call). 18회 모두 complete, 비용 체인 < 단일 < Supervisor. 내 실행도 호출 · 토큰 같고 지연만 다름
- 질문: "직원 질문" = 사용자 입력(E01 · E02는 세션 신원) · decide\_route(판정) vs RouteGuard(집행) · wrap\_model\_call vs wrap\_tool\_call · 내 주석 정정(`ModelCallLimitMiddleware`는 모델 호출 상한)
- Python 보강 5주 2회차: 계산 그래프 · 배율(더하기 1 · 곱하기 상대편 · 제곱 2e) · 입력 기울기 = 출력 기울기 × 배율 · 두 번 쓰면 `+=` · Value 클래스 · 뉴런 2ex · 2e · 평균 · gradient check — day12 기초 1 \~ 응용 2 통과 → [Python 14장](./python-basics/14-backprop-computational-graph/)

## 2026-12-16 · AI Agent 4장 MCP 연동 — 클라이언트와 서버

- AI Agent 4장(lesson01 \~ 06) 정리 · 4-1 · 4-3 자세히, 4-2 · 4-4 · 4-5 · 4-6 요점 → [날짜별 TIL](./daily/261216.md) · [AI Agent 목차](./ai-agent/) · [4장](./ai-agent/04-mcp-client-server/)
- 백엔드 단어 식당 비유: 호스트 = 홀 매니저 · 모델 = 손님 · 클라이언트 = 직원 · 서버 = 주방 · stdio = 주문 창구. 프로그램 vs 프로세스, 자식 프로세스(`connections` command · args · env), stdin · stdout · stderr, 서버에서 `print()` 금지, JSON-RPC, 세션
- 4-1: initialize → tools/list → tools/call, `get_tools()` 기동 3회 vs `session` + `load_mcp_tools` 1회, `content_and_artifact`, `bind_tools` 전송 0회 vs `create_agent`
- 4-2: 발견 목록 ≠ 공개 메뉴(`TASK_MENUS` + `schema_ok`), 전체 공개하면 `server_status`까지 제안
- 4-3: 29개 다 건네면 인사말 1094토큰. bind\_all 17 · static 15 · llm\_selector 18(2492토큰) · embed\_raw 15 · embed\_hint 17(308토큰). 점수 분포(e5 코사인 0.80 \~ 0.90) → `MIN_SCORE 0.80` · `SEARCH_BELOW 0.84`(Q14 잡음 · 헛경보 6 · Q18 못 잡음), `find_tools` · `tool_choice` 강제 · `tool_not_offered`
- 4-4: `@mcp.tool()` 등록만, 이름 · docstring · 타입 힌트(`ctx` 제외) · 반환 타입 → 목록, 신원은 `lifespan`(env `TRIP_PROFILE`) → `ctx`
- 4-5 · 4-6: `handler` 앞 `allow_call`(tool\_denied · permission\_denied · invalid\_arguments, 전송 0회) + 서버 `can_view`(지금 원장) / 뒤 `read_result`(tool\_error · invalid\_output · wrong\_source · accepted, 기준은 요청 주제) · `amount_for` 0원 vs `None` · 거절 문구 통일
- 질문: 점수 분포는 무슨 점수 · `ctx`는 왜 스키마에서 빠지나 · `lifespan` · 내 주석 정정(`check_for` 없음)

## 2026-12-15 · AI Agent 3장 LangGraph 상태와 실행 제어 · Python 보강 5주 1회차

- AI Agent 3장(lesson01 \~ 05) 정리 + `myagent/graph.py` 함수 정리 → [날짜별 TIL](./daily/261215.md) · [AI Agent 목차](./ai-agent/) · [3장](./ai-agent/03-langgraph-state-routing-memory/)
- 리듀서: 없음 = 교체 · `operator.add` = 이어 붙이기 · `add_messages` = id 기준 추가 · 교체 · 삭제. 누적 필드는 새 항목만 반환, 요청마다 빈 목록(`--stale-only`: 지난 근거가 남으면 예약을 안 읽고도 `complete`)
- check 노드(판정 · `runtime.context`) + after\_check 라우터(`"allowed"`만 tools) · 권한 → 한도(attempts) → 반복(`call_key`) · 완료는 evidence · `recursion_limit` 25스텝 원장 12번은 마지막 방어선
- 체크포인트: G02(권한) vs G05(한도) 같은 결과를 trace 첫 차이로 구분, `invoke(None, snapshot.config)`로 step 5부터 limit 2 → `complete`, 갈래 추가(19개)
- 요약은 마지막 입력 1146 → 871인데 전체 8806 → 11770. Store namespace `(prefix, 사번)`, 사번은 context에서만
- 질문: `add_messages` vs `operator.add` · ToolMessage · ToolNode(직원) vs tools\_condition(표지판) · thread\_id = 채팅방 · context vs thread\_id vs state vs Store · (사이드) 1장 `memo_agent`는 context와 config를 매번 같이 넘김
- Python 보강 5주 1회차: 텐서 · `dim` · `@` · autograd(`.grad` 쌓임 · grad\_fn · leaf) · `nn.Linear` = `X @ W.T + b` · ReLU · 학습 루프 · `torch.optim` — day11 기초 1 \~ 응용 2 통과 → [Python 13장](./python-basics/13-pytorch-tensor-autograd-training-loop/)

## 2026-12-14 · AI Agent 1장 개요와 동작 구조 · 2장 Tool Calling 기본 구조

- AI Agent 1장(lesson00 \~ 04) · 2장(lesson01 \~ 04) 정리 + 강마다 `myagent` 빈 함수 채우기 → [날짜별 TIL](./daily/261214.md) · [AI Agent 목차](./ai-agent/) · [1장](./ai-agent/01-agent-overview-loop-stop/) · [2장](./ai-agent/02-tool-calling-schema-access-retry/)
- 1장: 모델 혼자 2/6 vs 도구 에이전트 6/6, `bind_tools` = 제안만 · `create_agent` = 제안 → 실행 → 재호출, 근거 = 이번 요청 · 성공한 ToolMessage의 source(`missing` · `unsupported`), 세션 3개 같은 제안 · 원장 조회 1 · 0 · 0, 상한 세 가지(`exit_behavior="end"` vs `GraphRecursionError`), 질문 A CHAIN 159토큰 O · AGENT 872토큰 O · RAG X
- 1장 myagent: `cited_sources`(순서 유지 + 중복 제거) → `build_agent`(오류 미들웨어 맨 바깥) · `ask`(context · thread\_id) → `loop_limits` · `stop_reason`(상한 → 근거 → completed) → `answer_chain`
- 2장: 도구 하나 네 관문 · 도착 횟수로 읽기 — 스키마(`extra="forbid"`, 도착 0) → 권한(scope → 존재 → 관계, 호출마다 현재 원장) → 응답 · id(`tool_call_id` 짝, `status` 미전송, `verify_reply` 도착 1) → 재시도(`TimeoutError`만, 최대 3 × 2 = 6)
- 2장 myagent: `make_schema` · `make_tool` → `access_guard`(`@wrap_tool_call`로 도구 밖 권한) → `answer_call` · `pairing_problems`(missing · orphan · duplicate) → `build_retry` · `tool_guards`
- 질문: 미들웨어 순서는 훅 자리별 — Error · Retry는 둘 다 `wrap_tool_call`(Error 바깥), CallLimit는 `after_model`이라 무관, after 계열은 목록 역순. LangChain 소스로 확인

## 2026-11-26 · 개인과제 복습(RAG · CE · LLMOps) · 파인튜닝 복습 질문

- KANT NEXT 개인과제 3개(RAG · Context Engineering · LLMOps)를 다시 보며 생긴 질문 + 파인튜닝 1\~7장 복습 질문 정리 → [날짜별 TIL](./daily/261126.md)
- RAG: RRF는 점수 대신 순위(Σ 1 / (60 + 순위))라 BM25 없이 단어 세기 순위와도 합칠 수 있음. 별칭은 검색용 질문만 정식 명칭으로 바꾸고 생성엔 원래 질문 + 별칭 사전. 점수 0.79 → 0.94지만 Recall은 전후 1.0이라 품질 개선은 미확인
- CE: 창은 턴 수가 아니라 토큰 예산(limit − 384 − 128), 최근 턴부터 붙이다 `break`. `merge_summary`는 `processed_ids`로 멱등, `memory_action` 단기 · 장기 메모리 CRUD
- LLMOps: 마스킹 정규식에 안 맞는 연락처(하이픈 없는 번호 · 국제번호 · 유선)는 모든 기록에 원문 그대로. 평가는 규칙 → LLM-as-judge → 사람 → 운영 피드백, `status="ok"` ≠ `passed`
- 파인튜닝: 1-2 토큰은 전 과정 공통 · p − y는 SFT 손실(DPO는 log p까지만 공유), 72 = 12그룹(팀 규정) × 6유형, 메타데이터 / messages 역할 구분, 두 번 토큰화 299 / 376 → 답변 77, `rewards[0]` = chosen · `[1]` = rejected, −100 마스킹은 SFT · DPO 공통

## 2026-11-25 · 파인튜닝 7일차: 모델 성능 평가와 서비스 연결(7장)

- 파인튜닝 7장 4강 수업 + 통합 실습 TODO 1\~8 정리. 학습 없이 다섯 결과를 같은 dev 12로 채점하고 3장 SFT만 검색 · API에 연결 → [파인튜닝 목차](./fine-tuning/) · [7장](./fine-tuning/07-evaluation-api-connection/)
- 7-1 채점 전 sha256 지문 대조(같은 파일 ≠ 좋은 설정) → 세 관문 `json_object` → `schema_ok` → `citation_ids_ok`. "70,000원은 65,000원 이하"도 세 관문 True = 형식 통과 ≠ 업무 정답
- 7-2 보고서 5개 × dev 12 = 60개를 문항 ID로 정렬 · 질문 · 근거 · 생성 설정 대조, 첫 실패 단계만 세기. 수업자료(L4) 형식 통과 base 0 · full\_sft 12 · lora 0 · qlora 0 · dpo 0(lr 2e-5), 그런데 full\_sft도 over\_limit 오답
- 7-3 `AnswerRequest`(strict · extra forbid → 422) → 팀 + 낱말 겹침 검색 → 3장 SFT 생성 → 출력 검사(200 / 502). 80,000원 질문은 200인데 판단 틀림, 통신비는 보류로 맞음
- 7-4 실패 칸(형식 · 검색 · 업무 판단 · 운영) → full\_sft 후보 고정 · `deployment_ready: False` · `test_used: False` → `evaluation_report.json` · `candidate_manifest.json`
- 질문: dev = 개발용(모의고사) · train 48 / dev 12 / test 12 팀 단위 분할, 코드 펜스를 벗기려면 result가 아니라 입력을 바꾸고 엄격 · 허용 점수를 따로(base 0 → 9, lora 0 → 10)
- 통합 실습: `json.loads(raw)` · `schema_ok = True` · `issubset` / 숙박 낱말(숙박 · 예약 · 방) · 팀 필터 · id · text만 / `retrieve_documents` · `generate(model, row)`. "숙박" 하나만 보면 API 질문을 놓침

## 2026-11-24 · 파인튜닝 6일차: DPO 선호 학습과 응답 변화 분석(6장) · Python 보강 4주 2회차

- 파인튜닝 6장 4강 수업 + W&B 보강 정리. `response_logps` · `dpo_terms`와 손실 식 −log σ(m)을 한 줄씩 질문해서 뜯어봄 → [파인튜닝 목차](./fine-tuning/) · [6장](./fine-tuning/06-dpo-preference-optimization/)
- 6-1 같은 질문 · 같은 규정에 chosen + 판단 하나만 틀린 rejected → train 48행 = 48쌍(6유형 × 8). 과잉 보류와 근거 없는 단정을 둘 다
- 6-2 계산 순서: CE로 토큰 log p 꺼내기 → 응답별 합 → (policy − reference) × β = reward → chosen − rejected = margin → σ → −log = loss. 시작 0.6931(ln 2). 마이너스 두 번(CE 되돌리기 · 손실로 뒤집기), β 0.1(채점 기준) ≠ lr 2e-5(보폭)
- 6-3 reference는 학습 전 SFT 점수 [48, 2]를 숫자로 얼림 · 4쌍마다 1번 = 24갱신 · 16초 · 4.49 GiB(슬라이드)
- 6-4 lr 2e-5: loss 0.00004 · margin 48/48 양수인데 chosen logp −0.44 → −73.65 · dev 형식 2/12, "과잉 보류 0/8"은 못 읽어서 0. lr 2e-6이면 chosen 유지 · 12/12. 저장 재로딩은 정확, 학습 재현은 흔들림
- 질문: SFT · DPO(무엇을) vs 풀 · LoRA · QLoRA(어디를) 두 축, LoRA DPO는 어댑터 끄면 reference, 열이 필요 없는 이유(scatter\_add), mask 이름의 함정, 이어 학습 · 재개 · 재학습
- `dpo.ipynb` Colab 실행 결과 · 통합 실습은 아직 기록 안 함 (받은 `sft_model.zip`이 BF16이라 L4)
- Python 보강 4주 2회차: 경사하강법 x − lr × 기울기 · 학습률 수렴 · 진동 · 발산 · 2차원 · MSE와 w, b 기울기 · train / test · minimize · LinearRegression — day10 기초 1 \~ 응용 3 통과 → [Python 12장](./python-basics/12-gradient-descent/)

## 2026-11-23 · 파인튜닝 5일차: QLoRA 학습과 자원 비교(5장) · Python 보강 4주 1회차

- 파인튜닝 5장 4강 수업 + 통합 실습 · 추가 실습(Unsloth) 정리. 5-1 양자화 코드를 집중적으로 질문해서 뜯어봄 → [파인튜닝 목차](./fine-tuning/) · [5장](./fine-tuning/05-qlora-quantization-resources/)
- 5-1 양자화 = 가까운 대표값의 **번호 + scale** 저장: 2비트 예제 번호 [0, 1, 2, 2, 3] · 최대 오차 0.633, 4비트로 바꾸면 균등 0.1 · NF4 0.146(값이 바깥쪽이라). 64개마다 FP32 scale 4.5비트 → 이중 양자화(scale 8비트 + 256개마다 기준값) 4.127비트
- 저장 NF4(`uint8` 상자) · 계산 BF16/FP32 · 임베딩 · Norm · A · B는 FP32. 양자화는 고정 가중치 저장, LoRA는 기울기 · AdamW 상태를 줄임
- 5-2 `BitsAndBytesConfig` → `prepare_model_for_kbit_training` → `get_peft_model`(순서 반대면 A · B도 얼어요). 451 MB → 726 MB, 늘어난 양의 272 MB가 FP32 임베딩. 슬라이드 dev 1.0459 → 0.9745
- 5-3 슬라이드 0.5B: LoRA 1.615 GiB · 18.5초 vs QLoRA 1.637 GiB · 25.3초, 형식 둘 다 0/12(실패 이유는 다름). 추가 실습 L4 실측: 4B QLoRA −41%, 14B는 QLoRA만 들어감
- 5-4 같은 revision NF4 + 같은 prepare + `is_trainable=False`로 복원 → logits atol 1e-4 · 원문 일치. ZIP엔 어댑터 · 보고서만
- 사이드 질문: 임베딩을 FP32로 키우는 건 양자화 오차 보정이 아니라 학습 중 수치 안정성 때문. Unsloth는 새 학습법이 아니라 LoRA · QLoRA 가속 도구
- 받은 4장 `lora_report.json`은 L4 · BF16 → T4에서 돌리면 셀 14에서 멈춤. 그래서 `qlora.ipynb` · 통합 실습은 Colab L4로 실행 · 결과 ZIP 내려받음
- Python 보강 4주 1회차: 미분 Δy/Δx · 중앙 차분 · 기울기 부호 = 방향 · 도함수 규칙 · 편미분 · 연쇄법칙 · sympy — day9 기초 1 \~ 실무 1 풀이 → [Python 11장](./python-basics/11-derivatives-chain-rule/)

## 2026-11-20 · 파인튜닝 4일차: LoRA 어댑터 학습과 모델 복원(4장)

- 파인튜닝 4장 4강을 Colab Tesla T4(FP32, transformers 5.22.2 · peft 0.21.2 · accelerate 1.15.0)로 실행. 2장 `training_data.zip` + 3장 `sft_report.json`을 올려 같은 데이터 · 같은 조건인지 대조 → [파인튜닝 목차](./fine-tuning/) · [4장](./fine-tuning/04-lora-adapter-restore/)
- 4-1 h = Wx + (α/r)·B(Ax): W (m, n) · A (r, n) · B (m, r), 작은 예제 두 경로의 합 [3, 0] = 병합한 W. 파라미터 = r × (입력 + 출력) → q · v r 8에 540,672개(0.11%)
- 4-2 B = 0에서 시작 → 첫 기울기는 B에만(A 0 · B [−2, 2]), `LoraConfig`(r 8 · α 16) · `get_peft_model` → 학습 대상은 `lora_` 이름뿐 · 학습 뒤 W 그대로 · B ≠ 0
- 4-3 `save_pretrained`로 어댑터만 저장 → 같은 기반 + `PeftModel.from_pretrained` → logits 오차 0.0 · 원문 일치, FP32 `merge_and_unload` 오차 6.39e-05 (수치 확인 ≠ 품질)
- 4-4 같은 lr 2e-5에선 LoRA가 안 움직임(내 실행 dev 0.9167 → 0.8466, 슬라이드 형식 0/12). 보강 lr 2e-4 + all-linear(4,399,104개)로 dev 0.0140 · 형식 12/12, 다만 "한도와 같으므로"처럼 이유가 틀린 문장
- 3장 `sft_report.json` 확인: 내 FP32 전체 SFT는 dev 형식 12/12 · 판단 12/12(슬라이드 BF16 10/12), 최고 메모리 9.23 GiB
- 남은 것: `lora_report.json` config를 실제 설정(2e-4 · all-linear)으로 고치고 `lora_adapter/`와 함께 내려받기, 통합 실습 TODO 1\~8

## 2026-11-18 · 파인튜닝 3일차: 전체 가중치 SFT와 학습 재개(3장)

- 파인튜닝 3장 4강을 Colab Tesla T4(BF16 미지원 → FP32, transformers 5.22.2 · 재시작 후 확인)로 끝까지 실행. 처음으로 가중치를 바꾼 날 → [파인튜닝 목차](./fine-tuning/) · [3장](./fine-tuning/03-full-sft-and-resume/)
- 3-1 `encode_example`: 두 번 토큰화 → EOS까지 자르고 뒤 `\n`만 버림 → labels = −100 × 299 + 답변 · EOS 71 (입력 370). `collate`는 input pad ID / attention 0 / labels −100으로 (2, 379), toy loss `logits[:, :-1]` ↔ `labels[:, 1:]` = log 6
- 3-2 전체 = 학습 대상 494,032,768, 학습 전 dev 12문항 응답 · 가중치 표본 256개 보관, `TrainingArguments` 유효 배치 4 · 24갱신(2 epoch) · `StopAtTwelve`로 12에서 멈춤 → `checkpoint-12`
- 3-3 dev loss 0.9167 → 0.0158(12갱신), train은 구간 평균 · dev는 한 번 계산, grad\_norm은 NaN · 폭증만. 슬라이드(BF16)는 dev 0.0049인데 over\_limit 2문항 틀림 → **손실 ≠ 업무 정답**
- 3-4 `resume_from_checkpoint`로 12 → 24, 최종 dev loss 0.000303, 표본 256/256 변화(FP32라 BF16 24/256보다 많음), 관찰 문항 policy01-over\_limit은 내 실행에서 "초과 → 서면 승인"으로 맞음, 저장 전후 같은 응답 True
- 사이드 질문: −100 vs 슬라이싱 vs attention 0, teacher forcing · exposure bias, SDPA, gradient checkpointing ≠ 학습 체크포인트, `eval_steps` = 16문항마다, 체크포인트 vs 추론용 모델
- 남은 것: `ARCHIVE_FOLDER`로 `sft_model.zip` · `sft_report.json` 내려받기, dev 12문항 학습 전후 원문 비교

## 2026-11-17 · 파인튜닝 2일차: 학습 데이터 구성과 품질 검증(2장) · Python 보강 3주 2회차

- 파인튜닝 2장 4강을 Colab CPU로 실행(토크나이저만, 가중치는 안 불러옴)하고, 로컬(transformers 5.22.2)에서 다시 돌려 JSONL 해시까지 슬라이드와 일치 → [파인튜닝 목차](./fine-tuning/) · [2장](./fine-tuning/02-training-data-quality-split/)
- 2-1 규정 12그룹 × 사례 6종 = 72개, 정답은 `reference_answer` 규칙 함수가 만든다(모델 출력 복사 X). `below` · `irrelevant` 추가로 "문서가 있다 ≠ 답할 수 있다"
- 2-2 메타데이터(`id` · `group_id` · `case_type`)와 messages 분리, 두 번 토큰화 299 / 376 → `full_ids[:299] == prompt_ids` assert, 답변 77개, 길이 257\~380 ≤ 512(넘으면 자르지 않고 멈춤)
- 2-3 `validate_record` 5단계 72/72 통과, 일부러 틀린 복사본 2/2 탐지(검사 함수의 테스트), `copy.deepcopy`로 원본 보호
- 2-4 행이 아니라 그룹으로: 정렬 → `random.Random(42)` → 8/2/2그룹 = 48/12/12행, 겹침 0, JSONL · `dataset_info.json` · SHA-256 · `training_data.zip`
- Colab에서 transformers가 5.22.1로 찍힘(설치 뒤 재시작 안 함) → 결과는 같았지만 3장부터는 설치 → 재시작 → 버전 확인
- Python 보강 3주 2회차: 내적 · norm · 코사인 유사도 · 행렬 × 벡터(행마다 내적) · `X @ w + b` — 기초 1\~3 · 응용 1\~3 통과 → [Python 10장](./python-basics/10-dot-product-matmul/)

## 2026-11-16 · 파인튜닝 1일차: 학습할 행동과 기준 응답 정의(1장) · Python 보강 3주 1회차

- 파인튜닝 1장 4강을 Colab CPU(transformers 5.22.2, Qwen2.5-0.5B-Instruct revision 고정)로 실행. 수업 노트북 · 통합 실습 TODO 1\~8 · 직접 구현 Easy 4개 통과 → [파인튜닝 목차](./fine-tuning/) · [1장](./fine-tuning/01-baseline-behavior-definition/)
- 지식(금액)은 문서로, 행동(근거 읽기 · JSON · 보류)은 학습으로. `cases`는 모델로 · `review_criteria`는 사람에게(정답 누수 방지). SFT · DPO = 학습 목표, LoRA · QLoRA = 학습 대상
- 채팅 템플릿 input\_ids (1, 289), 세 점수 예제 기울기 `p − y` = [0.333, 0.333, −0.667], 확률 0.333 → 0.403 · 손실 1.099 → 0.909, `backward` ≠ `step`
- greedy · 192토큰으로 응답 8개: 전부 `json_object` 실패(앞말 · 코드 펜스 · `answered` 한 단어), simple/updated 잘림, 형식 0/4 · 0/4, 의미도 전부 틀림 → 학습할 행동 · `baseline.json`
- 통합 실습에서 `ensure_ascii=False`를 빼먹어 생성이 엉망 → 자기 점검은 통과(검사 통과 ≠ 모델이 받은 입력). 고친 뒤 수업 노트북과 같은 응답 재현
- 직접 구현: BPE("숙박비 지원 한도" 1토큰 · "통신비" 9바이트), 템플릿, `train_step` 손실 2.178 → 0.371, greedy "이하 → 승인 필요"(손실이 낮다 ≠ 업무 판단이 맞다)
- Python 보강 3주 1회차: NumPy 벡터화 · shape · axis · 마스크 · 브로드캐스팅 · 분산 · softmax — 기초 1\~3 · 응용 1\~3 통과 → [Python 9장](./python-basics/09-numpy-arrays/)

## 2026-11-05 · RAG 프로젝트(3) 1일차: 데이터 분석 · 해운 Basic 색인 · Naive 검색

- 발제 확인: RAG 3종(Naive / Hybrid / Hybrid + Reranker) 비교, FastAPI + LangChain + Langfuse, 문서명 · 페이지 표시, clarify · abstain → [RAG 프로젝트(3)](./projects/03-rag-qa-service/)
- 팀 ADEN에서 A 데이터 · 검색 담당. `feat/basic-data-search` 브랜치로 PDF 추출 → 문단 800자 청킹 → E5 임베딩 → Qdrant Cloud 색인 → Naive `retrieve()` (PR #2)
- 청킹 비교(정답 인용 258개): 페이지 통째는 106쪽이 512토큰 초과, 글자 500/overlap 100은 84.1%, 문단 800자 98.1% → 360쪽 · 청크 620개
- `PageDocument` → `Chunk` → `RetrievedChunk` dataclass 계약, `frozen=True`, `asdict` / `Chunk(**payload)`
- Naive k=5: development Hit 0.929 · Recall 0.564 · Recall@20 0.867, additional Hit 0.929 · Recall 0.641 → 근거 문서가 여럿인 질문에서 절반을 놓침, Reranker 여지 큼
- Qdrant Cloud 무료 티어 · 클러스터별 키, `WinError 10054`는 클러스터 재생성으로 해결, push한 커밋 메시지는 `--force-with-lease`로 정리

## 2026-11-04 · LLMOps 3일차: 신뢰 경계 · 마스킹 · 출력 검증 · 보안 평가(4장) · RAG 스타터 복습 · Python 보강 2주 3일

- LLMOps 4장 4강을 `llmops_ch04` 키트로 실행. 01\~04 모두 실행, q2 · q3\_hard 통과 → [LLMOps 목차](./llmops/) · [4장](./llmops/04-trust-boundary-privacy-output-security/)
- 4-1 권한은 서버의 `principal`로만, 본문 읽기 전에 검사하고 `read_ids`로 실제 읽기 확인. 4-2 `redact`(모델) · `mask_spans`(Langfuse) · 응답 검사(화면)는 서로 대신 못 함
- 4-3 pydantic `Answer`(필드 · `extra="forbid"` · `strict=True` · `check_relation`) + `<=` 출처 범위. `output_valid`는 사실 정확성이 아님
- 4-4 direct · indirect · normal을 같은 방어에, 통과 = 공격 표식 없음 AND 업무 수행. 모델의 도구 제안 ≠ 실행 허가(`run_tool` 허용 목록 + 문서 권한)
- 질문: JWT 서명 확인(서버는 비밀 키만), Redis(세션 · 캐시) vs Mem0(장기 기억), 3장 피드백 응답률 vs 긍정 비율
- RAG 프로젝트 스타터 파이프라인 복습: 입력 가드 → 세션 → 캐시 → 검색 · 리랭크 → 문서 가드 → Context → 출력 검증 → 출력 가드 → 에스컬레이션 → [RAG 10](./rag/10-project-starter-pipeline-review/)
- Python 보강 2주 3일: git config · add/commit · Git Flow 가지 · reset vs revert · PR(base develop) · 충돌 해결. 팀 저장소에 `feature/ysl` PR → [Python 8장](./python-basics/08-git-gitflow-github/)

## 2026-11-03 · LLMOps 3일차: 운영 지표 분석과 개선(3장) · Python 보강 2주 2일

- LLMOps 3장 4강을 `llmops_ch03` 키트로 실행. 01\~04 모두 실행, q1\~q4\_hard 모두 통과 → [LLMOps 목차](./llmops/) · [3장](./llmops/03-operational-metrics-cost-feedback/)
- 3-1 `summarize`: error\_rate(분모 전체) · p50/p95(nearest-rank, 완료 + 지연 값) · known\_cost\_usd · cost\_coverage · total\_cost\_usd(전부 알 때만). q1에서 timeout 장애가 p95를 좋아 보이게 만드는 것 확인
- 3-2 문맥 길이만 바꿔 before / after 번갈아 4회: 입력 토큰 858 → 138, 지연은 q1 감소 · q2 증가. q2에서 전체 규정을 넣으면 규정 밖 질문에도 출처가 생김
- 3-3 피드백을 `trace_id`에 BOOLEAN 점수로, 응답률 0.5 · 긍정 비율 0.5. q3 `score_id=trace_id-user`로 중복 클릭 덮어쓰기
- 3-4 `get_many`로 GENERATION 비용만 합산(부모 SPAN 더하면 두 배), 버전별 dict 컴프리헨션 집계, 비용 약 71% 감소지만 버전당 2건이라 REVIEW
- 파이썬 Q&A: `{**r, ...}` 풀기와 순서, `*args`(튜플) vs `**kwargs`(dict), 따옴표 유무, Langfuse가 정한 메서드 이름
- Python 보강 2주 2일: 모듈 · 패키지(`__init__.py` 끌어올리기, 상대 import) · `__name__` · `try/except` · 내 예외 · pytest · logging — 0단계 · 기초 1\~3 통과 → [Python 7장](./python-basics/07-modules-exceptions-pytest-logging/)

## 2026-11-02 · LLMOps 2일차: 평가 데이터와 변경 전후 검증(2장) · Python 보강 2주 1일

- LLMOps 2장 4강을 `llmops_ch02` 키트로 실행. 01\~04 모두 실행, q\_hard는 1·2 통과(3·4 남음) → [LLMOps 목차](./llmops/) · [2장](./llmops/02-golden-dataset-prompt-regression/)
- Golden Dataset 6개(d01\~d04 dev, t01·t02 holdout)를 `validate` 후 등록, 해시는 `sort_keys=True`로 질문지 지문
- 프롬프트 버전 1(기준선) · 2(POLICY)를 번호로 고정, q2에서 `latest`가 팀원 v3으로 바뀌는 것 확인
- `evaluate()`: completed 검사 → 공백·쉼표 정규화 → required\_terms · citation\_match · answer\_behavior → rule\_pass. `Evaluation` 4개를 SDK가 Trace에 붙임
- 04: 질문 ID로 짝짓기, 평균이 올라도 하나라도 나빠지면 BLOCK, 통과 후보만 holdout → REVIEW. 토큰 72\~98 → 125\~165(3장으로)
- 파이썬 Q&A: 괄호 안 `=` 이름표 / 밖 `=` 대입, `*` · `*args`(튜플) · `**kwargs`(dict), 이름표 필수 vs 기본값, `[r for r in rows if …]` 풀어 쓰기
- Python 보강 2주 1일: 함수 인자 복습, 클래스 · `__init__` · `self`, 던더 메서드, 상속 · `super()`, `@dataclass` — q1\~q4 통과 → [Python 6장](./python-basics/06-classes/)

## 2026-10-30 · LLMOps 1일차: 실행 관측과 실패 원인 분석(1장) · CE 복습 · 네트워크 스터디 2회차

- LLMOps 1장 4강을 `llmops_ch01` 키트(Langfuse Cloud + LangChain + OpenAI `gpt-5.6-luna`)로 실행. 00\~04 모두 실행, q\_hard는 2·3·4 통과(q1 남음) → [LLMOps 목차](./llmops/) · [1장](./llmops/01-tracing-failure-analysis/)
- 질문 1개 = Trace 1개: `policy-qa` → `retrieve`(직접 span) / `generate-answer`(CallbackHandler) → ChatOpenAI GENERATION. 부모는 이름이 아니라 **기록 순간 열려 있는 with**
- 호출 성공 ≠ 응답 완료(`completed` + 빈 답 아님) ≠ 품질 성공. `response_completed`·"서버 기록 확인"도 정답이라는 뜻이 아님
- 재조회는 Trace ID + 시작 시각 ±1분(observation 5개, GENERATION 종료 확인), 조회가 비었다고 모델을 다시 부르지 않음
- 규정 10만원 ≠ 승인 8만원(tool 구간), 부모 시간에 자식 포함(합 4185 ms vs 1500 ms). 판정 순서 status → 시각 → failed → 문서, `failure_category` 점수
- CE 복습: prompt vs context engineering, question · instruction · context · messages · content 용어 정리와 1\~4장 코드 Q&A
- 네트워크 스터디 2회차: IPv4/IPv6, DHCP·고정 IP, 서브넷 마스크·CIDR, 블록 계산 4단계 → [네트워크 스터디](./network-study/02-ip-subnetting/)

## 2026-10-28 · Context Engineering 1일차: 입력 구성·메모리(1·2장)와 토큰 예산·캐시·오염(3·4장) · Python 보강 1주 3일

- Context Engineering 1일차 1\~4장 8강을 `context_engineering` 키트(공용 uv 환경 하나)로 실행하고 q\_hard 8개 모두 통과 → [CE 목차](./context-engineering/) · [1장](./context-engineering/01-context-types-priority-skills/) · [2장](./context-engineering/02-short-long-term-memory-mem0/) · [3장](./context-engineering/03-token-budget-summary-compression/) · [4장](./context-engineering/04-prompt-caching-injection-filtering/)
- 프롬프트 엔지니어링 = content에 들어갈 글 잘 쓰기, 컨텍스트 엔지니어링 = 무엇을 얼마나 넣을지 고르기. `kind`(앱) vs `role`(API), `[id / kind / source]` 표지
- 고르는 순서는 범위 → 유효성 → 일관성 → 관련성 → 예산. 점수 1.00·0.99 후보가 먼저 빠짐. Skills는 맞는 절차만, 없으면 질문 재확인
- 메모리: `decide_memory`(결정 + 이유), bool은 int의 하위 타입이라 `type(ttl) is int`. Mem0는 add 응답 ID로 대상을 고정하고 `owned_record`로 소유자 확인 후 수정·삭제, 이력은 남을 수 있음
- 토큰 예산 = 한도 − 출력 예약 − 여유분, Qwen3 chat template로 세고 최신 턴부터(256 → 1턴, 512 → 6턴). 압축은 현재·이전 값 + 출처, `missing_evidence`로 누락 확인
- Prefix cache는 맨 앞부터 같은 토큰만 재사용(공통 A 11 · B 94 · 정책 변경 8), None ≠ 0. 오염은 범위 → 본문 → `validate_action` 순, 문구 필터의 오탐(security-guide)·미탐(paraphrased-note)
- 키트의 grpcio 1.85.0이 스마트 앱 컨트롤에 막혀 2장 2강만 `--with grpcio==1.84.0`으로 실행, `printsection`은 `uv add`로 추가
- Python 보강 1주 3일: 순차·버블 정렬(n²), 이진 탐색(log₂n, 전제는 정렬), `sorted()`·`bisect` — 이론까지 → [Python 5장](./python-basics/05-sorting-binary-search/)

## 2026-10-27 · RAG 5일차: 평가(8장)와 고급 RAG(9장) · Python 보강 1주 2일

- RAG 5일차 오전 8장·오후 9장을 `rag_day5` 키트로 실행. q\_hard는 8-1·8-2·8-3·9-1 통과, 선택 실습으로 RAGAS `--execute`와 GraphRAG 색인·질의까지 실행 → [8장](./rag/08-evaluation-golden-hit-recall-ragas/) · [9장](./rag/09-advanced-rag-parent-agentic-graph-multimodal/)
- 8장: 질문만 시스템에 보내고 `reference`·정답 문서 ID는 평가에만. dev ∩ test 근거 문서 `[]`. 검색은 청크로, 채점은 `document_id`로. q06 k=1은 Hit 1 · Recall 0.5 → Hit만 보면 숙박 근거가 빠진 걸 놓침
- dev 10개 평균 0.9의 정체는 q10 하나(조사 때문에 BM25 0건). 청크 먼저 자르면 Recall 0.5, 문서 먼저 중복 제거하면 1.0 → 평가 단위를 같이 적기
- RAGAS: Faithfulness(답 ↔ 근거)와 Answer Relevancy(답 ↔ 질문)는 다른 축. 직접 돌린 Relevancy는 교안과 조금 다르고 금액이 틀린 B가 A보다 높음 → 채점도 LLM이라 흔들리고, 지표 하나로 정확성을 판정하면 안 됨
- 8-4: 하나만 바꾸고(BM25 → Dense → Hybrid) 같은 정답지로 비교. wins `['q10']` losses `[]`, test는 마지막에 한 번 기록만. 문서 Recall 1.0 ≠ 증빙 문장 확보
- 9장: 80자 Child가 "서면"에서 끊겨 148자 Parent로 확장, 예산 70이면 승인 조건이 빠짐. `search_loop` 종료 3가지(`candidates_ready`·`repeated_query`·`search_limit`), `route`는 인용 검사로 근거 없는 answer를 막음
- GraphRAG: 관계 8줄 → 노드 10·간선 8, 영수증 ← 3개 규정 → 승인자. 자동 색인은 엔티티 67·관계 57(교안 69·62, LLM 추출이라 달라짐). ColPali MaxSim A 2.0 > B 1.4142, 금액은 값·단위·출처를 함께
- Python 보강 1주 2일: `return` vs `print`, 기본값·키워드 인자, 슬라이스, 딕셔너리로 세기, 두 수의 합, `sorted(key=…)`, `Counter` — 기초 q1~q3 통과 → [Python 4장](./python-basics/04-functions-lists-strings-dicts/)

## 2026-10-26 · RAG 4일차: 근거로 답하기(6장)와 검색 개선(7장) · Python 보강 1주 1일

- RAG 4일차 오전 6장·오후 7장을 `rag_day4` 키트로 실행하고 강마다 q\_hard 확인(7-4 q\_hard는 남음) → [6장](./rag/06-context-2step-rag-citation/) · [7장](./rag/07-hybrid-search-rerank-rewrite/)
- 6장: 검색됐다 ≠ 답할 수 있다. `chunk_id`로 중복 제거 → `[S1] 제목+본문` → 문자 예산(120·200·300)에 들어가는 근거만 Context. k에서 빠진 근거와 예산에서 빠진 근거를 구분
- `prepare → invoke_model → finish` 2-Step RAG, JSON Schema, Ollama 응답은 JSON 두 겹. `--generate`에서 gemma3가 보류인데 출처를 달아 `validate_answer`가 차단 → LLM 결과는 검사해야 함
- Citation은 `bind_claim`(출처 → 발췌 → URL). "1박당 → 출장 전체" 같은 의미 오류는 `review_meaning`까지만, 판단은 사람. 보류는 무엇이 부족한지 적고 `citations: []`, `insufficient ≠ system_error ≠ invalid_output`
- 7장: BM25는 조사 하나로 결과가 바뀌고(영수증 vs 영수증을), Dense는 상관없는 질문에도 Top-k를 냄. RRF `1/(60+rank)`로 순위를 합치고, Cross-Encoder로 쌍을 다시 매기고, Multi-Query로 q10 `[]` → education@60
- 앞 단계에서 빠진 근거는 RRF·Re-ranking도 못 살림. 중복 제거 4가지(`chunk_id` dict, `setdefault`, `dict.fromkeys`, 문서 다양성) 비교
- Python 보강 1주 1일: 연산자(`/` `//` `%`), 누적 패턴, 중첩 반복, f-string 서식 — q1~q5 통과 → [Python 3장](./python-basics/03-operators-conditionals-loops/)

## 2026-10-21 · RAG 3일차: Vector Store(Qdrant)와 Cloud·FAISS 추가 과제(5장)

- RAG 3일차 오전 5장을 `rag_day3` 키트로 실행하고 강마다 q\_easy·q\_hard까지 확인. 수업 뒤 추가 과제로 5-2·5-3을 **Qdrant Cloud**로, 같은 검색을 **FAISS**로 다시 해 봄 → [5장](./rag/05-vector-store-qdrant/)
- Point = `id + vector + payload`. `uuid5(chunk_id)`라 같은 청크는 항상 같은 ID → Upsert 두 번에도 1개. `chunks[i]`와 `vectors[i]`는 같은 인덱스로 꺼내야 짝이 맞음
- 28개 Upsert 후 current 필터로 Top-3 = 4장 NumPy와 같은 `0.8945 · 0.875 · 0.8444`. 필터는 점수를 바꾸지 않고 **후보 자격**만 정함("8만원인가요?"에서 travel-old 0.9003이 빠짐)
- 다시 청킹하면 청크 ID가 모두 바뀌어 이전 Point가 남음 → `old_ids - new_ids` 삭제(3 → 5 → 2). ANN은 일부만 탐색해서 놓칠 수 있음(겹침 0.5)
- Qdrant Cloud: `:memory:`와 달리 데이터가 남고 **Strict Mode**라 필터 필드에 `create_payload_index`가 필수. 5-2는 `metadata.status`, 5-3은 status·category·start 인덱스 → 결과는 메모리와 같음
- FAISS: `IndexFlatIP`(정규화 벡터라 내적 = 코사인)와 `IndexHNSWFlat`(ANN) 모두 같은 Top-3. 벡터만 저장해서 원문은 `chunks[i]`, 현행 필터는 직접 처리
- 클래스·객체(속성은 `.이름`, 메서드는 `.이름()`), `query_points(...).points`·`count(...).count`처럼 Qdrant 결과는 "상자 → 점으로 꺼내기", `.tolist()`는 JSON으로 보내려고

## 2026-10-20 · RAG 2일차: 청킹(3장)과 임베딩·Dense 검색(4장)

- RAG 2일차(오전 3장·오후 4장)를 `rag_day2` 키트로 실행. 3·4장 강마다 q\_easy·q\_hard까지 풀어 정답 확인 → [3장](./rag/03-chunking-strategies/) · [4장](./rag/04-embedding-dense-retrieval/)
- 청킹: 이동 간격 = `size − overlap`(80/20 → 0·60·120). 겹침을 늘려도 승인 문장 `[54:92]`는 80/20의 어느 청크에도 통째로 없고, 100/20에서만 온전함. 공통 기준은 최적값이 아니라 비교 출발점으로 80/20 `chunks.json`(28개)
- Recursive는 `". "` → `" "` → `""` 순서로 문장 경계부터 자르고, 모델 한도는 문자가 아니라 **토큰**(문자÷토큰 1.41\~1.75). 토큰 50으로 잘라도 `passage:`를 붙이면 51 → 최종 입력을 다시 잼. Truncation은 오류 없이 조용히 조건을 지움
- 문서 구조 청킹: `## 제목`으로 먼저 나누고 `metadata.update`로 원문 정보를 붙인 뒤 `split_documents`로 절 안에서만 다시 자름. metadata의 제목은 임베딩에 자동으로 안 들어감
- 임베딩: 청크 28개 → `(28, 384)`, 정규화했으니 `vectors @ query` = 코사인. **공식을 NumPy 코드로 옮겨 값을 찍어 보니**(mask pooling, `axis`, norm, 코사인) 이해가 빨라짐
- k·threshold: q06은 k=3에서 세 근거 완성, 하한 0.88이면 숙박 금액, 0.90(직접 실험)이면 식비 금액까지 사라짐. 점수 ≠ 답의 존재(매출 목표 질문도 0.7986)
- 기준선: E5 small Hit@3·Recall@3 = 1.0이지만 base와 비교하면 5개 질문의 검색 문서가 다름 → 평균 뒤 질문별 결과와 원문을 같이 봄
- 퀴즈에서 리스트 컴프리헨션 ↔ for문 변환, `setdefault`, `small_rows = {r["question_id"]: r …}`처럼 ID로 짝 맞추기를 정리. 4-2 `main.py`에 넣은 for문이 `cosines`를 리스트로 덮어써 `.tolist()` 오류

## 2026-10-19 · RAG 1일차: RAG 기본 파이프라인(1장)과 문서 준비(2장)

- RAG 1일차(오전 1장·오후 2장) 8개 강의를 `rag_day1` 키트로 실행하고 강마다 q\_easy·q\_hard까지 풀어 정답 확인 → [1장](./rag/01-why-rag-and-basic-pipeline/) · [2장](./rag/02-document-loading-and-cleaning/)
- **검색 성공 ≠ 답변 가능**: `호텔비`는 표현이 달라 검색 실패, `개인 취미`는 검색은 됐지만 문서에 답이 없음 → 원인이 다르니 대응도 다름(임베딩 검색 vs "확인 불가" 안내)
- 역색인은 단어 → 문서 ID 집합. OR = 합집합, AND = 교집합이고, `intersection_update`는 집합을 직접 고치므로 첫 집합을 `set()`으로 복사해야 원본 색인이 안 망가짐. 문서가 바뀌면 인덱스도 다시 만들어야 함
- **오늘 배운 점: 검색 후보와 실제 입력은 다르다.** `retrieve`의 `rows`(후보 3개)와 `build_context`의 `context`/`sources`(예산 260 안에 들어간 2개)를 따로 보고, 출처는 Context에 실제로 들어간 것만 연결
- 문서 예산 = 한도 − 지시문 − 질문·이력 − 출력 예약 − 여유(8192 → 6000). RAG(검색)·Long Context(긴 입력 능력)·CAG(계산 상태 재사용)는 같은 축이 아니고, KV cache는 답변이 아니라 입력 계산을 재사용
- 2장: HTML은 태그 삭제보다 본문 범위 선택이 먼저, PDF 줄바꿈은 페이지 폭 때문. 현행은 게시일이 아니라 `status`로 고르고, 중복 키(version, category, 본문 해시)로 복사본만 빼고 구버전은 유지. 정제는 뜻(금액·부정 표현)을 바꾸지 않음
- JSONL은 한 줄에 객체 하나, 본문 줄바꿈은 `\n`으로 이스케이프돼 한 행 유지. 저장 후 다시 읽어 문법 오류와 스키마 오류를 행 번호와 함께 구분
- 실습 실수: `row`/`rows` 이름 불일치로 다른 검색 결과 사용, `assert`는 반환 문자열 글자까지 비교, `"category"`(글자) vs `category`(변수), `split()` vs `strip()`

## 2026-10-16 · 2차 프로젝트 러브코드 회고: 16유형 분류(BERT)와 LangChain 해설

- 내 담당: 사주·MBTI 커플 16유형 분류 모델(klue/bert-base 축별)과 LangChain 해설 체인·생성 모델 비교. test macro-F1 **0.831** / 정확도 0.858, 해설 규칙 위반 0/24 → [프로젝트 회고](./projects/01-lovecode-couple-type-classifier/)
- 첫 점수 0.079의 원인은 모델이 아니라 **흔들리는 정답**. 판단 기준을 코드(규칙 라벨러)로 고정하고 판단 재료를 텍스트에 빠짐없이 넣자 데이터를 늘릴수록 점수가 오름(0.165 → 0.757)
- 효과 큰 순서: 규칙 라벨 + 데이터 증가 > **어려운 사례 1,200쌍**(0.744 → 0.802) > 축별 분류(0.714 → 0.744). 규제는 과적합만 줄이고 점수는 유지 → 남은 오차는 과적합이 아님
- 120쌍 validation 1위가 1,200쌍 dev에서 3위 → 작은 평가 세트로는 순위를 믿을 수 없어 dev를 따로 두고 test는 1회만 사용
- TF-IDF(0.428)는 조각 개수만 세서 "중요도가 같으면 태그로 비교" 같은 조건을 못 따라 함. LLM에 규칙만 설명하면 축별 0.8 → 네 축 곱 0.41, 예시로 배운 BERT는 0.95⁴ ≈ 0.81
- LangChain: `prompt | model | parser`로 모델 자리만 바꿔 같은 24건·같은 프롬프트로 비교. 반대 극 언급 3/24는 재작성으로 증상을 막고, 프롬프트에서 원인을 고쳐 첫 초안 0/24·비용 −21%
- 발표 중 "잠시 후 다시 시도" 오류의 원인은 같은 IP 10분 5회 요청 제한. 강의실처럼 한 IP를 여럿이 쓰는 환경을 고려해야 함

## 2026-10-07 · 복습 2일차: 모델 선택, 복원과 예측, 생성 호출, API

- 프로젝트 전 복습 수업 2일차(교안 05\~08): step05 모델 선택 → step06 checkpoint 복원·예측 → step07 생성 호출 → step08 체인 → step09 기록·비교 → step10 API까지 모두 실행. 공통 문의 confidence 0.6360으로 교안 값과 일치
- `selected.json`은 가중치가 아니라 "누구의 어느 실험을 무슨 기준으로 골랐는지"의 기록. `max(key=lambda …)`는 동점이면 **목록 앞 후보**(lr2e5)를 남기므로 점수와 동점 처리 기준을 함께 기록
- confidence는 softmax 확률 중 가장 큰 값일 뿐 정답 확률이 아님. 띄어쓰기 한 칸만 달라도 토큰이 달라져 0.7210 vs 0.7126처럼 점수가 바뀜
- 프롬프트에는 `json.dumps(원문)`으로 경계를 표시하고, Ollama는 `ollama run` 없이 서버만 켜져 있으면 `httpx`로 호출. 성공·실패 모두 같은 모양으로 반환하고 형식 검사는 필드·타입만, 내용은 사람이 판단
- step10: 422는 함수 실행 **전** 요청 모델 검사, 502는 뒤쪽 LLM 실패, 200이어도 답의 정확성은 따로 확인. `/compare`는 분류 한 번 + 같은 프롬프트로 두 LLM을 같은 조건에서 비교
- `if __name__ == "__main__":` 밖의 코드는 import될 때도 실행됨 — step 파일에 붙인 퀴즈가 practice08 실행 때 먼저 출력된 원인. 퀴즈는 별도 파일로 분리
- Python 보강 2장: 클래스(`self`, `return` vs `print`), 람다와 `sorted(key=…)`, 데코레이터(`@wrap` = 포장, `@app.get("/")` = 등록)

## 2026-10-06 · 복습 1일차: 데이터 점검, 기준 모델, BERT 분류기 학습

- 프로젝트 전 복습 수업 1일차: `project2-kit`으로 환경 준비(09) → step01\~03(데이터 읽기·점검·TF-IDF 기준 모델) → step04 BERT 학습 2회를 직접 실행. 검증 macro F1이 lr2e5 0.7827→0.9722→1.0, lr5e5 0.9441→1.0→1.0으로 교안 값과 일치
- 트러블슈팅은 원인부터 구분: 명령은 `pyproject.toml`이 있는 폴더에서 실행, 다운로드 타임아웃은 `UV_HTTP_TIMEOUT=300`으로 해결. Traceback은 **맨 아랫줄**(예외 종류와 메시지)부터 읽음
- `Path(__file__).resolve().parents[1]`로 실행 위치와 무관하게 프로젝트 루트를 계산하고, step 파일은 앞 단계 함수를 import해 하나의 파이프라인으로 이어짐
- gradient accumulation: 4배치의 gradient가 각 가중치의 `.grad`에 **더해지므로** loss를 4로 나눠야 큰 배치 1번과 같은 크기가 됨. `optimizer.step()`·`zero_grad()`는 4배치마다 한 번
- checkpoint 저장 조건 `>`와 `>=`의 차이: lr5e5는 epoch 2와 3이 모두 F1 1.0이라 `>`면 **epoch 2**가 남음 — 동점 처리 규칙을 미리 정해 두어야 함

## 2026-10-01 · LangChain 6-2\~10장: Retriever, 대화 기억, 관찰, 실패 대응, 통합 Q&A 앱

- 6-2·6-3강: Retriever는 `str → list[Document]` 계약, 0건도 빈 목록이라는 정상 결과. Prompt에는 문서 목록이 아니라 formatter가 만든 context 문자열을 넣고, `assign`으로 `documents`도 함께 남겨 출처 확인에 씀
- 7장: 모델은 호출마다 기억이 없어서 앱이 `HumanMessage`·`AIMessage`를 session별로 저장했다가 `MessagesPlaceholder`에 **목록**으로 다시 넣음. 현재 질문은 모델 호출 **후에** 답변과 한 쌍으로 저장
- 8장: 답은 `stream()` 반복문 한 곳에서 출력, Callback은 시작·조각·완료·오류를 **관찰만** 함. 토큰 정보가 없으면 0이 아니라 "제공되지 않음", `flush()` 완료 ≠ 원격 조회 가능
- 9장: `stop_after_attempt`는 최초 호출 포함 횟수, Retry는 모델 호출 단계에만 붙이고 내부 재시도와 곱해지지 않게 `max_retries=0`. Fallback은 같은 출력 계약 + `status="degraded"`로 기능 저하를 솔직히 알림
- 10장: 검색은 모델보다 먼저, 구조화 검증은 저장보다 먼저. 검색 0건이면 모델 호출 없이 `not_found`, `sources`는 실제 검색 ID와 `issubset`으로 다시 대조. LangGraph는 반복·재개·사람 승인·영속 상태가 필요할 때만 검토
- 실습: 6\~10장은 이론 분량이 많아 **10장 통합 실습(`starter.py`) TODO 1\~3**만 진행 — Prompt(system → history → human), `history.messages[-4:]`로 `policy.invoke()` 1회, 출처 검증 뒤에만 질문·답변 저장

## 2026-09-30 · LangChain 3\~6-1: LCEL, Runnable 조합, 구조화 출력, Document

- 3장: `prompt | model | parser`는 **연결만** 하고 API 호출은 `invoke()` 때 일어남. 오류가 나면 `dict → ChatPromptValue → AIMessage → str` 경계 중 어디서 자료형이 달라졌는지부터 확인
- 3-2강: `invoke()`는 1건, `batch()`는 리스트(결과도 입력 순서대로 리스트, 입력 수만큼 API 호출), `stream()`은 조각을 반복문으로 받음
- 4장: 앞 결과가 필요하면 Sequence, 같은 입력을 각자 쓰면 Parallel(모델 branch 수만큼 API 호출). `.assign()`은 원본 dict를 보존하며 필드를 추가하고, 서로 의존하는 필드는 assign을 단계별로 나눔
- 5장: `with_structured_output()`으로 Pydantic 객체를 받고, `parser.parse()`는 JSON 해석 → 스키마 검증 두 단계. `parse()` 실패는 `OutputParserException`, `model_validate()` 실패는 `ValidationError`
- 5-3강: 검증 실패 시 수정 요청은 **최대 1회**, 같은 Parser로 재검증하고 실패하면 `None`. 스키마 통과는 형식만 보장하고 내용의 정확성은 보장하지 않음
- 6-1강: 본문은 `page_content`(str), 부가 정보는 `metadata`(dict). 같은 의미는 모든 문서에서 같은 키로, 선택 키는 `.get()`으로 읽음. formatter는 Document를 바꾸지 않고 표시용 문자열만 만듦
- 6-2강(Retriever)·6-3강(retrieval chain)은 10/01에 이어서 진행

## 2026-09-29 · LangChain 기초와 Python 보강 드릴

- LangChain 1-1강: OpenAI SDK 직접 호출은 입력 준비·모델 실행·출력 정리를 한 함수가 모두 맡고, LangChain은 같은 일을 `Prompt → Model → Parser` 세 역할로 나눔 — 모델이 같으므로 답변 품질이 아니라 **코드 구성 방식**이 달라짐
- `model.invoke()`의 반환값은 문자열이 아니라 `AIMessage`이며, 본문만 쓰려면 Parser를 붙여야 함. OpenAI의 `user`와 LangChain의 `human`은 같은 자리
- 선택 기준: 프롬프트가 여러 개인가 / 모델·출력 형식을 교체할 가능성이 있는가 / Retriever·Memory를 연결할 계획인가 — 대부분 "예"면 LangChain, 단발 호출이면 직접 SDK
- LangChain 1-2강: `langchain-core`(공통 규격) / `langchain-openai`(OpenAI 어댑터) / `langchain`(상위 기능) 역할 분리, 설치 이름의 하이픈과 import의 언더스코어 차이, uv `sync --locked --python 3.12` 환경 구성과 `.venv` 인터프리터 선택
- `.env`로 키 분리 + `.gitignore`(`.env`, `.venv/`, `__pycache__/`) — `.gitignore`는 앞으로의 추적만 막을 뿐 이미 올라간 키를 무효화하지 않음
- LangChain 2-1강: `PromptTemplate.format()`은 문자열, `ChatPromptTemplate.format_messages()`는 역할별 메시지 목록을 반환. 중괄호를 문자로 남기려면 `{{ }}`
- LangChain 2-2강: `StrOutputParser`/`CommaSeparatedListOutputParser`/`JsonOutputParser`의 결과 자료형 차이, Parser는 형식을 **강제**하지 않고 `get_format_instructions()`를 Prompt에 넣는 단계가 따로 필요, JSON은 자료형→키→값 순서로 검사
- `langchain_chapter01_starter.ipynb`(같은 사내 질문을 두 방식으로 처리) 확보했으나 TODO 1\~3이 `NotImplementedError` 상태로 **미완료** — 주말로 이월
- Python 기초 드릴 3종 직접 실행: 비교 체이닝과 `True == 1`, `append`/`extend`·`remove`/`pop`의 "값이냐 위치냐" 구분, 리스트 메서드가 제자리 수정이라 `None`을 반환한다는 점, 중첩 반복에서 안쪽 범위를 `len(matrix[i])`로 두어야 안전하다는 점

## 2026-09-23 · 데이터 엔지니어링: Query API, 비동기 호출, API 안정성

- 7-1강: 질문 요청에서 `document_id`와 `context` 중 **하나만** 허용 — 둘 다 오면 무엇을 근거로 답했는지 알 수 없고, 둘 다 없으면 근거 없는 답이 됨(`model_validator`로 검사 → 422)
- 7-1강: `resolve_context()`가 (본문, 출처 목록)을 함께 반환하도록 설계하면 응답의 `sources`를 채우는 코드가 한 줄로 끝남. 프롬프트는 지시문 → `[근거]` → `[질문]` → `[답변]` 순서로 경계를 만들어 조립
- 7-2강: `LLM_MODE` 환경 변수로 mock / external / ollama 전환, **기본값을 mock**으로 두어 키 없이 전체 흐름 검증. 키는 `Authorization: Bearer` header에만, Ollama는 `data["message"]["content"]`에서 본문 추출
- 7-2강: 외부 실패를 그대로 흘리지 않고 422(계약 위반) / 404(문서 없음) / 502(외부 오류·형식 깨짐) / 503(연결 불가)로 우리 API 코드로 변환
- 8-1강: 비동기는 **대기 시간이 겹칠 때만** 빨라짐. `httpx.AsyncClient`를 `async with`로 한 번만 만들어 공유, `response.json()`은 `await` 대상이 아님, `asyncio.gather()`의 결과는 완료 순서가 아니라 **입력 순서**
- 8-2강: `timeout=2.0`은 전체가 아니라 connect/read/write/pool **단계별** 최대 시간. `for attempt in range(2)`는 최초 1회 + 재시도 1회 = 총 2회 호출
- 8-2강: 재시도는 timeout과 5xx만, 4xx(429 포함)는 즉시 실패. `httpx.TimeoutException`이 `RequestError`의 하위 클래스라 **먼저 잡지 않으면 재시도가 사라짐**
- 8-2강: `ExternalServiceError(RuntimeError)`로 좁힌 뒤 경계에서 `HTTPException(502)`로 변환, `@app.middleware("http")`는 `call_next()` 결과를 반드시 반환하고 method·path·status 세 가지만 기록
- LLM 실전 10-1강(밀려 있던 강의를 보강으로 진행): 재시도 계층을 겹치면 SDK 3회 × 앱 3회 × Tool 3회 = 최대 27회까지 늘어남 — retry 책임을 한 계층에만 모으고 `OpenAI(max_retries=0)`로 명시. Full Jitter(`Uniform(0, min(cap, base×2^a))`)와 fallback ladder(기본 모델 → 재시도 → 단순 Prompt → 대체 모델 → 캐시·기능 축소 → 사람)까지 정리

## 2026-09-22 · 데이터 엔지니어링: 정제, FastAPI, Pydantic

- 4강: 정제는 원본을 덮어쓰지 않고 별도 산출물을 만드는 일. 텍스트는 `html.unescape()` → `re.sub(r"<[^>]+>", " ", …)` → `" ".join(split())` 순서를 지켜야 이스케이프된 태그와 붙어 버리는 문장 문제를 함께 해결
- 4강: 중복은 `set`으로 판정하고, `입력 = 정상 + 중복 제외 + 규칙 제외` 등식이 맞는지로 정제 코드를 1차 검증. RAG 문서는 `document_id`/`content`/`metadata` 세 부분으로 고정하고 출처·날짜를 본문에 섞지 않음
- 4강: `make_document_id`는 허용 문자만 남기고 `-`로 치환 → `strip("-")` → `lower()` → `doc-news-001` 형태. 출처가 여럿이면 원본 ID끼리 충돌할 수 있어 출처를 ID에 포함
- 5강: FastAPI는 경로·함수를 **선언**하고 Uvicorn이 포트를 열어 **실행** — 코드에 포트가 없는 이유. 경로는 자원(명사), 동작은 method
- 5강: path(자원 특정) / query(거르거나 자르기) / body(구조화된 입력) 구분, `Query(default=30, ge=5, le=100)`로 규칙을 선언하면 `/openapi.json`에 그대로 노출. 422는 형식 위반(함수 진입 전), 404는 형식은 맞고 자원이 없음
- 6강: `Field(min_length/max_length)`, list 기본값은 `default_factory=list`(가변 기본값 공유 방지), list의 `max_length`는 **원소 수**. `ConfigDict(str_strip_whitespace=True, extra="forbid")`로 공백 차이와 오타 키를 차단
- 6강: `@field_validator(..., mode="before")`는 타입 변환 전 필드 하나, `@model_validator(mode="after")`는 전부 채워진 뒤 모델 전체이며 `self`를 반환해야 함. `ValidationError.errors()`의 `loc`·`type`으로 원인 분류
- 6강: 요청 모델과 응답 모델을 분리하고 `response_model`로 응답 필드를 고정, 201/404/409/422를 구분. 메모리 저장소 `DOCUMENTS`와 보조 인덱스 `SOURCE_INDEX`는 항상 함께 갱신·초기화
- 4\~8강 모두 **강의 교안만 수령**하고 실습 파일이 없어 이론 정리만 진행

## 2026-09-21 · 데이터 수집: 수집 전략, API 호출, 원본 저장

- 1장: 수집 경로(어디서 받는가)와 데이터 형식(어떤 구조인가)을 다른 축으로 구분, 갱신 주기·비용 기준으로 RAG/질문 시점 API/스냅샷 선택, 이용약관→robots.txt→개인정보→저작권→접근·부하 5단계 리스크 게이트
- 1장 실습: 후보 4건을 `choose_route`/`judge_source`/`make_record`로 판단해 경로·상태·근거·확인일을 담은 `collection_plan.json` 생성 — 가능 2건, robots 미확인으로 주의 1건, 개인정보로 제외 1건
- 2장: HTTP 요청·응답 계약, base URL과 endpoint 구분, header/query/body의 역할 차이, 상태 코드별 다음 행동, API 키를 환경 변수로 분리, HTTPX Client에 headers·params·timeout 지정
- 2장 실습: 공개 API(JSONPlaceholder)에 `live` GET 요청으로 상태 200·글 2건 확인, `raise_for_status()` → Content-Type → 리스트/필수 키 순서로 응답 검증, `MockTransport`로 로컬 인증 헤더 연습(공개 클라이언트에는 키 미전달)
- 3장: `has_next` 종료 신호로 page 반복, 429에서 page를 올리지 않고 같은 page 재시도, `append` 대신 `extend`로 전체 목록 병합, 원본(`raw_response.json`)과 가공(`items.json`/`items.csv`) 분리 보존, 로그에는 출처·시각·건수·상태만 남기고 키·개인정보 제외
- 3장 실습은 solution 파일만 확보하고 아직 실행하지 못해 주말로 이월

## 2026-09-14\~18 · 프로젝트(1) 오픈소스 LLM 선정: 부동산 허위매물 탐지 어시스턴트

- 개인 수행. "어떤 LLM을 써야 하는가"에 근거로 답하는 프로젝트 → [프로젝트(1) 회고](./projects/02-open-source-llm-selection/) · [보고서](https://github.com/ysl727727/real-estate-fake-listing-detector)
- 국토교통부 고시 조항으로 매물 광고 위반을 판정하는 어시스턴트 가정, `gemma3:4b` vs `qwen3:4b-instruct-2507-q4_K_M`(4B·Q4_K_M 동일), 10문항 × 2회
- 기준을 실험 전에 확정: 필수 통과(VRAM·License·context·자료 밖 내용 미생성) → 선호 순위(환각 회피 > 정확성 > 속도 > VRAM), 가중치 총점 미사용
- temperature·seed 불일치로 3회 재실험(3차 temp 1 / seed 42 본 집계), 정확성 57.0% vs 80.8% → qwen3 선정. gemma3는 "확인되지 않음"을 "확인되었습니다"로 역독

## 2026-09-11 · LLM 실전 3\~5장: Attention 복습, SFT와 Preference Alignment, LLM API

- 3장 Q·K·V 재정리(causal mask는 `-inf`, 0으로는 부족), 4장 Base → SFT → RLHF(PPO)/DPO, `prompt`·`chosen`·`rejected`와 rubric, reward hacking → [LLM 실전 3\~5장](./llm-practical-foundations/03-attention-alignment-api-policy/)
- SFT는 행동(형식·말투)을 바꾸고 최신 지식은 RAG·Tool이 맞다는 기준
- 5장 Responses API 첫 요청: `model + input → output_text`, 운영에는 `id`·`status`·`usage`, Developer Prompt = 역할·맥락·범위·제약·출력 형식·성공 기준의 작은 계약서

## 2026-09-09\~10 · Logit, 손실 함수, Optimizer (실습 대기)

- 1-1강: logit vs probability 구분, softmax의 max trick(수치 안정성), `axis=-1` 배치 계산, stable log-softmax
- 1-2강: 문제 유형(회귀/이진/다중 분류)별 MSE/BCE/Cross Entropy 선택 기준과 NumPy 구현, `np.clip`으로 BCE의 `log(0)` 방지
- 2-1강: Gradient Descent 갱신식(`θ ← θ − η∇L`)과 선형 모델(`y=wx+b`) 직접 학습, learning rate가 너무 작거나 클 때의 현상 비교
- 2-2강: SGD(현재 gradient만)·Momentum(velocity 누적)·Adam(1차+2차 모멘트) 차이와 같은 문제에서 loss curve 비교
- `chapter01_starter.ipynb`(사내 LLM 출력 채점 통합 실습)를 오늘 시작했으나 TODO 1\~3이 아직 `NotImplementedError` 상태로 미완료 — 주말로 이월

## 2026-09-09\~10 · Prompt Engineering에서 PEFT까지, 텍스트 생성과 Chat Template 이론

- 8강(8-1,8-2,8-4,8-5강): Prompt-only→Prompt-tuning→PEFT→Full Fine-tuning 스펙트럼, Prompt-only baseline 4요소(평가셋/template/schema/metric), LoRA 저랭크 근사(`h=Wx+BAx`)와 `r`/`lora_alpha`/`target_modules`, Prompt-only vs Fine-tuned 공정 비교와 Regression 확인
- 9강(9-1\~9-5강): Forward pass vs `generate()` autoregressive loop, `max_length` vs `max_new_tokens`, Greedy vs Sampling vs Beam, Temperature/Top-k/Top-p, Chat message role(system/user/assistant)과 `apply_chat_template()`/`add_generation_prompt` 디버깅 흐름
- 어제(8·9강) 이론만 정리, 실습 노트북은 아직 없음 — 주말로 이월

## 2026-09-06\~08 · 종합 과제: 기초 수학과 딥러닝 기초

- 기초 수학 종합 과제: 문서 임베딩·Cosine Vector Search, 고유값 분해 기반 PCA, SVD 저랭크 압축, Causal Attention forward+vocabulary softmax/loss+autograd 1-step SGD까지 4문제(공식 20점) 제출 완료
- 딥러닝 기초 종합 과제: 데이터 분할·DataLoader 검사, ImageMLP/CNN 완성, 학습·검증 루프 공정 비교, best checkpoint 저장·복원·재개까지 4단계 + 최종 test·자동 검증 제출 완료
- 지난주 부여, 마감 기한에 맞춰 이번 주(주말+월+화)에 집중 작업 — 이 기간 동안 5·6장 실습을 진행하지 못함
- 정규 강의 실습과 분리해 `assignments/` 폴더에 별도 보관

## 2026-09-06\~08 · 텍스트 분류 Fine-tuning 이론 + 7-1 실습

- 7장(7-1,7-2,7-3,7-5,7-6,7-7,7-8강) 이론 정리: 문제 정의 5요소 → DatasetDict/Stratified Split → Tokenization Mapping/DataCollator → compute_metrics(Accuracy vs Macro-F1) → TrainingArguments/Trainer 6대 부품 → Fine-tuning 실행/Checkpoint 관리 → Error Analysis/리포트까지 전체 파이프라인 흐름
- 7-1 실습만 완료: 텍스트 정규화 후 빈 문장·허용 안 된 label·중복 감사, label 분포/imbalance ratio 계산, train-validation 간 정확 중복+Jaccard 기반 near-duplicate leakage 탐지
- 7-2\~7-8 실습은 과제 마감으로 시간이 부족해 주말(2026-09-12\~13)로 이월

## 2026-09-06\~08 · 사전학습 언어모델과 Hugging Face Hub 이론

- 5장(5-1,5-2,5-4강): 사전학습·LM Objective의 큰 그림, Masked LM(BERT, 양방향 문맥)과 Causal LM(GPT, 왼쪽 문맥) 비교, BERT의 special token·입력 표현 3요소, GPT의 Causal Self-Attention·한 칸 shift·Autoregressive Generation
- 6장(6-1,6-3,6-4,6-5강): Hugging Face Hub 구조와 Model Card 체크리스트, AutoClass의 config 기반 자동 클래스 선택과 Base/Task-specific 출력 차이, Masked Mean Pooling, 모델+tokenizer 저장/재로드 재현성 검증 흐름
- 두 챕터 모두 실습 노트북 없이 이론만 정리, 실습은 주말(2026-09-12\~13)로 이월

## 2026-09-04 · 딥러닝 심화 4강: Transformer 전체 구조

- 4-1\~4-6 이론: Self-Attention(부품) vs Block vs Model, Encoder-only·Decoder-only·Encoder-Decoder, hidden state `[B,L,D]` vs logits → [딥러닝 심화 4강](./deep-learning-advanced/09-transformer-architecture/)
- 위치 정보(Learned·Sinusoidal·RoPE), Causal Mask `triu(diagonal=1)`와 label shift, FFN·Residual·LayerNorm(Pre-Norm, RMSNorm·SwiGLU)
- 학습은 병렬·생성은 순차, Prefill/Decode, KV Cache는 과거 K·V만 저장(메모리 ∝ layers × length × kv_heads)

## Attention과 Multi-Head Attention 실습 (완료)

- Q·K·V projection 함수와 Query별 최상위 Key 찾기, softmax+threshold 기반 관계 리포트 구현
- Scaled Dot-Product Attention 전체 구현(scale → mask → softmax → weighted sum), padding mask와 `[B,T,D]` batch attention까지 확장
- Attention weight를 Value 가중합으로 분해해 context vector 기여도 계산, Shannon entropy로 attention 집중도 측정, 여러 head의 최상위 관계 일치(unanimous) 확인
- `nn.Module` 기반 학습 가능한 `SelfAttention`과 padding mask를 지원하는 `MaskedSelfAttention` 작성 (parameter 수 계산까지 검증)
- `split_heads`/`merge_heads` shape 변환과 `MultiHeadSelfAttention` 전체 구현, GQA의 KV Cache 절감 배수 계산, shape trace 디버거로 첫 번째 계약 위반 지점 탐지
- softmax의 `dim=-1` 이유, 스케일링을 head 분리 전/후 `hidden_size`/`head_dim` 중 무엇으로 하는지, `unsqueeze`가 선택이 아니라 차원 추가라는 점 등 Q&A로 정리
- 오늘 목표(3-1\~3-5)를 모두 완료해 주말로 이월할 항목 없음

## Attention과 Multi-Head Attention 이론

- Q/K/V는 입력에 서로 다른 학습된 projection을 곱한 결과이며, `Q=K=V=X`는 값이 아니라 입력 출처가 같다는 뜻
- `softmax(QKᵀ/√d_k + M)V` 연산 순서(scale → mask → softmax → weighted sum)를 고정 순서로 확인
- mask는 반드시 softmax 이전에 적용해야 확률 행 합이 정확히 1로 유지됨(사후 적용 시 합이 깨짐)
- Padding mask(`[B,L_k]`, 샘플마다 다름)와 Causal mask(`[L_q,L_k]`, `torch.tril()`)의 목적·shape 차이, 라이브러리마다 반대인 boolean 의미 주의
- Multi-Head의 `split_heads`(view+transpose)/`merge_heads`(transpose+contiguous+reshape) 축 변환과, `transpose` 뒤 `contiguous()`가 필요한 이유(메모리 재정렬 없이는 reshape가 불안전)
- `W_O`가 head별 결과를 실제로 섞어주는 유일한 지점이라는 것, Multi-Head일 때만 merge 직후 한 번 사용
- 아직 실습 코드는 작성하지 않아 이론 정리만 완료

## 데이터 스키마 감사와 토큰화 (완료)

- 2-2: `AutoTokenizer` 특수 토큰 인코딩, 즉석 동적 padding(`padding=True`), `BatchEncoding` field·shape·PAD-mask 일치 검증
- 2-3: `DataCollatorWithPadding`으로 나중에 패딩하는 방식, `Dataset`/`DatasetDict.map()`으로 train/validation/test 동일 전처리, split id disjoint(누수 없음) 검증
- 2-1 심화: 작은/큰 vocabulary의 평균 token 수·UNK 수·embedding parameter 수 비교 → 큰 vocabulary가 무조건 좋지 않은 이유
- 2-2 심화: fast tokenizer `offset_mapping`으로 subword-원문 문자 범위 매핑
- 2-3 심화: 원본 token 길이 분포 기반 `max_length` 후보별 절단률 비교, 최소 절단 후보 선택
- 어제 미완료였던 2-2·2-3 기본을 포함해 Chapter 2 전체(기본+심화) 완료, 주말로 이월할 항목 없음

## RNN/LSTM의 한계와 Transformer 등장 배경 (심화)

- 1-1 심화: 긴 문맥·병렬 학습·streaming 조건으로 RNN/LSTM vs Transformer 첫 baseline을 추천하는 규칙 기반 함수, 실제 benchmark를 대체하지 못하는 한계 정리
- 1-2 심화: `sort_keys=True` + `separators=(",", ":")` canonical JSON과 SHA-256 hash로 실험 설정 식별자 생성 → key 순서 무관 동일 hash, `seed` 변경 시 hash 변경 검증
- Chapter 1 전체(기본+심화) 완료

## RNN/LSTM의 한계와 Transformer 등장 배경

- 수동 RNN hidden state 구현(`tanh(token @ W_x + hidden @ W_h)`)으로 순차 의존성을 직접 확인 → 첫 token만 바꿔도 마지막 상태가 달라짐
- RNN 경로 길이(`length-1`)와 Self-Attention 경로 길이(`1`), attention score 원소 수(`length²`)를 나란히 비교 → 길이가 32배가 되면 score 수는 1,024배
- "경로가 짧다"가 "계산량이 항상 작다"를 의미하지 않는다는 점을 수치로 확인
- workflow 체크리스트에서 `Counter`로 누락·중복을 함께 계산하고, 필수 단계 집합에 투영해 순서 오류까지 검증
- classification(`AutoModelForSequenceClassification`, `[B,C]`)과 generation(`AutoModelForCausalLM`, `[B,L,V]`)의 model head·loss·metric·후처리 계약을 분기로 정리

## 데이터 스키마 감사와 토큰화 (일부)

- 뉴스 샘플에서 필수 key 누락·공백 텍스트·중복 ID·허용되지 않은 label을 한 번에 감사하는 함수 작성, 오류가 있어도 모든 행을 검사해 하나의 report로 반환
- `Counter`로 ID 중복과 label 분포를 함께 집계, 허용된 label만 분포에 포함
- greedy longest-match 방식의 toy subword tokenizer 구현 → 시작 위치마다 가장 긴 등록 조각을 우선 선택, 중간 조각에는 `##` prefix, 분해 실패 시 단어 전체를 `[UNK]`로 처리
- `[CLS]`/`[SEP]`를 포함한 전체 token·ID 왕복 확인
- 2-2·2-3은 오늘 완료하지 못해 [주말 실습 백로그](./WEEKEND_PRACTICE_BACKLOG.md)로 이월

## CNN 설계, 학습, 리포트

- grayscale/RGB에 맞춘 `in_channels` 선택과 filter progression으로 Conv block 구성
- dummy 입력을 통과시켜 classifier `in_features`를 자동 계산 → 이미지 크기 변화에 안전
- Tensor 메모리를 `numel() * element_size()`로 계산하고 batch size·CPU/GPU 환경별 변화 확인
- filter 수·kernel size를 바꾼 CNN variant를 같은 batch로 비교하되 one-step loss는 참고용으로만 사용
- MLP baseline과 CNN을 같은 seed·DataLoader generator로 공정 비교 → validation loss 기준 CNN이 우세
- `{**config, **metric}`으로 실험 row 생성, best epoch·loss gap 계산, 리포트 문장 자동 생성
- `nn.Module` 상속 CNN 클래스 작성, `eval()`+`no_grad()`+`softmax`+`argmax`로 사람이 읽을 수 있는 추론 결과 정리

## RNN 시퀀스 모델링과 경사 안정성

- sequence 데이터를 `[batch, seq_len, input_size]`로 구성하고 `nn.RNN`의 `output`/`h_n` shape 해석
- `batch_first=False`일 때 `[seq_len, batch, input_size]`로 permute 필요, 단층 RNN에서 `output[:, -1, :]`와 `h_n[-1]` 값 일치 확인
- `num_layers=2`로 쌓으면 `h_n` 첫 차원이 층 수가 되고 마지막 층(`h_n[-1]`)을 분류기에 사용
- 반복 `tanh` 연산으로 step이 늘어날수록 gradient가 작아지는 경사 소실을 직접 확인
- 전체 파라미터 gradient의 global L2 norm(`sqrt(sum(grad**2))`)으로 학습 신호 크기 모니터링
- `clip_grad_norm_`으로 gradient clipping 적용, clipping 전후 norm 비교로 안정화 효과 확인

## 2026-08-31 · 질문 정리

- `requires_grad`, `ones_like`, `atol`, `/` vs `//` 등 PyTorch 기초 표기 재정리
- `Conv2d` 출력 shape 계산식과 `padding = kernel_size // 2`("same padding") 공식
- MLP는 완전연결이라 파라미터가 입력 크기에 비례해 폭증하지만, CNN은 지역 연결+가중치 공유로 파라미터 수가 고정된다는 차이
- sigmoid/tanh의 기울기 소실 원인과 ReLU의 장단점(Dying ReLU 포함)
- RNN의 `output`/`h_n` shape 차이, `seq_len`과 `hidden_size`가 서로 독립적인 값이라는 점
- 딕셔너리 언패킹 `{**config, **metric}`과 `tensor_mb` 메모리 계산 공식

## 건강과 시간 문제로 미룬 항목

- 10-1·10-2는 건강 문제로 진행하지 못해 완료 처리하지 않음
- 9장 별도 심화는 기본 흐름과 10장 복습 뒤 시간이 남을 때 진행
- 12-4의 `loss_value` 미정의 버그 수정 및 재실행 예정

## 2026-08-27 · 실험 재현성과 결과 관리

- Python·NumPy·PyTorch·CUDA seed와 split·DataLoader generator를 함께 관리
- seed 고정은 재현성을 높이지만 버전·장치·연산이 다르면 완전히 같은 결과를 보장하지 않음
- `config.json`과 epoch metric log로 실험 조건과 결과를 분리해 기록
- model·optimizer의 `state_dict`와 완료 epoch·history를 checkpoint로 구성
- `torch.load()`는 파일을 읽고 `load_state_dict()`는 읽은 값을 객체에 실제로 주입
- `last.pt`는 재개용, `best.pt`는 validation 기준 평가·추론용으로 구분
- 정확한 재개 범위를 완료 epoch 다음 경계로 한정하고 난수·loader generator 상태까지 복원
- 한 번의 실험에서 생긴 config·metrics·checkpoint·plot을 하나의 run directory로 연결

## 2026-08-27 · 질문 정리

- `json.dump()`는 파일 저장, `json.dumps()`는 JSON 문자열 반환
- `indent`는 가독성, `ensure_ascii=False`와 UTF-8은 한글 저장을 위한 설정
- 파일 모드 `w`는 덮어쓰기, `a`는 이어쓰기, `r`은 읽기
- `json_text[:80]`은 저장 전 JSON 문자열의 앞부분만 확인하는 slicing
- `map_location="cpu"`로 GPU checkpoint를 CPU 환경에서 읽는 방법
- `Path.unlink()`와 `shutil.rmtree()`의 파일·폴더 삭제 범위 차이
- `make_exp_dir()`에서 만든 상세 경로를 상위 `Path(root)`로 다시 덮어쓰지 않아야 함

## 2026-08-26 · 데이터 파이프라인

- `Dataset`은 sample 단위 접근, `DataLoader`는 batching과 shuffle을 담당
- transform은 전체 전처리이며 augmentation은 transform의 일부
- train 통계로 모든 split을 정규화해 validation 정보 누수 방지
- `SubsetWithTransform`으로 train augmentation과 validation·test transform 분리
- split용 seed와 shuffle용 seed를 분리해 재현 범위 명확화
- 첫 batch의 shape·dtype·device·finite 값과 forward 출력을 먼저 검사

## 2026-08-26 · End-to-End MLP

- `nn.Module → loss·optimizer → train → validation → metric → history` 연결
- 학습에서는 gradient와 parameter update를 사용하고 검증에서는 `torch.no_grad()` 사용
- batch 평균 Loss에 `y.shape[0]`을 곱해 sample 수 기준 epoch Loss 계산
- validation 중 parameter가 변하지 않는지 epoch마다 감사
- validation Loss로 best epoch를 고르고 test는 최종 한 번만 확인
- 8-8 종합 실습을 완료했지만 8-1\~8-7 개별 흐름은 주말 복습 대상으로 유지

## 질문과 새로 알게 된 점

- `total_loss = seen = 0`: 두 누적 변수를 동시에 0으로 초기화하는 다중 할당
- `torch.enable_grad() if training else torch.no_grad()`: mode에 따른 가변 gradient context
- `valid_unchanged &= condition`: 모든 validation에서 조건이 유지되는지 논리 AND 누적
- `min(range(len(values)), key=values.__getitem__)`: 최솟값 자체가 아닌 index 반환
- `y.shape[0]`: 현재 batch의 실제 sample 수
- `unbiased=False`: 표준편차 계산 시 `N`으로 나누는 설정
- epsilon: 표준화에서 0으로 나누는 오류를 막는 작은 값

## 2026-08-25 · Autograd와 안전한 평가

- 계산 그래프와 Chain Rule, leaf·non-leaf Tensor의 gradient 저장 위치
- `requires_grad`, `backward()`, gradient 누적과 표준 step 순서
- `grad is None`과 값이 0인 gradient의 의미 구분
- `model.eval()`과 `torch.no_grad()`, 학습 Loss 경로와 metric용 `detach()` 구분


## 2026-08-10 · 기초 수학 5\~7장: 텐서 shape, Attention과 Softmax, 역전파

- 6-1 실습: "사내 비밀번호 재설정 방법"에서 "재설정"이 자기 자신 다음으로 "비밀번호"를 참고하는지 진단, `√d_k` scaling으로 표준편차 0.3773 → 0.2178 → [기초 수학 5\~7장](./basic-math/04-tensor-shape-attention-backprop/)
- 3차원 배치에서 `.T`는 모든 축을 뒤집음 → `np.swapaxes(K, -1, -2)`로 마지막 두 축만

## 2026-08-07 · 기초 수학 3·4장: 고유값, PCA, SVD

- 고객×상품(60×40) SVD: 축소형 shape, 완전 복원 오차 7.8e-11, 특이값 = `MᵀM` 고유값의 제곱근 → [기초 수학 3·4장](./basic-math/03-eigen-pca-svd/)
- 랭크 결손 행렬 `RᵀR`의 음수 고유값 18개 → 제곱근 전에 `clip`

## 2026-08-06 · 기초 수학 2장: span, rank, 영공간, Ax = b

- 센서 5개 + 종속 컬럼 2개 = rank 5, 난수 컬럼은 rank 6 → "컬럼 수 ≠ 정보량". 상관 0.876이어도 rank는 안 깎임(다중공선성은 별개) → [기초 수학 2장](./basic-math/02-span-rank-linear-systems/)
- 영공간 벡터로 중복 관계 특정, `solve` vs `inv`, 조건수 5천만 행렬에서 b를 1e-7 바꾸면 해가 0.5 이동

## 2026-08-05 · 기초 수학 1장: 노름, 내적, 코사인 / 파이썬 반복문

- 노름·정규화, 고객 구매 행렬에서 내적 상위는 구매량 큰 고객 → 취향 비교는 코사인 → [기초 수학 1장](./basic-math/01-vectors-norms-dot-cosine/)
- 파이썬 반복문 미니과제 수령(미착수)

## 2026-08-04 · 파이썬 베이직반: 변수, 입출력, 문자열, 조건문

- `input()`은 항상 문자열, 슬라이스 끝은 포함 안 됨, 조건은 위에서부터 하나만 → [Python 보강 0장](./python-basics/00-basic-class-variables-io-strings-conditionals/)
- 삼각형 판정에서 직각 조건을 먼저 둬야 `3 4 5`가 직각삼각형, `bool(input())`은 항상 True
