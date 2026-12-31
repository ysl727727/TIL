# 📚 TIL · Private LLM 엔지니어 학습 기록

![KANT](https://img.shields.io/badge/KANT-Private%20LLM%20%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4%20%EA%B3%BC%EC%A0%95-4B32C3?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/ysl727727/TIL?style=flat-square&label=%EB%A7%88%EC%A7%80%EB%A7%89%20%EC%BB%A4%EB%B0%8B&color=2EA44F)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

> KANT Private LLM 엔지니어 교육과정에서 배우고 직접 실험한 내용을 기록합니다.
> 강의 원문을 옮기지 않고, **무엇을 이해했고 코드로 무엇을 확인했는지**를 제 말로 정리합니다.
> 실습은 직접 실행하고 설명할 수 있을 때만 완료로 표시합니다.

## 📌 현재 진행 상황

| 항목 | 내용 |
| --- | --- |
| 현재 단계 | AI Agent — 1장 개요와 동작 구조 · 2장 Tool Calling 기본 구조 · 3장 LangGraph 상태와 실행 제어 · 4장 MCP 연동 · 5장 멀티에이전트 오케스트레이션 · 6장 Human-in-the-Loop · 7장 Agent 보안과 권한 통제 · 8장 Agent 관측, 평가, 안정성 운영 / 클라우드 — 0장 컨테이너 개념 · 1장 AWS 첫 로그인 · 2장 EC2 첫 서버 · 3장 컨테이너로 실행하기 · 4장 ECR로 배포하기 · 5장 Terraform · 6장 Kubernetes |
| 최근 학습 | **2026-12-31** · [클라우드 6장](./cloud/06-kubernetes-eks-deploy/) Kubernetes에서 출장 도우미 배포하기 — 노드 vs 네임스페이스 · `auth can-i` 다섯 줄 · Deployment → ReplicaSet → Pod · `created` ≠ `1/1` · Service vs `port-forward` · `X-Request-ID` = `trace_id` · Pod를 지워도 새 UID로 다시 생김 → [날짜별 TIL](./daily/261231.md) |
| 다음 할 일 | AI Agent 7장 `myagent/guards.py` 1 \~ 4강 · 6장 `myagent/approval.py` 1 \~ 4강 · 5장 `myagent/team.py` 1 \~ 4강 · 4장 `myagent/mcp.py` 채우기 · 3장 `myagent/graph.py` 채점 · 보강 5주 2회차 심화 1 \~ 실무 1 · 5주 1회차 심화 1 \~ 실무 1 · 파인튜닝 6장 `dpo.ipynb` L4 실행 · `dpo_report.json` · `dpo_model.zip` 내려받기 · lr 2e-6 비교 · 6장 통합 실습 · 8장 검증 · 인계 · 보강 4주 2회차 심화 · 3장 `sft_model.zip` 내려받기 · 1장 `manual_reviews` 채우기 · 보강 심화(NumPy 심화 1\~3 · 실무 1, 내적 심화 1\~3) · RAG 프로젝트 Hybrid · Reranker · 3종 비교 · CE 마무리 과제 · RAG 남은 q\_hard(7-4 · 8-4 · 9-2 · 9-3 · 9-4) · Python 보강 q 문제 |
| 밀린 실습 | [주말 실습 백로그](./WEEKEND_PRACTICE_BACKLOG.md)에서 관리 |
| 날짜별 TIL | [`daily/`](./daily/) — 같은 내용을 하루 단위(오늘 배운 것 · 왜 중요한가 · 코드 · 헷갈린 점 · 내일 할 것)로 정리 |
| 목표 | 평가와 운영까지 고려하는 LLM 엔지니어 |

## 🗺️ 학습 로드맵

```mermaid
flowchart LR
    PY[파이썬 베이직] --> BM[기초 수학] --> ML[머신러닝] --> DLB[딥러닝 기초] --> DLA[딥러닝 심화] --> LLM[LLM 실전]
    LLM --> DE[데이터 엔지니어링] --> LC[LangChain] --> RAG[RAG] --> CE[Context Engineering] --> AG[AI Agent] --> OPS[LLMOps·서빙] --> FT[파인튜닝] --> CLD[클라우드]

    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef now fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef next fill:#f3f4f6,stroke:#9ca3af,color:#374151
    class PY,BM,ML,DLB,DLA done
    class LLM,DE,LC,RAG,CE,AG,OPS,FT,CLD now
```

<sub>초록: 이론 진도를 마친 구간 · 노랑: 진행 중 · 회색: 예정 (실습 완료 여부는 아래 목차의 상태를 기준으로 봅니다)</sub>

## 📖 학습 목차

**상태 표시** ✅ 완료 · 🧪 실습 일부 완료 · 📘 이론 정리 · ⏳ 실습 대기 · 📭 실습 자료 없음 · ⬜ 미수강

### 기초 수학 · [`basic-math/`](./basic-math/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./basic-math/01-vectors-norms-dot-cosine/) | 벡터·행렬, 노름과 정규화, 내적과 코사인 유사도, 행렬곱과 선형층 (08-05) | 🧪 1-1·1-2 실습 |
| [2](./basic-math/02-span-rank-linear-systems/) | 선형 변환, span·rank·영공간, `Ax = b`, `solve` vs `inv`, 조건수 (08-06) | 🧪 2-2 완료 · 2-3 일부 |
| [3·4](./basic-math/03-eigen-pca-svd/) | 고유값·PCA, 직교성과 최소제곱, SVD와 저랭크 근사 (08-07) | 🧪 4-1 실습 · PCA 미실행 |
| [5\~7](./basic-math/04-tensor-shape-attention-backprop/) | 텐서 shape, Attention `QKᵀ/√d_k`, Softmax·CE, 미분·역전파 (08-10) | 🧪 6-1 필수 실습 |

### 머신러닝 · [`machine-learning/`](./machine-learning/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./machine-learning/01-model-evaluation/) | 모델 평가와 임계값 선택 — baseline 비교, Recall 정책, test는 마지막 한 번 | ✅ 완료 |
| [2](./machine-learning/02-tree-ensembles/) | 트리 앙상블 — 배깅·랜덤포레스트·부스팅, 후보 모델 비교 | 🧪 2-1 문제 1-1만 완료 |
| [3](./machine-learning/03-bias-variance-regularization/) | 편향·분산 진단과 Ridge·Lasso·ElasticNet 규제 | 📘 이론 정리 |
| [4](./machine-learning/04-class-imbalance-cv-leakage/) | 클래스 불균형, 교차검증 선택, 데이터 누수 방지 | 📘 이론 정리 · ⏳ 4-1·4-2 |
| [5](./machine-learning/05-cv-tuning-end-to-end-pipeline/) | CV 기반 하이퍼파라미터 탐색, End-to-End Pipeline과 스키마 검증 | ✅ 완료 (5-2 심화는 재구현 필요) |

### 딥러닝 기초 · [`deep-learning-basics/`](./deep-learning-basics/)

> 폴더 번호는 올린 순서이고, **장 번호는 강의 기준**입니다. (예: `08-cnn-foundations` = 12장)

| 장 | 주제 | 상태 | 폴더 |
| --- | --- | --- | --- |
| 1\~2 | ML과 DL, 학습 흐름, Tensor dtype·shape·broadcasting, CPU/GPU 디버깅 | ✅ 완료 | [01](./deep-learning-basics/01-pytorch-foundations/) |
| 3 | 퍼셉트론, MLP, `nn.Linear`, flatten, `forward` | ✅ 완료 | [02](./deep-learning-basics/02-mlp-foundations/) |
| 4 | 비선형성, ReLU·Sigmoid·Softmax와 출력층 계약 | ✅ 완료 | [03](./deep-learning-basics/03-activation-output-layers/) |
| 5 | 손실 함수, optimizer, learning rate와 parameter 갱신 | ✅ 완료 (재실행 1건) | [04](./deep-learning-basics/04-loss-optimization-training-loop/) |
| 6\~7 | 계산 그래프·Autograd, Transform·DataLoader·split | 🧪 심화 일부 대기 | [05](./deep-learning-basics/05-autograd-data-pipeline/) |
| 8 | MLP 학습·검증·metric·history 종합 흐름 | 🧪 8-8만 완료 | [06](./deep-learning-basics/06-mlp-training-validation/) |
| 9 | Seed, 로깅, `state_dict`, checkpoint, 재개, 실험 폴더 | 🧪 기본 완료 · 수정 셀 재실행 필요 | [07](./deep-learning-basics/07-experiment-reproducibility/) |
| 10 | 학습 곡선과 과적합·과소적합 진단 | ⬜ 건강 문제로 이월 | — |
| 12 | CNN 설계, 학습 파이프라인, GPU 메모리, MLP-CNN 비교, 실험 리포트 | ✅ 기본 완료 (12-4 수정 필요) | [08](./deep-learning-basics/08-cnn-foundations/) |
| 13 | 시퀀스 데이터, RNN forward shape, 경사 소실과 clipping | ✅ 기본 완료 | [09](./deep-learning-basics/09-rnn-foundations/) |

### 딥러닝 심화 · [`deep-learning-advanced/`](./deep-learning-advanced/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./deep-learning-advanced/01-transformer-motivation/) | RNN/LSTM의 한계와 Transformer 등장 배경, config hash 재현성 | ✅ 완료 |
| [2](./deep-learning-advanced/02-data-schema-and-tokenization/) | 데이터 스키마 감사, subword tokenizer, 동적 padding, offset mapping | ✅ 완료 |
| [3](./deep-learning-advanced/03-attention-and-multihead/) | Q·K·V, Scaled Dot-Product Attention, mask, Multi-Head, GQA KV Cache | ✅ 완료 |
| [4강](./deep-learning-advanced/09-transformer-architecture/) | Transformer 전체 구조 — Encoder·Decoder 계열, 위치 정보, Causal Mask, FFN·Residual·LayerNorm, KV Cache (폴더 09) | 📘 이론 정리 |
| [4](./deep-learning-advanced/04-pretrained-language-models/) | 사전학습 LM — Masked LM(BERT) vs Causal LM(GPT) | 📘 이론 정리 · ⏳ 실습 대기 |
| [5](./deep-learning-advanced/05-huggingface-hub-and-automodel/) | Hugging Face Hub, Model Card, AutoClass, 저장·재로드 재현성 | 📘 이론 정리 · ⏳ 실습 대기 |
| [6](./deep-learning-advanced/06-text-classification-finetuning/) | 텍스트 분류 Fine-tuning — 데이터 감사부터 Trainer, Error Analysis까지 | 🧪 7-1만 실습 완료 |
| [7](./deep-learning-advanced/07-prompt-engineering-and-peft/) | Prompt Engineering → Prompt-tuning → PEFT(LoRA) → Full Fine-tuning | 📘 이론 정리 · 📭 |
| [8](./deep-learning-advanced/08-generation-and-chat-template/) | `generate()`, Greedy·Sampling·Beam, Temperature·Top-k·Top-p, Chat Template | 📘 이론 정리 · 📭 |

### LLM 실전 · [`llm-practical-foundations/`](./llm-practical-foundations/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./llm-practical-foundations/01-logits-softmax-and-optimizers/) | Logit·Softmax 수치 안정성, MSE·BCE·CE, Gradient Descent, SGD·Momentum·Adam | 📘 이론 정리 · ⏳ 실습 TODO 미완 |
| [3\~5](./llm-practical-foundations/03-attention-alignment-api-policy/) | Attention 복습, SFT·RLHF(PPO)·DPO, Responses API와 Developer Prompt | 📘 이론 정리 · 🧪 API 첫 요청 |
| 6\~9 | Few-shot·Self-Consistency, JSON Schema·Pydantic 구조화 출력, Tool Calling, 멀티모달 | ⬜ 미정리 (받은 이론 PDF 본문이 비어 있음) |
| [10](./llm-practical-foundations/10-stable-llm-api-calls/) | 안정적인 LLM API 호출 — 오류 분류, Backoff + Full Jitter, Fallback Ladder (10-1강 보강) | 📘 이론 정리 · 📭 |

### 데이터 엔지니어링 · [`data-engineering/`](./data-engineering/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./data-engineering/01-collection-strategy-and-risk/) | 수집 경로와 데이터 형식, 수집 전 5단계 리스크 게이트 | ✅ 완료 |
| [2](./data-engineering/02-http-and-python-api-calls/) | HTTP 요청·응답 계약, 환경 변수 인증, HTTPX Client, 실패 위치 구분 | ✅ 완료 |
| [3](./data-engineering/03-pagination-and-raw-storage/) | Pagination, 429 재시도, 원본·가공 파일 분리와 수집 로그 | 📘 이론 정리 · ⏳ 실습 대기 |
| [4](./data-engineering/04-data-cleaning-and-rag-documents/) | 데이터 정제 순서와 집계 등식, RAG 문서 계약과 `document_id` | 📘 이론 정리 · 📭 |
| [5](./data-engineering/05-fastapi-server-and-request-response/) | FastAPI·Uvicorn 역할, path·query·body, 404 vs 422, `TestClient` | 📘 이론 정리 · 📭 |
| [6](./data-engineering/06-pydantic-schema-and-document-api/) | Pydantic 스키마, 필드·모델 검증, 요청·응답 모델 분리 | 📘 이론 정리 · 📭 |
| [7](./data-engineering/07-query-api-and-llm-integration/) | Query API 계약, 프롬프트 조립, mock·external·ollama 모드, 502·503 변환 | 📘 이론 정리 · 📭 |
| [8](./data-engineering/08-async-calls-and-stability/) | `async`/`await`, `AsyncClient` 공유, 단계별 timeout, 제한된 재시도 | 📘 이론 정리 · 📭 |

### LangChain · [`langchain/`](./langchain/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./langchain/01-app-structure-and-environment/) | SDK 직접 호출 vs LangChain, Prompt → Model → Parser, uv + Python 3.12 환경 | 📘 이론 정리 · ⏳ 실습 TODO 미완 |
| [2](./langchain/02-prompt-template-and-output-parser/) | `PromptTemplate`·`ChatPromptTemplate`, Str·List·JSON Output Parser | 📘 이론 정리 · 📭 |
| [3](./langchain/03-lcel-pipe-and-execution/) | LCEL pipe 연산자, `invoke`·`batch`·`stream`, 단계별 자료형 디버깅과 체인 재사용 | 📘 이론 정리 |
| [4](./langchain/04-runnable-sequence-parallel-assign/) | `RunnableSequence`·`RunnableParallel`, `RunnablePassthrough`·`RunnableLambda`·`.assign()` | 📘 이론 정리 |
| [5](./langchain/05-structured-output-and-validation/) | Pydantic 스키마와 `with_structured_output()`, Parser 검증과 오류 읽기, 1회 복구 | 📘 이론 정리 |
| [6](./langchain/06-document-and-retriever/) | `Document`·metadata, 키워드 Retriever(`str → list[Document]`), 기본 retrieval chain | 📘 이론 정리 |
| [7](./langchain/07-chat-history-and-session/) | `HumanMessage`·`AIMessage`, session별 history, `MessagesPlaceholder`, Retriever vs history | 📘 이론 정리 |
| [8](./langchain/08-streaming-callback-and-tracing/) | `stream()` 출력, `BaseCallbackHandler` 이벤트, 실행 시간·토큰 기록, Langfuse trace | 📘 이론 정리 |
| [9](./langchain/09-retry-fallback-and-degradation/) | `with_retry`와 예외 유형별 처리, `with_fallbacks`, graceful degradation | 📘 이론 정리 |
| [10](./langchain/10-integrated-document-qa-app/) | 통합 문서 Q&A 앱 설계·구현, 출처 검증, `RunRecord` 관측, LCEL vs LangGraph | 📘 이론 정리 · 🧪 통합 실습 진행 |

### RAG · [`rag/`](./rag/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./rag/01-why-rag-and-basic-pipeline/) | RAG가 필요한 이유, Indexing·Query와 역색인, 2-Step RAG 기준선(검색 후보 vs Context), RAG·Long Context·CAG 선택 | ✅ 완료 |
| [2](./rag/02-document-loading-and-cleaning/) | TXT·HTML·PDF 로딩과 `Document`, 출처 metadata, 중복·Boilerplate 정제, JSONL 저장·검수 | ✅ 완료 |
| [3](./rag/03-chunking-strategies/) | Chunk Size·Overlap, Fixed·Recursive·Token 청킹, Markdown 제목 기반 청킹, 근거 보존 비교와 `chunks.json` | ✅ 완료 |
| [4](./rag/04-embedding-dense-retrieval/) | E5 임베딩·pooling·정규화, 코사인 Top-k, k·threshold, Hit@k·Recall Dense 기준선 | ✅ 완료 |
| [5](./rag/05-vector-store-qdrant/) | Qdrant Point·Collection·Upsert·Query, Metadata Filter, 갱신과 ANN, Qdrant Cloud·FAISS 추가 과제 | ✅ 완료 |
| [6](./rag/06-context-2step-rag-citation/) | Context 구성(`chunk_id` 중복 제거·문자 예산), 2-Step RAG 체인과 `validate_answer`, Citation `bind_claim`, 답변 보류 | ✅ 완료 |
| [7](./rag/07-hybrid-search-rerank-rewrite/) | BM25 vs Dense, Hybrid·RRF, Cross-Encoder Re-ranking, Query Rewrite·Multi-Query | 🧪 진행 (7-4 q\_hard 남음) |
| [8](./rag/08-evaluation-golden-hit-recall-ragas/) | Golden Dataset·dev/test, Hit@k·Recall@k(청크 vs 문서), RAGAS 네 지표(실행까지), BM25·Dense·Hybrid 전후 비교 | 🧪 진행 (8-4 q\_hard 남음) |
| [9](./rag/09-advanced-rag-parent-agentic-graph-multimodal/) | Parent-Child·Context 압축, Agentic RAG 재검색과 종료, GraphRAG(NetworkX·색인 실행), Multimodal·ColPali MaxSim | 🧪 진행 (9-2~9-4 q\_hard·9-4 남음) |
| [10](./rag/10-project-starter-pipeline-review/) | 프로젝트 대비 스타터 파이프라인 복습(자습) — PII·세션·캐시, 쿼리 재작성 vs 후속 질문 풀기, Context와 S 번호, 간접 인젝션·문서 가드, 출력 검증 kind, canary·근거 없는 숫자, 에스컬레이션 route, LLM judge·RAGAS | 📘 정리 |

### Context Engineering · [`context-engineering/`](./context-engineering/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./context-engineering/01-context-types-priority-skills/) | 컨텍스트 종류와 역할 분리(`kind` vs `role`), 출처 표지, 범위 → 유효성 → 관련성 우선순위, Skills | ✅ 완료 |
| [2](./context-engineering/02-short-long-term-memory-mem0/) | 단기·장기 메모리 설계(`decide_memory`, 만료), Mem0 저장·조회·ID로 수정·삭제 | ✅ 완료 |
| [3](./context-engineering/03-token-budget-summary-compression/) | chat template 토큰 세기, 입력 예산과 Sliding Window, 구조화 상태·원문 추출 압축, Map/Reduce | ✅ 완료 |
| [4](./context-engineering/04-prompt-caching-injection-filtering/) | Prompt Caching과 정적 Prefix, 캐시 지표, 컨텍스트 오염·Prompt Injection, 오탐·미탐, 실행 전 도구 검사 | ✅ 완료 |

### AI Agent · [`ai-agent/`](./ai-agent/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./ai-agent/01-agent-overview-loop-stop/) | AI Agent 개요와 동작 구조 — 모델 혼자 vs 도구 에이전트, `bind_tools` 제안 vs `create_agent` 루프, 근거 = 이번 요청 · 성공한 source(`missing` · `unsupported`), `context_schema` 신원 · 도구 안 권한, thread\_id · `unrequested_ids`, 상한 세 가지 · `exit_behavior` · 종료 분류, LLM · Chain · RAG · Agent 비교 · 라우터 | ✅ myagent 1\~4강 |
| [2](./ai-agent/02-tool-calling-schema-access-retry/) | Tool Calling 기본 구조 — `args_schema` · `extra="forbid"` · `runtime` 숨김, scope → 존재 → 관계 권한, `tool_call_id` 짝 · 400 · `verify_reply`, Error → Retry(`TimeoutError`) → CallLimit 훅 자리, 재호출 × 재시도 = 도착 6, 백오프 | ✅ myagent 1\~4강 |
| [3](./ai-agent/03-langgraph-state-routing-memory/) | LangGraph 상태와 실행 제어 — 리듀서(교체 · `operator.add` · `add_messages`) · 새 항목만 반환 · 요청마다 빈 목록, check 노드 + `after_check` 라우터 · `runtime.context`, 권한 → 한도(attempts) → 반복(`call_key`) · `recursion_limit`, 체크포인트 · thread\_id · `invoke(None, snapshot.config)` 재실행, `SummarizationMiddleware` 비용, Store namespace = 세션 사번 | 🧪 수업 코드 · myagent 정답 기준 정리 |
| [4](./ai-agent/04-mcp-client-server/) | MCP 연동 — 클라이언트와 서버: initialize · tools/list · tools/call, `session` + `load_mcp_tools` 기동 1회, 발견 목록 ≠ 공개 메뉴(`TASK_MENUS` · `schema_ok`), 도구 고르기(`LLMToolSelectorMiddleware` · `EmbeddingToolSelector` · 점수 분포 · `find_tools`), `@mcp.tool()` 등록 · `lifespan` → `ctx`, `allow_call` · `can_view` · `read_result` · `amount_for` | 🧪 수업 코드 · myagent 정답 기준 정리 |
| [5](./ai-agent/05-multi-agent-orchestration/) | 멀티에이전트 오케스트레이션 — Supervisor · 위임 도구(담당자를 `@tool`로) · `args_schema` 필드만 새 메시지, `RouteGuard`(`decide_route` 완료 → 필요 → 반복 → 한도 · `in_flight`), `ToolStrategy(WorkerReport)` · `verify_report`(원자료 → 보고 → 역할 → ID → 금액), `UsageMiddleware`(wrap\_model\_call) · 체인 · 단일 · Supervisor 비교, 5강 A2A 참고 | 🧪 수업 코드 1 \~ 4강 · myagent 미작성 |
| [6](./ai-agent/06-human-in-the-loop/) | Human-in-the-Loop — `HumanInTheLoopMiddleware`(after\_model 노드) · 쓰기 도구만 `interrupt_on` · `when=gate`(`needs_review` 초과 `>` · `has_history`), `interrupt` · `__interrupt__` · checkpointer · `thread_id` = 신청 번호 · 재개하면 노드 처음부터 · context 다시 넘기기, 창구 `send_reply` · `validate_reply`(대기 → 결재자 → 판본 → 형식) · edit 대신 reject + 새 판본, 원장 키 (신청 번호, 판본) `ON CONFLICT DO NOTHING` · `already_recorded` · 크래시 뒤 `invoke(None)` | 🧪 수업 코드 1 \~ 4강 · myagent 미작성 |
| [7](./ai-agent/07-security-access-control/) | Agent 보안과 권한 통제 — `TaskToolFilter`(`wrap_model_call` · 선택지만) vs `ToolGate`(`wrap_tool_call` · `not_visible` → `no_scope` → `no_access` → `external_recipient`, 도착 0회), MCP `BookingView` · `contract_guard` · HTTP 401 · 403 · `can_view`, `PIIMiddleware` redact · mask · hash · block · `apply_to_tool_results` · stream `tools` 이벤트 원문, `public_event` 고르기 · `mask_text`, `AuditLog` 바깥 gate → read → use · `diagnose` · 6/10 · 3/6, `search_policy` raw · marked · facts · `accept_document` · 가짜 모델 A \~ D · HITL + 수신자 검사 | 🧪 수업 코드 1 \~ 4강 · myagent 미작성 |
| [8](./ai-agent/08-observability-evaluation-reliability/) | Agent 관측, 평가, 안정성 운영 — `TraceRecorder`(`BaseCallbackHandler` · 재시도는 콜백에만 · `trace_id`로 묶기), task · tools · path 채점(16/24 · 24/24 · 15/24) · LLM 심판과 흔들림, `compare` 회귀 · holdout 회귀 0 + 노출 0 → `advance`, `DeadlineRetryMiddleware`(timeout · 첫 시도 · 30ms 이상) · `ToolErrorMiddleware` 바깥 · `ModelFallbackMiddleware`, `SqliteSaver` + `invoke(None, config)` 재개 · 업무 키 `INSERT OR IGNORE`(`created` · `already_exists` · `key_conflict`), `classify` 원인 분류 · 완료는 원장으로 | 🧪 수업 코드 2 · 5 · 6강 실행 |

### LLMOps · [`llmops/`](./llmops/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./llmops/01-tracing-failure-analysis/) | 실행 관측과 실패 원인 분석 — Langfuse Trace·observation, 완료 ≠ 정답, Trace ID 재조회, 도구 추적과 부모·자식 시간, 실패 판정 순서·`failure_category` | ✅ 완료 (q1\_hard·마무리 과제는 선택) |
| [2](./llmops/02-golden-dataset-prompt-regression/) | 평가 데이터와 변경 전후 검증 — Golden Dataset(dev·holdout), 프롬프트 버전 고정, `evaluate()` 규칙 점수 4개·오류 ≠ 0점, 질문 ID별 회귀 판정 BLOCK·REVIEW | ✅ 완료 (q3·q4\_hard·마무리 과제는 선택) |
| [3](./llmops/03-operational-metrics-cost-feedback/) | 운영 지표 분석과 개선 — 지표별 분모·None ≠ 0, p95와 timeout 장애, 문맥 길이 측정(토큰·지연), Trace 피드백 응답률 vs 긍정 비율, GENERATION 비용·판정 순서 | ✅ 완료 (q1\~q4\_hard 통과) |
| [4](./llmops/04-trust-boundary-privacy-output-security/) | 신뢰 경계와 권한 통제·개인정보 마스킹·출력 검증·보안 평가 — `principal`·`read_ids` 읽기 전 차단, `redact`·`mask_spans`, pydantic `Answer`·출처 범위, 직접·간접 주입과 정상 대조군, `run_tool` 도구 통제 | ✅ 완료 (q2·q3\_hard 통과) |

### 파인튜닝 · [`fine-tuning/`](./fine-tuning/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [1](./fine-tuning/01-baseline-behavior-definition/) | 학습할 행동과 기준 응답 정의 — 지식은 문서로 · 행동은 학습으로, `cases` vs `review_criteria`, SFT · LoRA · QLoRA · DPO 지도, 채팅 템플릿 · 기울기 `p − y`, greedy 기준 응답 8개, 형식 ≠ 의미, `baseline.json` · 직접 구현(BPE · 템플릿 · `train_step` · `generate`) | ✅ 완료 (통합 실습 `manual_reviews` 남음 · 직접 구현 Hard는 선택) |
| [2](./fine-tuning/02-training-data-quality-split/) | 학습 데이터 구성과 품질 검증 — 규칙 함수 모범답안 72개(12그룹 × 6사례), 메타데이터 vs messages, 두 번 토큰화로 답변 경계 299 · 길이 512, `validate_record` 5단계 · 의도한 오류 2/2, 그룹 단위 분할 48/12/12 · SHA-256 · `training_data.zip` | ✅ 완료 |
| [3](./fine-tuning/03-full-sft-and-resume/) | 전체 가중치 SFT와 학습 재개 — `encode_example` labels −100 마스킹(370 = 299 + 71), `collate` 패딩 세 값 · (2, 379), shift는 모델 내부에서 한 번, 전체 = 학습 대상 4.94억 개, `TrainingArguments` 유효 배치 4 · 24갱신 · `StopAtTwelve`, 손실 ≠ 업무 정답, `resume_from_checkpoint` 12 → 24, 체크포인트 vs 추론용 모델 · `sft_model.zip` | ✅ 수업 노트북 (Colab T4 · FP32, ZIP 내려받기 남음) |
| [4](./fine-tuning/04-lora-adapter-restore/) | LoRA 어댑터 학습과 모델 복원 — h = Wx + (α/r)·BAx, W · A · B 모양 · 파라미터 r × (입력 + 출력), B = 0 시작과 첫 기울기, `LoraConfig` · `get_peft_model` · `lora_`만 학습 검사, `save_pretrained` · `PeftModel.from_pretrained` · `allclose` · `merge_and_unload`, `check_comparison_inputs`, 보강 lr 2e-4 · all-linear | ✅ 수업 노트북 · 통합 실습 (Colab T4 · FP32, 보강 설정까지) |
| [5](./fine-tuning/05-qlora-quantization-resources/) | QLoRA 학습과 자원 비교 — 양자화 = 대표값 번호 + scale(2비트 [0, 1, 2, 2, 3] · 오차 0.633), NF4 16칸, 블록 64 · 이중 양자화 4.5 → 4.127비트, 저장 NF4 · 계산 BF16/FP32 · 임베딩 · A · B FP32, `BitsAndBytesConfig` · `prepare_model_for_kbit_training` → `get_peft_model`, 451 → 726 MB, 0.5B LoRA 1.615 vs QLoRA 1.637 GiB, 새 세션 복원, Unsloth | ✅ 수업 노트북 · 통합 실습 (Colab L4) |
| [6](./fine-tuning/06-dpo-preference-optimization/) | DPO 선호 학습과 응답 변화 분석 — chosen + 판단 하나만 틀린 rejected 48쌍(6유형), 응답 점수 = 응답 토큰 log p 합(`response_logps` · mask · scatter\_add), (policy − reference) × β = reward → margin → −log σ, 마이너스 두 번, β ≠ lr, reference 점수 [48, 2] 얼리기 · 24갱신, loss 0.00004인데 chosen logp −73.65 · 형식 2/12 vs 2e-6 12/12, 저장 재현 ≠ 학습 재현 | 📘 수업 · 손실 계산 질문 정리 (`dpo.ipynb` 실행 기록 · 통합 실습 남음) |
| [7](./fine-tuning/07-evaluation-api-connection/) | 모델 성능 평가와 서비스 연결 — 학습 없이 sha256 지문 대조, `inspect_response` 세 관문(`json_object` · `schema_ok` · `citation_ids_ok`) · 형식이 완벽한 오답, 다섯 결과 × dev 12 = 60개 · 첫 실패 단계(SFT만 12/12), 원문 읽기 `criteria_by_type`, 팀 + 낱말 겹침 검색 · 3장 SFT 복원 · `AnswerRequest` 422 · `/answer` 200/502 · 200인데 판단 틀림, 실패 칸 4개 · full\_sft 후보 고정 · `deployment_ready: False`, dev vs test, 코드 펜스 엄격 vs 허용 | ✅ 수업 · 통합 실습 (TODO 1\~8) |

### 클라우드 인프라 · [`cloud/`](./cloud/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [0 · 1](./cloud/01-container-basics-aws-login/) | 컨테이너 개념과 AWS 첫 로그인 — 이미지 vs 컨테이너 · VM · 레이어, 포털 역할 = 콘솔 슬래시 앞, 서울 목록(조회 성공 → 리전 → 조건 · 0건 ≠ 403) · ID · Owner · Team, `/readyz` · `/ask` · `X-Request-ID` = 로그 `trace_id` · 200 ≠ 업무 성공, 세션 종료 · 중지 · 종료와 비용 | 📘 이론 정리 · 0장 설치 확인 |
| [2](./cloud/02-ec2-launch-connect-restart/) | EC2에서 첫 서버 만들고 다시 접속하기 — VPC · 서브넷 · 보안 그룹(인바운드 0 · 아웃바운드 TCP 443) · 규칙 0개 ≠ 조회 거부, 목록 먼저 · 자원 3개 × 태그 5개 · 3/3 검사, Session Manager(SSM Agent가 먼저 연결 · 명령은 셸이 있는 컴퓨터에서), 세션 종료 · 중지 · 종료, 인스턴스 ID · 볼륨 ID · SHA-256 대조 | 📘 이론 정리 · 서버 생성과 접속 실습 |
| [3](./cloud/03-docker-image-ec2-run-recovery/) | 출장 도우미를 컨테이너로 실행하기 — 내 PC에서 빌드 · 실행 · 200 두 번(200 ≠ 예약해도 된다) · `x-request-id` = `trace_id`, Dockerfile → 이미지(콜론) → 컨테이너(하이픈) · `--rm`, 원본 ZIP의 SHA-256 · 권한 755 · 644 · 서버에서 다시 빌드 · 같은 판정, `docker stop` → HTTP 000 · 종료값 7 → `docker start` → 새 추적 ID | 📘 이론 정리 · 내 PC에서 빌드와 실행 실습 |
| [4](./cloud/04-ecr-image-deploy/) | 배포할 버전과 접근 권한 관리하기 — ECR 주소 = 레지스트리 / 저장소 경로 : 태그 · `[]`(0개) ≠ `AccessDenied`(미확인), `docker tag`(PC 안의 이름) vs `docker push` · 태그 vs 다이제스트 · `MATCH`, 서버 역할 · 최소 권한 · 점검용 경로 거부 · 다이제스트로 pull, `--pull=never` · 새 컨테이너 로그의 추적 ID · 복구 ≠ 배포 성공 | 📘 이론 정리 · 내 PC에서 push와 다이제스트 대조 실습 |
| [5](./cloud/05-terraform-plan-apply/) | Terraform으로 실습 환경 다시 만들기 — 콘솔 선택 = `main.tf` 한 줄 · `resource` vs `data` · `count`, 상태(S3)와 `.tflock` · 계획은 주소 · 동작 · 속성 · 숫자 순서로 · `Saved plan is stale`, 이름 ≠ ID · 제자리 변경 vs 교체, `phase=cleanup` 삭제 · `NotFound` · `available` · `AccessDenied` | 📘 이론 정리 · 서버 생성 · 이름 변경 · 삭제 실습 |
| [6](./cloud/06-kubernetes-eks-deploy/) | Kubernetes에서 출장 도우미 배포하기 — EKS · 노드 vs 네임스페이스 · 컨텍스트 · `auth can-i`(yes 3 · no 2), Deployment → ReplicaSet → Pod · ConfigMap 참조 · `created` vs `1/1` · 리비전, Service(라벨 + 준비) · EndpointSlice · `port-forward` vs 팀 안 `exec` · 로그의 추적 ID, Pod 교체 = 새 UID · 재시작과 구별 | 📘 이론 정리 · 배포 · 질문 · Pod 교체 실습 |

### 프로젝트 전 복습 · [`private-llm-review/`](./private-llm-review/)

> 목요일 프로젝트 시작 전, 그동안 배운 내용을 `project2-kit`으로 다시 실행해 보는 복습 수업입니다. 일차 단위로 정리합니다.

| 일차 | 주제 | 상태 |
| --- | --- | --- |
| [1](./private-llm-review/day01-data-baseline-bert/) | 환경 준비, 데이터 읽기·점검, TF-IDF 기준 모델, BERT 분류기 학습과 gradient accumulation | ✅ 완료 |
| [2](./private-llm-review/day02-model-select-generate-api/) | 모델 선택과 동점 처리, checkpoint 복원·예측, 생성 호출, 기록·비교, FastAPI 서버(422·502) | ✅ 완료 |

### 프로젝트 · [`projects/`](./projects/)

| 번호 | 프로젝트 | 내 담당 | 결과 |
| --- | --- | --- | --- |
| [프로젝트(1)](./projects/02-open-source-llm-selection/) | 오픈소스 LLM 선정 — 부동산 허위매물 탐지 어시스턴트 (2026-09-14 ~ 09-18) | 개인 수행: 기준 설계·실험·채점 | qwen3 4B 선정 (정확성 80.8% vs 57.0%) |
| [1](./projects/01-lovecode-couple-type-classifier/) | 러브코드 — 사주·MBTI로 커플 관계 스타일 16유형 분류 + LLM 해설 (2026-10-09 ~ 10-16) | BERT 분류 모델, LangChain 해설·생성 모델 비교 | test macro-F1 0.831, 해설 위반 0/24 |
| [3](./projects/03-rag-qa-service/) | RAG 기반 Q&A 서비스 — 해운 문서 근거 답변, Naive · Hybrid · Reranker 비교 (2026-11-05 ~ 진행 중) | A 데이터 · 검색: PDF 추출 · 청킹 · Qdrant Cloud 색인 · `retrieve()` · 검색 평가 | 🧪 진행 — Naive Hit@5 0.929 · Recall@5 0.564 |

### Python 보강 · [`python-basics/`](./python-basics/)

| 장 | 주제 | 상태 |
| --- | --- | --- |
| [0](./python-basics/00-basic-class-variables-io-strings-conditionals/) | 베이직반 (08-04~05) — 변수·입출력·문자열·조건문, 반복문 미니과제 | 🧪 반복문 미니과제 남음 |
| [1](./python-basics/01-syntax-conditionals-collections/) | 변수·자료형·f-string, 조건문, 리스트·딕셔너리 메서드, 중첩 반복문 | ✅ 완료 |
| [2](./python-basics/02-class-lambda-decorator/) | 클래스·`self`, 람다와 `sorted(key=…)`, 데코레이터, `@app.get("/")` | ✅ 완료 |
| [3](./python-basics/03-operators-conditionals-loops/) | 보강 1주 1일 — 연산자, 조건문, 누적 패턴, 중첩 반복, 내장 함수, f-string 서식 | 🧪 진행 (q6~q10 남음) |
| [4](./python-basics/04-functions-lists-strings-dicts/) | 보강 1주 2일 — 함수 `return`, 기본값·키워드 인자, 슬라이스, 문자열 메서드, 딕셔너리, 두 수의 합, `sorted(key=…)`·`Counter` | 🧪 진행 (q4~q10 남음) |
| [5](./python-basics/05-sorting-binary-search/) | 보강 1주 3일 — 순차·버블 정렬, 이진 탐색, `sorted()`·`bisect` | 📘 이론 정리 · ⏳ 문제 풀이 |
| [6](./python-basics/06-classes/) | 보강 2주 1일 — 함수 인자 `*`·`**` 복습, 클래스·`__init__`·`self`, 던더 메서드, 상속·`super()`, `@dataclass` | 🧪 진행 (q5~q10 남음) |
| [7](./python-basics/07-modules-exceptions-pytest-logging/) | 보강 2주 2일 — 모듈·패키지·`__init__.py`·상대 import, `__name__`, `try/except`·내 예외·`raise`, pytest·`pytest.raises`, logging | 🧪 진행 (응용 1~실무 1 남음) |
| [8](./python-basics/08-git-gitflow-github/) | 보강 2주 3일 — git config, 작업 폴더·스테이지·커밋, Git Flow(main·develop·feature·release·hotfix), reset vs revert, push·PR(base develop)·fork, 충돌 해결 | 🧪 진행 (기초 3·응용 3·심화 1~3 남음) |
| [9](./python-basics/09-numpy-arrays/) | 보강 3주 1회차 — `np.array` 벡터화, shape · axis, 인덱싱 · 마스크 · `np.where`, 브로드캐스팅 · `keepdims`, 평균 · 분산 · 표준편차, softmax · temperature, `default_rng` | 🧪 진행 (심화 1~3 · 실무 1 남음) |
| [10](./python-basics/10-dot-product-matmul/) | 보강 3주 2회차 — 내적, 노름, 곱의 모양, 코사인 유사도, 행렬 × 벡터(행마다 내적), 선형 예측 `X @ w + b` | 🧪 진행 (심화 1~3 남음) |
| [11](./python-basics/11-derivatives-chain-rule/) | 보강 4주 1회차 — 미분 Δy/Δx · 극한, 중앙 차분, 기울기 부호 = 방향, 도함수 규칙(상수 · ax + b · x²), 편미분 · gradient, 연쇄법칙(배율 곱하기), sympy `diff` · `subs` | ✅ 기초 1 \~ 실무 1 풀이 |
| [12](./python-basics/12-gradient-descent/) | 보강 4주 2회차 — 경사하강법 x − lr × 기울기, 학습률 (1 − 2·lr)배 수렴 · 진동 · 발산, 2차원 배열, MSE = w, b의 함수 · 기울기(연쇄법칙), train / test 섞어서 나누기, `minimize` · `LinearRegression`, DPO = 정답이 1인 BCE | 🧪 진행 (기초 1 \~ 응용 3 통과, 심화 1\~3 · 실무 1 선택 남음) |
| [13](./python-basics/13-pytorch-tensor-autograd-training-loop/) | 보강 5주 1회차 — 텐서 · `dim` · `@` 모양 규칙, autograd(`backward` → `.grad`, 쌓임 · `zero_()`, grad\_fn · leaf), `nn.Linear` = `X @ W.T + b` · w는 입력마다 · b는 출력마다, ReLU · `nn.Sequential`, 학습 루프 ① \~ ④ · `no_grad`, 곡선 맞추기, `torch.optim` · Adam | 🧪 진행 (기초 1 \~ 응용 2 통과, 심화 1 \~ 실무 1 선택 남음) |
| [14](./python-basics/14-backprop-computational-graph/) | 보강 5주 2회차 — 계산 그래프, 배율(더하기 1 · 곱하기 상대편 값 · 빼기 · 제곱 2e · ReLU), 입력 기울기 = 출력 기울기 × 배율, 두 번 쓰면 `+=`, Value 클래스(`data` · `grad` · `inputs` · `pass_back` · `backward`), 뉴런 dL/dw = 2ex · dL/db = 2e, 평균, gradient check, `torch.autograd` 비교 | 🧪 진행 (기초 1 \~ 응용 2 통과, 심화 1 \~ 실무 1 선택 남음) |
| [15](./python-basics/15-classification-softmax-mnist/) | 보강 6주 1회차 — 분류: 로짓 · `argmax` · 정확도, softmax(`z.max()` 빼기), 크로스 엔트로피 = 정답 칸 −log 평균 · `F.cross_entropy`에는 로짓 · log K, `nn.Module`, `Dataset` · `DataLoader`(묶음 · 걸음 · 에폭), train / val / test · 과적합 · Dropout · 체크포인트, MNIST | 🧪 기초 1 \~ 응용 2 통과 |
| [16](./python-basics/16-bigram-language-model/) | 보강 6주 2회차 — 바이그램 언어 모델: `stoi` · `itos`, `zip(text, text[1:])`로 글자 쌍 세기, 줄마다 확률로(`keepdim=True`), `torch.multinomial`로 글 만들기, NLL = 정답 확률의 −log 평균 · log(어휘 수), 스무딩, 원-핫 @ W = 한 줄 꺼내기 | 🧪 기초 2 \~ 응용 2 통과 |

### 네트워크 스터디 · [`network-study/`](./network-study/)

> 정규 과정과 별도로 하는 네트워크 스터디("TCP 한 잔 할래요?")예요.

| 회차 | 주제 | 상태 |
| --- | --- | --- |
| [2](./network-study/02-ip-subnetting/) | IP와 IP 주소, IPv4/IPv6, 고정·유동 IP와 DHCP, 서브넷 마스크·CIDR, 서브넷 계산 4단계 (10-30) | 📘 정리 |

### 종합 과제 · [`assignments/`](./assignments/)

정규 강의 실습과 분리해 채점용 과제를 보관합니다.

| 과제 | 내용 | 상태 |
| --- | --- | --- |
| [기초 수학](./assignments/basic-math-assignment/) | 문서 임베딩·Cosine 검색, PCA, SVD 압축, Causal Attention + autograd | ✅ 제출 |
| [딥러닝 기초](./assignments/deep-learning-basic-assignment/) | DataLoader 검사, MLP·CNN 비교, checkpoint 저장·복원·재개 | ✅ 제출 |

## 📝 최근 학습 기록

> 전체 기록은 [LEARNING_LOG.md](./LEARNING_LOG.md)에 날짜순으로 모아 두었습니다.

### 2026-12-31 · 클라우드 6장 Kubernetes에서 출장 도우미 배포하기

- 클라우드 6장(6-1 \~ 6-4) 정리 + 그림 5개 → [날짜별 TIL](./daily/261231.md) · [클라우드 목차](./cloud/) · [6장](./cloud/06-kubernetes-eks-deploy/)
- 실행 명령 대신 "앱 한 개 유지"라는 목표를 파일로 맡긴다. `created`는 접수, `1/1`은 준비, 답이 맞는지는 직접 질문해야 안다
- Pod를 지우면 새 UID의 Pod가 생기고 Deployment · Service · 리비전은 그대로다. PC의 `port-forward`는 사람이 다시 연다

### 2026-12-30 · 클라우드 5장 Terraform으로 실습 환경 다시 만들기

- 클라우드 5장(5-1 \~ 5-3, 5-4의 1 · 2절) 정리 + 그림 5개 → [날짜별 TIL](./daily/261230.md) · [클라우드 목차](./cloud/) · [5장](./cloud/05-terraform-plan-apply/)
- 코드는 원하는 모습, 상태는 실제 ID를 적은 장부, 계획은 그 차이. `count`는 더 만들 수가 아니라 남아 있어야 할 대수다
- 팀 연습 서버를 만들고, 이름만 바꾸고, 지웠다. 바꿀 때마다 새 계획 → 검토 → 적용이고, 같은 서버인지는 이름이 아니라 ID로 본다

### 2026-12-29 · 클라우드 4장 배포할 버전과 접근 권한 관리하기 · Python 보강 6주 2회차

- 클라우드 4장(4-1 \~ 4-4) 정리 + 그림 5개 → [날짜별 TIL](./daily/261229.md) · [클라우드 목차](./cloud/) · [4장](./cloud/04-ecr-image-deploy/)
- 한 번 만든 이미지를 ECR에 올려 그대로 옮긴다. `docker tag`는 내 PC 안의 이름표일 뿐이고, 같은 버전인지는 태그가 아니라 다이제스트로 맞춰 본다
- 서버는 자기 역할로 받는다. 내 경로의 성공과 점검용 경로의 `AccessDenied`를 함께 봐야 하고, 누가 답했는지는 새 컨테이너 로그의 추적 ID로 확인한다
- Python 보강 6주 2회차: 글자 쌍 세기 → 확률표 → 확률대로 뽑기 · NLL · 스무딩 — day14 기초 2 \~ 응용 2 통과 → [Python 16장](./python-basics/16-bigram-language-model/)

### 2026-12-24 · 클라우드 3장 출장 도우미를 컨테이너로 실행하기

- 클라우드 3장(3-1 \~ 3-4) 정리 + 그림 5개 → [날짜별 TIL](./daily/261224.md) · [클라우드 목차](./cloud/) · [3장](./cloud/03-docker-image-ec2-run-recovery/)
- 같은 질문이면 판정은 같아야 하고 추적 ID는 요청마다 달라야 한다. 200은 처리했다는 뜻이고, 판정은 본문에서 읽는다
- 이미지는 환경까지 담은 상자, 컨테이너는 그 상자로 켠 한 번의 실행. `--rm`으로 켜면 멈출 때 컨테이너와 로그가 사라지고 이미지는 남는다
- 서버에는 원본 ZIP을 보내 SHA-256을 대조하고 다시 빌드한다. 복구는 같은 판정과 새 로그까지 보여야 끝

### 2026-12-23 · 클라우드 2장 EC2에서 첫 서버 만들고 다시 접속하기

- 클라우드 2장(2-1 \~ 2-4 · 통합 실습) 정리 + 그림 ①\~⑨ → [날짜별 TIL](./daily/261223.md) · [클라우드 목차](./cloud/) · [2장](./cloud/02-ec2-launch-connect-restart/)
- 인바운드 0개여도 접속된다: SSM Agent가 TCP 443으로 먼저 연결하고 내 명령은 그 연결로 내려온다. 규칙 0개와 조회 거부는 나눠 적는다
- 목록부터 보고 없을 때만 한 대. 인스턴스 · 볼륨 · 네트워크 인터페이스 세 곳에 태그 5개씩, 실행 중 · 3/3 검사 · 접속은 따로 확인
- 세션 종료 ≠ 중지 ≠ 종료(삭제). 껐다 켠 뒤에는 인스턴스 ID → 볼륨 ID → SHA-256 순서로 대조

### 2026-12-22 · AI Agent 8장 Agent 관측, 평가, 안정성 운영 · 클라우드 0 · 1장 · Python 보강 6주 1회차

- AI Agent 8장(lesson01 \~ 06) 정리 + 그림 ①\~⑨ → [날짜별 TIL](./daily/261222.md) · [AI Agent 목차](./ai-agent/) · [8장](./ai-agent/08-observability-evaluation-reliability/)
- 재시도는 콜백 기록에만 남고 `trace_id`로 묶는다. task · tools · path를 따로 채점하고, 배포는 결과를 보기 전에 정한 규칙(holdout 회귀 0 + 노출 0)으로
- 재시도는 조회만 한 번 더(timeout · 첫 시도 · 30ms 이상), 이어 하기는 체크포인트 · 한 번만은 업무 키, 완료는 문장이 아니라 원장으로
- 내 실행: 같은 답인데 LLM 심판 `actionable`이 24/24 → 22/24(C13 · C15). 키트 재판정에서 뒤집힌 바로 그 두 건 → 심판도 흔들린다
- 클라우드 0 · 1장: 이미지 vs 컨테이너 · VM, 역할 · 서울 목록 · 내 서버 확인, 같은 본문도 `X-Request-ID`는 매번 다름, HTTP 200 ≠ 업무 성공 → [0 · 1장](./cloud/01-container-basics-aws-login/)
- Python 보강 6주 1회차: softmax · 크로스 엔트로피 · `nn.Module` · DataLoader · 과적합 — day13 기초 1 \~ 응용 2 통과 → [Python 15장](./python-basics/15-classification-softmax-mnist/)

### 2026-12-21 · AI Agent 7장 Agent 보안과 권한 통제

- AI Agent 7장(lesson01 \~ 04) 정리 + 쉬운 그림 ①\~⑨ → [날짜별 TIL](./daily/261221.md) · [AI Agent 목차](./ai-agent/) · [7장](./ai-agent/07-security-access-control/)
- 필터는 모델의 선택지만 줄이고 실행은 `ToolGate`가 서버 세션으로 판정(숨기기 ≠ 막기), MCP는 공개 필드 · HTTP는 입구 401 · 403
- 모델 입력 · state · stream · 로그는 다른 경로, 로그는 공개 필드만 고르기 · `AuditLog`는 가장 바깥에서 gate → read → use, 판정은 `diagnose`
- 문서는 자료: 출처 · 판본 확인한 `limit_krw`만(facts), 따르는 가짜 모델로 방어 시험, 정당한 발송은 HITL + 수신자 검사

### 2026-12-18 · AI Agent 6장 Human-in-the-Loop

- AI Agent 6장(lesson01 \~ 04) 정리 + 쉬운 그림 ①\~⑨ → [날짜별 TIL](./daily/261218.md) · [AI Agent 목차](./ai-agent/) · [6장](./ai-agent/06-human-in-the-loop/)
- 쓰기 도구만 `interrupt_on`, `when=gate`(한도 초과 `>` 또는 결재 이력)로 멈춤, 재개는 checkpointer + 같은 `thread_id` + context, 멈춘 노드가 처음부터 다시 돎
- 회신은 창구가 대기 → 결재자 → 판본 → 형식 순으로 검사, 금액 수정은 reject + 새 판본, 원장 키 (신청 번호, 판본)로 버튼 두 번 · 크래시 복구에도 한 행
- 튜터 퀴즈: 경계값 · checkpointer · 창구 · `already_recorded`, 함정 보기와 공부 방식(함수 이름 · 반환 문자열 · 비교 연산자)

### 2026-12-17 · AI Agent 5장 멀티에이전트 오케스트레이션 · Python 보강 5주 2회차

- AI Agent 5장(lesson01 \~ 04, 5강 A2A 참고) 정리 + 요청 길 · 미들웨어 훅 통합 그림 → [날짜별 TIL](./daily/261217.md) · [AI Agent 목차](./ai-agent/) · [5장](./ai-agent/05-multi-agent-orchestration/)
- Supervisor는 담당자를 감싼 위임 도구를 받음, 위임 입력은 `args_schema` 필드 하나로 새 메시지, 신원은 `runtime.context` · 권한은 조회 도구 안
- `decide_route`(판정) + `RouteGuard`(`wrap_tool_call` 집행) 완료 → 필요 → 반복 → 한도, `verify_report` 원자료부터 대조, 서브에이전트 토큰은 `UsageMiddleware`(`wrap_model_call`)로 합산(1110 vs 2568)
- Python 보강 5주 2회차: 역전파 손 계산 · 배율 · Value 클래스 — day12 기초 1 \~ 응용 2 통과 → [Python 14장](./python-basics/14-backprop-computational-graph/)

### 2026-12-16 · AI Agent 4장 MCP 연동 — 클라이언트와 서버

- AI Agent 4장(lesson01 \~ 06) 정리 · 4-1 · 4-3 자세히, 나머지 요점 → [날짜별 TIL](./daily/261216.md) · [AI Agent 목차](./ai-agent/) · [4장](./ai-agent/04-mcp-client-server/)
- 백엔드 단어를 식당 비유로: 호스트 = 홀 매니저, 모델 = 손님, 클라이언트 = 직원, 서버 = 주방, stdio = 주문 창구. 서버는 자식 프로세스, stdout은 JSON-RPC 통로라 `print()` 금지
- initialize → tools/list(메뉴판) → tools/call(실행), `session` + `load_mcp_tools` = 기동 1회, `bind_tools`는 전송 0회
- 도구 29개 고르기: llm\_selector 18/18(총 2492토큰) vs embed\_hint 17/18(308토큰), 점수 분포로 문턱(0.84) · `find_tools` · `tool_not_offered`
- `@mcp.tool()`은 등록만 · 신원은 `lifespan` → `ctx`, `handler` 앞 `allow_call`(공개 → 권한 → 인자) · 뒤 `read_result`(오류 → 형식 → 출처, 기준은 요청 주제) · 0원 vs `None`

### 2026-12-15 · AI Agent 3장 LangGraph 상태와 실행 제어 · Python 보강 5주 1회차

- AI Agent 3장(lesson01 \~ 05) 정리 + `myagent/graph.py` 함수 정리 → [날짜별 TIL](./daily/261215.md) · [AI Agent 목차](./ai-agent/) · [3장](./ai-agent/03-langgraph-state-routing-memory/)
- 리듀서는 필드마다 합치는 규칙, 누적 필드는 새 항목만 반환 · 요청마다 빈 목록. check 노드가 `runtime.context`로 판정해 status에 남기고 라우터는 길만. 권한 → 한도 → 반복, 완료는 evidence
- 체크포인트로 같은 결과(G02 권한 · G05 한도)를 trace 첫 차이로 구분하고 그 지점부터 재실행. 요약은 전체 비용 증가 주의, Store 사번은 context에서만
- 질문: `add_messages` vs `operator.add` · ToolMessage · ToolNode vs tools\_condition · thread\_id = 채팅방 · context는 저장 안 되고 매번 넘김
- Python 보강 5주 1회차: 텐서 · autograd · `nn.Linear` · ReLU · 학습 루프 · `torch.optim` — day11 기초 1 \~ 응용 2 통과 → [Python 13장](./python-basics/13-pytorch-tensor-autograd-training-loop/)

### 2026-12-14 · AI Agent 1장 개요와 동작 구조 · 2장 Tool Calling 기본 구조

- AI Agent 1장(lesson00 \~ 04) · 2장(lesson01 \~ 04) 정리 + 강마다 `myagent` 빈 함수 채우기 → [날짜별 TIL](./daily/261214.md) · [AI Agent 목차](./ai-agent/) · [1장](./ai-agent/01-agent-overview-loop-stop/) · [2장](./ai-agent/02-tool-calling-schema-access-retry/)
- 1장: 모델 혼자 2/6 vs 도구 에이전트 6/6, `bind_tools` = 제안만 · `create_agent` = 제안 → 실행 → 재호출, 근거 = 이번 요청 · 성공한 ToolMessage의 source(`missing` · `unsupported`), 세션 3개 같은 제안 · 원장 조회 1 · 0 · 0, 상한 세 가지(`exit_behavior="end"` vs `GraphRecursionError`), 질문 A CHAIN 159토큰 O · AGENT 872토큰 O · RAG X
- 1장 myagent: `cited_sources`(순서 유지 + 중복 제거) → `build_agent`(오류 미들웨어 맨 바깥) · `ask`(context · thread\_id) → `loop_limits` · `stop_reason`(상한 → 근거 → completed) → `answer_chain`
- 2장: 도구 하나 네 관문 · 도착 횟수로 읽기 — 스키마(`extra="forbid"`, 도착 0) → 권한(scope → 존재 → 관계, 호출마다 현재 원장) → 응답 · id(`tool_call_id` 짝, `status` 미전송, `verify_reply` 도착 1) → 재시도(`TimeoutError`만, 최대 3 × 2 = 6)
- 2장 myagent: `make_schema` · `make_tool` → `access_guard`(`@wrap_tool_call`로 도구 밖 권한) → `answer_call` · `pairing_problems`(missing · orphan · duplicate) → `build_retry` · `tool_guards`
- 질문: 미들웨어 순서는 훅 자리별 — Error · Retry는 둘 다 `wrap_tool_call`(Error 바깥), CallLimit는 `after_model`이라 무관, after 계열은 목록 역순. LangChain 소스로 확인

### 2026-11-26 · 개인과제 복습(RAG · CE · LLMOps) · 파인튜닝 복습 질문

- KANT NEXT 개인과제 3개(RAG · Context Engineering · LLMOps)를 다시 보며 생긴 질문 + 파인튜닝 1\~7장 복습 질문 정리 → [날짜별 TIL](./daily/261126.md)
- RAG: RRF는 점수 대신 순위(Σ 1 / (60 + 순위))라 BM25 없이 단어 세기 순위와도 합칠 수 있음. 별칭은 검색용 질문만 정식 명칭으로 바꾸고 생성엔 원래 질문 + 별칭 사전. 점수 0.79 → 0.94지만 Recall은 전후 1.0이라 품질 개선은 미확인
- CE: 창은 턴 수가 아니라 토큰 예산(limit − 384 − 128), 최근 턴부터 붙이다 `break`. `merge_summary`는 `processed_ids`로 멱등, `memory_action` 단기 · 장기 메모리 CRUD
- LLMOps: 마스킹 정규식에 안 맞는 연락처(하이픈 없는 번호 · 국제번호 · 유선)는 모든 기록에 원문 그대로. 평가는 규칙 → LLM-as-judge → 사람 → 운영 피드백, `status="ok"` ≠ `passed`
- 파인튜닝: 1-2 토큰은 전 과정 공통 · p − y는 SFT 손실(DPO는 log p까지만 공유), 72 = 12그룹(팀 규정) × 6유형, 메타데이터 / messages 역할 구분, 두 번 토큰화 299 / 376 → 답변 77, `rewards[0]` = chosen · `[1]` = rejected, −100 마스킹은 SFT · DPO 공통

### 2026-11-25 · 파인튜닝 7일차: 모델 성능 평가와 서비스 연결(7장)

- 파인튜닝 7장 4강 수업 + 통합 실습 TODO 1\~8 정리. 학습 없이 다섯 결과를 같은 dev 12로 채점하고 3장 SFT만 검색 · API에 연결 → [파인튜닝 목차](./fine-tuning/) · [7장](./fine-tuning/07-evaluation-api-connection/)
- 7-1 채점 전 sha256 지문 대조(같은 파일 ≠ 좋은 설정) → 세 관문 `json_object` → `schema_ok` → `citation_ids_ok`. "70,000원은 65,000원 이하"도 세 관문 True = 형식 통과 ≠ 업무 정답
- 7-2 보고서 5개 × dev 12 = 60개를 문항 ID로 정렬 · 질문 · 근거 · 생성 설정 대조, 첫 실패 단계만 세기. 수업자료(L4) 형식 통과 base 0 · full\_sft 12 · lora 0 · qlora 0 · dpo 0(lr 2e-5), 그런데 full\_sft도 over\_limit 오답
- 7-3 `AnswerRequest`(strict · extra forbid → 422) → 팀 + 낱말 겹침 검색 → 3장 SFT 생성 → 출력 검사(200 / 502). 80,000원 질문은 200인데 판단 틀림, 통신비는 보류로 맞음
- 7-4 실패 칸(형식 · 검색 · 업무 판단 · 운영) → full\_sft 후보 고정 · `deployment_ready: False` · `test_used: False` → `evaluation_report.json` · `candidate_manifest.json`
- 질문: dev = 개발용(모의고사) · train 48 / dev 12 / test 12 팀 단위 분할, 코드 펜스를 벗기려면 result가 아니라 입력을 바꾸고 엄격 · 허용 점수를 따로(base 0 → 9, lora 0 → 10)
- 통합 실습: `json.loads(raw)` · `schema_ok = True` · `issubset` / 숙박 낱말(숙박 · 예약 · 방) · 팀 필터 · id · text만 / `retrieve_documents` · `generate(model, row)`. "숙박" 하나만 보면 API 질문을 놓침

### 2026-11-24 · 파인튜닝 6일차: DPO 선호 학습과 응답 변화 분석(6장) · Python 보강 4주 2회차

- 파인튜닝 6장 4강 수업 + W&B 보강 정리. `response_logps` · `dpo_terms`와 손실 식 −log σ(m)을 한 줄씩 질문해서 뜯어봄 → [파인튜닝 목차](./fine-tuning/) · [6장](./fine-tuning/06-dpo-preference-optimization/)
- 6-1 같은 질문 · 같은 규정에 chosen + 판단 하나만 틀린 rejected → train 48행 = 48쌍(6유형 × 8). 과잉 보류와 근거 없는 단정을 둘 다
- 6-2 계산 순서: CE로 토큰 log p 꺼내기 → 응답별 합 → (policy − reference) × β = reward → chosen − rejected = margin → σ → −log = loss. 시작 0.6931(ln 2). 마이너스 두 번(CE 되돌리기 · 손실로 뒤집기), β 0.1(채점 기준) ≠ lr 2e-5(보폭)
- 6-3 reference는 학습 전 SFT 점수 [48, 2]를 숫자로 얼림 · 4쌍마다 1번 = 24갱신 · 16초 · 4.49 GiB(슬라이드)
- 6-4 lr 2e-5: loss 0.00004 · margin 48/48 양수인데 chosen logp −0.44 → −73.65 · dev 형식 2/12, "과잉 보류 0/8"은 못 읽어서 0. lr 2e-6이면 chosen 유지 · 12/12. 저장 재로딩은 정확, 학습 재현은 흔들림
- 질문: SFT · DPO(무엇을) vs 풀 · LoRA · QLoRA(어디를) 두 축, LoRA DPO는 어댑터 끄면 reference, 열이 필요 없는 이유(scatter\_add), mask 이름의 함정, 이어 학습 · 재개 · 재학습
- `dpo.ipynb` Colab 실행 결과 · 통합 실습은 아직 기록 안 함 (받은 `sft_model.zip`이 BF16이라 L4)
- Python 보강 4주 2회차: 경사하강법 x − lr × 기울기 · 학습률 수렴 · 진동 · 발산 · 2차원 · MSE와 w, b 기울기 · train / test · minimize · LinearRegression — day10 기초 1 \~ 응용 3 통과 → [Python 12장](./python-basics/12-gradient-descent/)

### 2026-11-23 · 파인튜닝 5일차: QLoRA 학습과 자원 비교(5장) · Python 보강 4주 1회차

- 파인튜닝 5장 4강 수업 + 통합 실습 · 추가 실습(Unsloth) 정리. 5-1 양자화 코드를 집중적으로 질문해서 뜯어봄 → [파인튜닝 목차](./fine-tuning/) · [5장](./fine-tuning/05-qlora-quantization-resources/)
- 5-1 양자화 = 가까운 대표값의 **번호 + scale** 저장: 2비트 예제 번호 [0, 1, 2, 2, 3] · 최대 오차 0.633, 4비트로 바꾸면 균등 0.1 · NF4 0.146(값이 바깥쪽이라). 64개마다 FP32 scale 4.5비트 → 이중 양자화(scale 8비트 + 256개마다 기준값) 4.127비트
- 저장 NF4(`uint8` 상자) · 계산 BF16/FP32 · 임베딩 · Norm · A · B는 FP32. 양자화는 고정 가중치 저장, LoRA는 기울기 · AdamW 상태를 줄임
- 5-2 `BitsAndBytesConfig` → `prepare_model_for_kbit_training` → `get_peft_model`(순서 반대면 A · B도 얼어요). 451 MB → 726 MB, 늘어난 양의 272 MB가 FP32 임베딩. 슬라이드 dev 1.0459 → 0.9745
- 5-3 슬라이드 0.5B: LoRA 1.615 GiB · 18.5초 vs QLoRA 1.637 GiB · 25.3초, 형식 둘 다 0/12(실패 이유는 다름). 추가 실습 L4 실측: 4B QLoRA −41%, 14B는 QLoRA만 들어감
- 5-4 같은 revision NF4 + 같은 prepare + `is_trainable=False`로 복원 → logits atol 1e-4 · 원문 일치. ZIP엔 어댑터 · 보고서만
- 사이드 질문: 임베딩을 FP32로 키우는 건 양자화 오차 보정이 아니라 학습 중 수치 안정성 때문. Unsloth는 새 학습법이 아니라 LoRA · QLoRA 가속 도구
- 받은 4장 `lora_report.json`은 L4 · BF16 → T4에서 돌리면 셀 14에서 멈춤. 그래서 `qlora.ipynb` · 통합 실습은 Colab L4로 실행 · 결과 ZIP 내려받음
- Python 보강 4주 1회차: 미분 Δy/Δx · 중앙 차분 · 기울기 부호 = 방향 · 도함수 규칙 · 편미분 · 연쇄법칙 · sympy — day9 기초 1 \~ 실무 1 풀이 → [Python 11장](./python-basics/11-derivatives-chain-rule/)

### 2026-11-20 · 파인튜닝 4일차: LoRA 어댑터 학습과 모델 복원(4장)

- 파인튜닝 4장 4강을 Colab Tesla T4(FP32, transformers 5.22.2 · peft 0.21.2 · accelerate 1.15.0)로 실행. 2장 `training_data.zip` + 3장 `sft_report.json`을 올려 같은 데이터 · 같은 조건인지 대조 → [파인튜닝 목차](./fine-tuning/) · [4장](./fine-tuning/04-lora-adapter-restore/)
- 4-1 h = Wx + (α/r)·B(Ax): W (m, n) · A (r, n) · B (m, r), 작은 예제 두 경로의 합 [3, 0] = 병합한 W. 파라미터 = r × (입력 + 출력) → q · v r 8에 540,672개(0.11%)
- 4-2 B = 0에서 시작 → 첫 기울기는 B에만(A 0 · B [−2, 2]), `LoraConfig`(r 8 · α 16) · `get_peft_model` → 학습 대상은 `lora_` 이름뿐 · 학습 뒤 W 그대로 · B ≠ 0
- 4-3 `save_pretrained`로 어댑터만 저장 → 같은 기반 + `PeftModel.from_pretrained` → logits 오차 0.0 · 원문 일치, FP32 `merge_and_unload` 오차 6.39e-05 (수치 확인 ≠ 품질)
- 4-4 같은 lr 2e-5에선 LoRA가 안 움직임(내 실행 dev 0.9167 → 0.8466, 슬라이드 형식 0/12). 보강 lr 2e-4 + all-linear(4,399,104개)로 dev 0.0140 · 형식 12/12, 다만 "한도와 같으므로"처럼 이유가 틀린 문장
- 3장 `sft_report.json` 확인: 내 FP32 전체 SFT는 dev 형식 12/12 · 판단 12/12(슬라이드 BF16 10/12), 최고 메모리 9.23 GiB
- 남은 것: `lora_report.json` config를 실제 설정(2e-4 · all-linear)으로 고치고 `lora_adapter/`와 함께 내려받기, 통합 실습 TODO 1\~8

### 2026-11-18 · 파인튜닝 3일차: 전체 가중치 SFT와 학습 재개(3장)

- 파인튜닝 3장 4강을 Colab Tesla T4(BF16 미지원 → FP32, transformers 5.22.2 · 재시작 후 확인)로 끝까지 실행. 처음으로 가중치를 바꾼 날 → [파인튜닝 목차](./fine-tuning/) · [3장](./fine-tuning/03-full-sft-and-resume/)
- 3-1 `encode_example`: 두 번 토큰화 → EOS까지 자르고 뒤 `\n`만 버림 → labels = −100 × 299 + 답변 · EOS 71 (입력 370). `collate`는 input pad ID / attention 0 / labels −100으로 (2, 379), toy loss `logits[:, :-1]` ↔ `labels[:, 1:]` = log 6
- 3-2 전체 = 학습 대상 494,032,768, 학습 전 dev 12문항 응답 · 가중치 표본 256개 보관, `TrainingArguments` 유효 배치 4 · 24갱신(2 epoch) · `StopAtTwelve`로 12에서 멈춤 → `checkpoint-12`
- 3-3 dev loss 0.9167 → 0.0158(12갱신), train은 구간 평균 · dev는 한 번 계산, grad\_norm은 NaN · 폭증만. 슬라이드(BF16)는 dev 0.0049인데 over\_limit 2문항 틀림 → **손실 ≠ 업무 정답**
- 3-4 `resume_from_checkpoint`로 12 → 24, 최종 dev loss 0.000303, 표본 256/256 변화(FP32라 BF16 24/256보다 많음), 관찰 문항 policy01-over\_limit은 내 실행에서 "초과 → 서면 승인"으로 맞음, 저장 전후 같은 응답 True
- 사이드 질문: −100 vs 슬라이싱 vs attention 0, teacher forcing · exposure bias, SDPA, gradient checkpointing ≠ 학습 체크포인트, `eval_steps` = 16문항마다, 체크포인트 vs 추론용 모델
- 남은 것: `ARCHIVE_FOLDER`로 `sft_model.zip` · `sft_report.json` 내려받기, dev 12문항 학습 전후 원문 비교

### 2026-11-17 · 파인튜닝 2일차: 학습 데이터 구성과 품질 검증(2장) · Python 보강 3주 2회차

- 파인튜닝 2장 4강을 Colab CPU로 실행(토크나이저만, 가중치는 안 불러옴)하고, 로컬(transformers 5.22.2)에서 다시 돌려 JSONL 해시까지 슬라이드와 일치 → [파인튜닝 목차](./fine-tuning/) · [2장](./fine-tuning/02-training-data-quality-split/)
- 2-1 규정 12그룹 × 사례 6종 = 72개, 정답은 `reference_answer` 규칙 함수가 만든다(모델 출력 복사 X). `below` · `irrelevant` 추가로 "문서가 있다 ≠ 답할 수 있다"
- 2-2 메타데이터(`id` · `group_id` · `case_type`)와 messages 분리, 두 번 토큰화 299 / 376 → `full_ids[:299] == prompt_ids` assert, 답변 77개, 길이 257\~380 ≤ 512(넘으면 자르지 않고 멈춤)
- 2-3 `validate_record` 5단계 72/72 통과, 일부러 틀린 복사본 2/2 탐지(검사 함수의 테스트), `copy.deepcopy`로 원본 보호
- 2-4 행이 아니라 그룹으로: 정렬 → `random.Random(42)` → 8/2/2그룹 = 48/12/12행, 겹침 0, JSONL · `dataset_info.json` · SHA-256 · `training_data.zip`
- Colab에서 transformers가 5.22.1로 찍힘(설치 뒤 재시작 안 함) → 결과는 같았지만 3장부터는 설치 → 재시작 → 버전 확인
- Python 보강 3주 2회차: 내적 · norm · 코사인 유사도 · 행렬 × 벡터(행마다 내적) · `X @ w + b` — 기초 1\~3 · 응용 1\~3 통과 → [Python 10장](./python-basics/10-dot-product-matmul/)

### 2026-11-16 · 파인튜닝 1일차: 학습할 행동과 기준 응답 정의(1장) · Python 보강 3주 1회차

- 파인튜닝 1장 4강을 Colab CPU(transformers 5.22.2, Qwen2.5-0.5B-Instruct revision 고정)로 실행. 수업 노트북 · 통합 실습 TODO 1\~8 · 직접 구현 Easy 4개 통과 → [파인튜닝 목차](./fine-tuning/) · [1장](./fine-tuning/01-baseline-behavior-definition/)
- 지식(금액)은 문서로, 행동(근거 읽기 · JSON · 보류)은 학습으로. `cases`는 모델로 · `review_criteria`는 사람에게(정답 누수 방지). SFT · DPO = 학습 목표, LoRA · QLoRA = 학습 대상
- 채팅 템플릿 input\_ids (1, 289), 세 점수 예제 기울기 `p − y` = [0.333, 0.333, −0.667], 확률 0.333 → 0.403 · 손실 1.099 → 0.909, `backward` ≠ `step`
- greedy · 192토큰으로 응답 8개: 전부 `json_object` 실패(앞말 · 코드 펜스 · `answered` 한 단어), simple/updated 잘림, 형식 0/4 · 0/4, 의미도 전부 틀림 → 학습할 행동 · `baseline.json`
- 통합 실습에서 `ensure_ascii=False`를 빼먹어 생성이 엉망 → 자기 점검은 통과(검사 통과 ≠ 모델이 받은 입력). 고친 뒤 수업 노트북과 같은 응답 재현
- 직접 구현: BPE("숙박비 지원 한도" 1토큰 · "통신비" 9바이트), 템플릿, `train_step` 손실 2.178 → 0.371, greedy "이하 → 승인 필요"(손실이 낮다 ≠ 업무 판단이 맞다)
- Python 보강 3주 1회차: NumPy 벡터화 · shape · axis · 마스크 · 브로드캐스팅 · 분산 · softmax — 기초 1\~3 · 응용 1\~3 통과 → [Python 9장](./python-basics/09-numpy-arrays/)

## 📂 폴더 구조

<details>
<summary>펼쳐 보기</summary>

```text
TIL/
├── README.md                      # 목차 (이 문서)
├── LEARNING_LOG.md                # 전체 학습 기록
├── WEEKEND_PRACTICE_BACKLOG.md    # 밀린 실습과 주말 계획
├── daily/                         # 날짜별 TIL (YYMMDD.md)
├── basic-math/                    # 기초 수학 1~7장
├── machine-learning/              # 1~5장
├── deep-learning-basics/          # 강의 1~9, 12, 13장
├── deep-learning-advanced/        # 1~8장 + 4강 Transformer
├── llm-practical-foundations/     # 1~5장, 10장
├── data-engineering/              # 1~8장
├── langchain/                     # 1~10장
├── rag/                           # 1~9장 + 10 프로젝트 대비 복습
├── context-engineering/           # 1~4장
├── ai-agent/                      # 1~8장
├── llmops/                        # 1~4장
├── fine-tuning/                   # 1~7장
├── cloud/                         # 0~6장
├── private-llm-review/            # 프로젝트 전 복습 (일차별)
├── projects/                      # 팀 프로젝트 회고
├── python-basics/                 # Python 보강
├── network-study/                 # 네트워크 스터디 (회차별)
└── assignments/                   # 채점용 종합 과제
```

각 장 폴더는 같은 규칙을 따릅니다.

```text
NN-주제-kebab-case/
├── README.md               # 학습 목표 · 실습 파일 · 핵심 이론 · 질문과 새로 알게 된 점
├── NN-topic-basic.ipynb    # 기본 실습 (있을 때만)
├── NN-topic-advanced.ipynb # 심화 실습 (있을 때만)
└── requirements.txt        # 실행 환경 (실습이 있을 때만)
```

실습 파일을 받지 못한 장은 `README.md`만 둡니다.

</details>

## 🧭 기록 원칙

- 교육자료 원본(강의 PDF, 확인문제) 대신 직접 작성한 코드와 해석만 공개합니다.
- 실행 환경, 데이터, random seed와 평가 지표를 기록합니다.
- 성공한 결과뿐 아니라 오류와 개선 방향도 남깁니다.
- 실행 기록이 없는 실습은 완료로 표시하지 않습니다.
- API key, 개인정보, 사용 권한이 불분명한 데이터는 올리지 않습니다.
- 폴더·파일 이름은 영어, 본문은 한국어로 씁니다. 기술 용어는 원어를 그대로 씁니다.
