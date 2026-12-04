---
title: TF-Agent LangGraph 기능
date: 2026-12-04
type: 기술문서
project: AI-TF
status: 진행중
category: 에이전트 런타임
assignee:
  - 안재경
tags: []
---

# TF-Agent LangGraph 기능

## 📋 개요

| 항목 | 내용 |
|:--|:--|
| **대상 시스템** | 로컬 LLM(Ollama) 기반 에이전트 런타임 |
| **적용 범위** | 에이전트 런타임 |
| **관련 모듈** | `agent-runtime/app/graph.py`, `agent-runtime/app/main.py` |

> LangGraph가 제공하는 전체 기능을 카테고리별로 정리한 카탈로그. 에이전트 런타임에 무엇을 추가/제외할지 범위를 정하기 위한 참고용.

## 🎯 배경 및 요구사항

`local-llm-webui` 프로젝트의 로컬 LLM(Ollama)에 LangGraph 기반 에이전트 런타임을 붙이는 작업([[../01_Tasks/로컬 LLM 에이전트 런타임(LangGraph) 연동|관련 작업 문서]])을 진행하면서, "전체 기능을 추가하고 불필요한 것을 제거"하는 방향으로 요구가 들어와 LangGraph 프레임워크가 제공하는 기능 전체를 먼저 조사했다.

## 🏗 설계 및 구현

### 그래프 구성 (Graph Construction)
- `StateGraph` — 노드/엣지 기반 워크플로우 정의
- `Graph` — 더 저수준의 원시 그래프 API
- `add_conditional_edges` — 조건부 분기
- `add_sequence` — 노드를 순서대로 한 번에 연결하는 헬퍼
- `Send` — 한 노드에서 여러 노드로 동적 팬아웃(맵-리듀스)
- `Command(goto=..., update=...)` — 노드 내부에서 상태 업데이트 + 라우팅을 동시에 반환(조건부 엣지의 대안)
- `START` / `END` 상수
- 함수형 API(`@entrypoint`, `@task`) — 그래프 대신 데코레이터로 순차 워크플로우 작성(체크포인팅/interrupt도 지원)
- (레거시) `MessageGraph` — `StateGraph`+`MessagesState`로 대체됨

### 상태 관리 (State)
- TypedDict/Pydantic/dataclass 커스텀 State
- Reducer(`Annotated[list, add]`) — 병렬 출력 병합 규칙
- `MessagesState` — 대화형 기본 스키마
- 입력/출력/설정용 스키마 분리(`input_schema`, `output_schema`, `config_schema`)
- `InjectedState` / `InjectedStore` — 도구가 LLM에 노출되지 않는 내부 상태/저장소에 접근

### 영속성 (Persistence)
- Checkpointer: `MemorySaver`, `SqliteSaver`, `PostgresSaver`, Redis, 각각의 Async 버전
- 체크포인트 네임스페이스(thread_id/checkpoint_id/checkpoint_ns) — 서브그래프별 격리
- `get_state()` / `get_state_history()` / `update_state()` / `aupdate_state()` — 외부에서 상태 조회/수정
- Time travel — 과거 체크포인트로 되감아 재실행
- 크래시 후 재개(durability)
- `Store` — 스레드 가로지르는 장기 기억(임베딩 기반 시맨틱 검색 지원, 네임스페이스/TTL)
- 커스텀 직렬화(암호화 등 커스텀 Serializer)

### Human-in-the-loop
- `interrupt()` + `Command(resume=...)` — 임의 payload로 실행 중단 후 재개
- `interrupt_before` / `interrupt_after` — 노드 단위 브레이크포인트
- 중단 상태에서 state 직접 수정 후 재개

### 스트리밍
- stream mode: `values`, `updates`, `messages`, `debug`, `custom`
- `astream_events`(v2) — 콜백 수준의 세밀한 이벤트 스트림
- LangSmith 자동 트레이싱 연동

### 실행 제어/안전장치
- `recursion_limit` — 무한 루프/과다 스텝 방지
- `RetryPolicy`(노드별 재시도, 백오프, 예외 필터)
- `CachePolicy`(노드별 결과 캐싱)
- `debug=True` — 상세 실행 로그
- Pregel 기반 BSP 실행 모델 — 동시 가능한 노드 병렬 실행 후 스텝 동기화

### 에이전트 Prebuilt (`langgraph.prebuilt`, 핵심 패키지에 포함)
- `create_react_agent` — ReAct 에이전트 한 줄 생성
- `ToolNode` / `tools_condition` — 도구 호출 루프
- `pre_model_hook` / `post_model_hook` — 모델 호출 전후 가로채기(히스토리 요약/트리밍 등)
- `response_format` — 구조화된 최종 출력 동시 반환
- 병렬 도구 호출 지원

### 멀티 에이전트 (별도 패키지 필요: `langgraph-supervisor`, `langgraph-swarm`)
- Subgraph — 그래프를 다른 그래프의 노드로 중첩 (핵심 패키지에 포함)
- `create_supervisor` — 감독자-하위 에이전트 패턴
- `create_swarm` — 에이전트 간 수평적 핸드오프

### 시각화/개발도구
- `.get_graph().draw_mermaid()` / `draw_png()` — 그래프 다이어그램 출력
- LangGraph Studio — 비주얼 디버깅 IDE
- LangGraph CLI(별도 패키지 `langgraph-cli`): `langgraph dev`, `langgraph build`, `langgraph up`, `langgraph deploy`
- `langgraph.json` — 플랫폼 배포용 설정 파일

### 배포 (LangGraph Platform/Cloud — 별도 호스팅 서비스, 우리 FastAPI 래퍼와 배타적 선택지)
- Threads / Runs / Store / Assistants / Crons REST API
- `RemoteGraph` — 배포된 그래프를 로컬처럼 호출
- Assistants — 재배포 없이 파라미터만 바꿔 여러 버전 운용
- Cron 예약 실행, 웹훅
- Double-texting 전략(reject/enqueue/interrupt/rollback)
- 인증/인가 커스텀 핸들러, 리소스 단위 접근 제어

### 범위 판단 메모
- **지금 코드에 바로 적용 가능**(새 패키지 불필요): 그래프 구성, 상태 관리, 실행 제어/안전장치, 에이전트 Prebuilt 전부
- **패키지 추가 설치 필요**: 영구 체크포인터(Sqlite/Postgres/Redis), 멀티 에이전트(Supervisor/Swarm), CLI/Studio
- **현재 아키텍처와 배타적**(추가가 아니라 대체): LangGraph Platform/Cloud 배포 — 우리는 FastAPI + Docker Compose로 직접 서빙 중이므로 제외
- **단일 에이전트 구조에선 불필요**: 멀티 에이전트(Supervisor/Swarm)는 역할이 다른 에이전트가 여러 개 생기기 전까지 보류

## ✅ 검증

- [ ] 공식 문서(`reference.langchain.com/python/langgraph`, `langchain-ai.github.io/langgraph`)와 버전 대조 — 이 목록은 학습 지식 기반으로 작성되어 최신 변경사항 미반영 가능
- [ ] 실제 채택한 기능 목록으로 "범위 판단 메모" 갱신

## 🔗 참고

- [[../04_References/LangGraph 공식 문서 및 참고 링크]]
- [[../01_Tasks/로컬 LLM 에이전트 런타임(LangGraph) 연동]]
