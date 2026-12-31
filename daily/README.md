# 📅 날짜별 TIL

> 장별 노트(`machine-learning/`, `rag/` …)와 같은 내용을 **하루 단위**로 다시 정리한 버전입니다.
> 파일 하나가 하루이고, 모두 같은 다섯 칸으로 씁니다: **오늘 배운 것 · 왜 중요한가 · 코드/예시 · 헷갈렸던 부분 & 해결 · 내일 더 파볼 것**.
> 자세한 이론·확인 문제는 각 파일 맨 아래의 장별 노트 링크에 있습니다.

- 날짜는 학습 기록과 커밋 날짜를 기준으로 맞췄습니다. 어느 날 배웠는지 나눌 수 없는 경우만 기간으로 묶었습니다(`260814-18`, `260914-18`).
- 8월 초 기초 수학·파이썬, 9/4·9/11, 프로젝트(1)은 공유 드라이브 자료로 보충했습니다.
- 코드/예시 칸에는 직접 작성하거나 실행한 코드만 넣고, 강의 키트 원문은 넣지 않습니다.

## 2026년 12월

| 날짜 | 주제 |
| --- | --- |
| [12-31](./261231.md) | 클라우드 6장 Kubernetes에서 출장 도우미 배포하기 · EKS · 노드 vs 네임스페이스 · 컨텍스트 · `KUBECONFIG` · `auth can-i` · Deployment → ReplicaSet → Pod · ConfigMap · `created` vs `1/1` · 리비전 · Service · 라벨 · EndpointSlice · `port-forward` · `exec` · `X-Request-ID` = `trace_id` · UID · 교체 vs 재시작 |
| [12-30](./261230.md) | 클라우드 5장 Terraform으로 실습 환경 다시 만들기 · `resource` vs `data` · `count` = 남아 있어야 할 대수 · 상태(state) = 장부 · S3 키 · `.tflock` ≠ `.terraform.lock.hcl` · `terraform plan -out` → `apply` · `Saved plan is stale` · 이름 ≠ ID · 제자리 변경 vs `must be replaced` · `phase=cleanup` · `NotFound` · `available` · `AccessDenied` · `AWS_PROFILE` |
| [12-29](./261229.md) | 클라우드 4장 배포할 버전과 접근 권한 관리하기 · ECR 주소(레지스트리 / 저장소 경로 : 태그) · `[]` ≠ `AccessDenied` · `docker tag` vs `docker push` · 태그 vs 다이제스트 · `MATCH` · 서버 역할 · 점검용 경로 거부 · `--pull=never` · `X-Request-ID` = `trace_id` · Python 보강 6주 2회차 바이그램 언어 모델 · `zip(text, text[1:])` · `keepdim=True` · `torch.multinomial` · NLL · 스무딩 |
| [12-24](./261224.md) | 클라우드 3장 출장 도우미를 컨테이너로 실행하기 · `docker buildx build` · `docker run` · `/readyz` · `/ask` 200 · `x-request-id` = `trace_id` · Dockerfile → 이미지 → 컨테이너 · `--rm` · 원본 ZIP의 SHA-256 대조 · 권한 755 · 644 · `127.0.0.1` · HTTP 000 · 종료값 7 · `docker start` 복구 |
| [12-23](./261223.md) | 클라우드 2장 EC2에서 첫 서버 만들고 다시 접속하기 · 같은 VPC의 서브넷 · 보안 그룹 · 인바운드 0 · 아웃바운드 TCP 443(SSM Agent가 먼저 연결) · 규칙 0개 ≠ 조회 거부 · 자원 3개 × 태그 5개 · 3/3 검사 · Session Manager · 세션 종료 · 중지 · 종료 · 인스턴스 ID · 볼륨 ID · SHA-256 대조 |
| [12-22](./261222.md) | AI Agent 8장 Agent 관측, 평가, 안정성 운영 `TraceRecorder`(콜백 · `trace_id`) · task · tools · path 채점 · LLM 심판과 흔들림 · `compare` holdout 회귀 0 + 노출 0 → `advance` · `DeadlineRetryMiddleware` · `SqliteSaver` 재개 · 업무 키 `INSERT OR IGNORE` · `classify` · `request_id` vs `trace_id` · 클라우드 0 · 1장 이미지 vs 컨테이너 · VM · 역할 · 서울 목록(0건 ≠ 403) · `X-Request-ID` = `trace_id` · 중지 vs 종료 · Python 보강 6주 1회차 분류 softmax · 크로스 엔트로피 · `nn.Module` · DataLoader · 과적합 |
| [12-21](./261221.md) | AI Agent 7장 Agent 보안과 권한 통제 `TaskToolFilter`(선택지) vs `ToolGate`(`not_visible` → `no_scope` → `no_access`) · MCP `BookingView` · HTTP 401 · 403 · `PIIMiddleware` `apply_to_tool_results` · stream `tools` 원문 · `public_event` 고르기 · `mask_text` · `AuditLog` 바깥 gate → read → use · `diagnose` · `accept_document` · 가짜 모델 A \~ D · HITL + `external_recipient` · 수업 중 질문 |
| [12-18](./261218.md) | AI Agent 6장 Human-in-the-Loop `HumanInTheLoopMiddleware` · `when=gate`(한도 초과 `>` · 결재 이력) · `interrupt` → `__interrupt__` · checkpointer · `thread_id` = 신청 번호 · 재개하면 노드 처음부터(`describe` 2회) · 창구 `validate_reply`(대기 → 결재자 → 판본 → 형식) · edit 대신 reject + 새 판본 · 원장 키 (신청 번호, 판본) `already_recorded` · 크래시 뒤 `invoke(None)` · 튜터 퀴즈 |
| [12-17](./261217.md) | AI Agent 5장 Supervisor · 위임 도구(담당자를 `@tool`로) · `args_schema` 필드만 새 메시지 · `RouteGuard`(완료 → 필요 → 반복 → 한도) · `verify_report`(원자료 → 보고 → 역할 → ID → 금액) · `UsageMiddleware`(wrap\_model\_call) · 체인 < 단일 < Supervisor · 5강 A2A 참고 · Python 보강 5주 2회차 역전파 계산 그래프 · 배율 · Value 클래스 |
| [12-16](./261216.md) | AI Agent 4장 MCP initialize · tools/list · tools/call · 세션 하나 재사용 · 발견 목록 ≠ 공개 메뉴 · 도구 고르기(LLM · 임베딩 · 점수 분포 · `find_tools`) · `@mcp.tool()` 등록 · `lifespan` → `ctx` · `allow_call` · `read_result` |
| [12-15](./261215.md) | AI Agent 3장 리듀서(교체 · `operator.add` · `add_messages`) · 새 항목만 반환 · 요청마다 빈 목록 · check 노드 + after\_check 라우터 · 권한 → 한도 → 반복 · `recursion_limit` · 체크포인트 · `invoke(None, config)` 재실행 · 요약 비용 · Store는 세션 신원으로 · myagent `graph.py` · Python 보강 5주 1회차 파이토치 텐서 · autograd · 학습 루프 |
| [12-14](./261214.md) | AI Agent 1장 제안 ≠ 실행 · 근거 = 성공한 source · 신원은 `context` · 상한 세 가지와 `stop_reason` · LLM / Chain / RAG / Agent · 2장 스키마 → 권한 → 응답 · id → 재시도 · 도착 횟수 · 미들웨어 훅 자리 · myagent 8개 함수 |

## 2026년 11월

| 날짜 | 주제 |
| --- | --- |
| [11-26](./261126.md) | KANT NEXT 개인과제 복습(RAG RRF · 별칭 질문 변환 / CE 토큰 예산 창 · 멱등성 · 메모리 CRUD / LLMOps 마스킹 한계 · 평가 단계) · 파인튜닝 복습 질문(1-2 토큰 공통 vs p − y는 SFT · 12그룹 × 6유형 · 메타데이터 / messages · 두 번 토큰화 299 / 376 → 77 · DPO [chosen, rejected] 인덱스 · −100 마스킹 SFT · DPO 공통) |
| [11-25](./261125.md) | 파인튜닝 7장 학습 없이 채점 · sha256 지문 · 세 관문 JSON → 계약 → 인용 ID · 형식이 완벽한 오답 · 다섯 결과 × dev 12 · 첫 실패 단계 · 검색 → SFT → API 422 · 200 · 502 · 실패 칸 · 후보 고정 · dev vs test · 코드 펜스 엄격 vs 허용 · 통합 실습 TODO 1\~8 |
| [11-24](./261124.md) | 파인튜닝 6장 DPO 선호쌍 48 · 응답 점수 = log p 합 · reward · margin · −log σ 계산 순서 · 두 번의 마이너스 · β ≠ lr · loss 0인데 chosen 붕괴 · 과잉 보류 0/8의 함정 · 저장 재현 vs 학습 재현 · Python 보강 4주 2회차 경사하강법 |
| [11-23](./261123.md) | 파인튜닝 5장 양자화 = 번호 + scale · `[:, None]` · NF4 16칸 · 4.5 → 4.127비트 · 저장 / 계산 / FP32 층 구분 · prepare → LoRA · 0.5B 메모리 이득 없음 · 복원 · Unsloth · Python 보강 4주 1회차 미분 · 연쇄법칙 |
| [11-20](./261120.md) | 파인튜닝 4장 LoRA h = Wx + (α/r)·BAx · 파라미터 r × (입력 + 출력) · B = 0 첫 기울기 · `LoraConfig` · 어댑터 저장 · 복원 · 병합 · 같은 조건 비교 · 보강 lr 2e-4 · all-linear · 3장 dev 12/12 확인 |
| [11-18](./261118.md) | 파인튜닝 3장 답변 토큰만 손실 · 패딩 세 값 · shift · 전체 가중치 SFT 24갱신 · `StopAtTwelve` · 손실 ≠ 업무 정답 · 체크포인트 재개 12 → 24 · `sft_model` 저장 |
| [11-17](./261117.md) | 파인튜닝 2장 규칙 모범답안 72개 · 답변 경계 299 · 검사 72/72 · 의도한 오류 2/2 · 그룹 분할 48/12/12 · `training_data.zip` · Python 보강 3주 2회차 내적과 행렬곱 |
| [11-16](./261116.md) | 파인튜닝 1장 학습 전 기준 응답 · 토큰 · `p − y` · 형식 ≠ 의미 · 직접 구현 BPE · 템플릿 · train\_step · generate · Python 보강 3주 1회차 NumPy |
| [11-05](./261105.md) | RAG 프로젝트(3) 1일차 데이터 분석 · 해운 Basic 색인 · 문단 800자 청킹 · Naive 검색 Hit / Recall |
| [11-04](./261104.md) | LLMOps 4장 권한·마스킹·출력 검증·보안 평가 · RAG 스타터 파이프라인 복습 · Python 보강 2주 3일 git·Git Flow·GitHub |
| [11-03](./261103.md) | LLMOps 3장 운영 지표·토큰과 지연·피드백·비용 판단 · Python 보강 2주 2일 모듈·예외·pytest·logging |
| [11-02](./261102.md) | LLMOps 2장 Golden Dataset·프롬프트 버전·회귀 판정 · Python 보강 2주 1일 클래스 |

## 2026년 10월

| 날짜 | 주제 |
| --- | --- |
| [10-30](./261030.md) | LLMOps 1장 실행 관측·실패 분류 · CE 복습 · 네트워크 스터디 IP·서브넷팅 |
| [10-28](./261028.md) | Context Engineering 1~4장 · 입력 구성·메모리·토큰 예산·캐시·오염 · Python 보강 1주 3일 |
| [10-27](./261027.md) | RAG 8장 평가 · 9장 고급 RAG · Python 보강 1주 2일 |
| [10-26](./261026.md) | RAG 6장 근거로 답하기 · 7장 검색 개선 · Python 보강 1주 1일 |
| [10-21](./261021.md) | RAG 5장 Qdrant · Qdrant Cloud · FAISS |
| [10-20](./261020.md) | RAG 3장 청킹 · 4장 임베딩·Dense 검색 |
| [10-19](./261019.md) | RAG 1장 기본 파이프라인 · 2장 문서 준비 |
| [10-16](./261016.md) | 2차 프로젝트 러브코드 회고 (10-09 ~ 10-16) |
| [10-07](./261007.md) | 복습 2일차 · Python 보강 2장 (클래스·람다·데코레이터) |
| [10-06](./261006.md) | 복습 1일차 · BERT 학습과 gradient accumulation |
| [10-01](./261001.md) | LangChain 6-2 ~ 10장 · 통합 Q&A 앱 |

## 2026년 9월

| 날짜 | 주제 |
| --- | --- |
| [09-30](./260930.md) | LangChain 3 ~ 6-1 · LCEL · Runnable · 구조화 출력 |
| [09-29](./260929.md) | LangChain 1·2장 · Python 보강 1장 |
| [09-23](./260923.md) | 데이터 엔지니어링 7·8장 · LLM 실전 10장 |
| [09-22](./260922.md) | 데이터 엔지니어링 4 ~ 6장 · 정제·FastAPI·Pydantic |
| [09-21](./260921.md) | 데이터 엔지니어링 1 ~ 3장 · 수집 전략·HTTP·페이지네이션 |
| [09-14 ~ 18](./260914-18.md) | 프로젝트(1) 오픈소스 LLM 선정 (주 단위) |
| [09-11](./260911.md) | LLM 실전 3~5장 · SFT·DPO · Responses API |
| [09-10](./260910.md) | LLM 실전 1장 · Logit·Softmax·손실·Optimizer |
| [09-09](./260909.md) | 딥러닝 심화 7·8장 · PEFT·생성·Chat Template |
| [09-08](./260908.md) | 딥러닝 심화 6장 Fine-tuning · 종합 과제 제출 |
| [09-07](./260907.md) | 딥러닝 심화 4·5장 · BERT vs GPT · Hugging Face Hub |
| [09-04](./260904.md) | 딥러닝 심화 4강 · Transformer 전체 구조 |
| [09-03](./260903.md) | 딥러닝 심화 3장 실습 · Attention·Multi-Head |
| [09-02](./260902.md) | 딥러닝 심화 1장 심화 · 2장 완료 · Attention 이론 |
| [09-01](./260901.md) | 딥러닝 심화 1장 · 2장 2-1 |

## 2026년 8월

| 날짜 | 주제 |
| --- | --- |
| [08-31](./260831.md) | 딥러닝 기초 12장 CNN · 13장 RNN |
| [08-27](./260827.md) | 딥러닝 기초 9장 · 재현성과 Checkpoint |
| [08-26](./260826.md) | 딥러닝 기초 7장 데이터 파이프라인 · 8장 MLP 전체 흐름 |
| [08-25](./260825.md) | 딥러닝 기초 6장 · Autograd |
| [08-24](./260824.md) | 딥러닝 기초 5장 · 손실 함수·Optimizer |
| [08-21](./260821.md) | 딥러닝 기초 4장 · 활성화 함수와 출력층 |
| [08-20](./260820.md) | 딥러닝 기초 2-3 ~ 3-5 · device·MLP |
| [08-19](./260819.md) | 딥러닝 기초 1장 · 2장 앞부분 |
| [08-14 ~ 18](./260814-18.md) | 머신러닝 4·5장 (주 단위) |
| [08-13](./260813.md) | 머신러닝 3장 · 편향-분산과 규제 |
| [08-12](./260812.md) | 머신러닝 2장 · 트리 앙상블 |
| [08-11](./260811.md) | 머신러닝 1장 · 모델 평가와 임계값 |
| [08-10](./260810.md) | 기초 수학 5~7장 · 텐서 shape · Attention · 역전파 |
| [08-07](./260807.md) | 기초 수학 3·4장 · 고유값 · PCA · SVD |
| [08-06](./260806.md) | 기초 수학 2장 · span · rank · Ax = b |
| [08-05](./260805.md) | 기초 수학 1장 · 노름 · 내적 · 코사인 / 파이썬 반복문 |
| [08-04](./260804.md) | 파이썬 베이직반 · 변수 · 입출력 · 문자열 · 조건문 |
