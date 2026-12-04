---
title: 로컬 LLM 에이전트 런타임(LangGraph) 연동
date: 2026-12-04
type: 작업
project: AI-TF
status: 진행중
priority: 보통
assignee:
  - 안재경
tags: []
---

# 로컬 LLM 에이전트 런타임(LangGraph) 연동

## 📋 개요

| 항목 | 내용 |
|:--|:--|
| **요청자** | 정재우 |
| **요청일** | 2026-12-04 |
| **대상 시스템** | `local-llm-webui` (Ollama + Open WebUI) |
| **관련 화면·프로그램** | `agent-runtime`(신규), `docker-compose.yml`, `setup.sh` |

> LangGraph로 로컬 LLM(Ollama) 앞단에 에이전트 런타임을 붙여서, Open WebUI에서 기존 모델과 나란히 선택 가능한 두 번째 모델로 노출.

## 🔍 현상 및 원인

### 재현 조건
`qwen3:8b-agent`로 전환 후 간단한 인사말("안녕")에도 응답이 몇 분간 오지 않아 무한 루프로 의심됨.

### 원인
LangGraph 쪽 루프 문제가 아니라, `langchain-ollama`의 `ChatOllama`가 기본값(`reasoning=None`)으로 qwen3의 확장 reasoning(생각하기) 모드를 그대로 사용한 것이 원인. 단순한 입력에도 내부적으로 긴 추론을 거쳐 실제로는 2분 49초 만에 정상 응답했음(로그/`docker logs`, `nvidia-smi` GPU 사용률로 확인 — 정지 상태가 아니라 계속 토큰을 생성 중이었음).

## 🔧 조치 내용

| 구분 | 대상 | 변경 내용 |
|:--|:--|:--|
| 신규 서비스 | `agent-runtime/` | FastAPI + LangGraph(`StateGraph`, `MessagesState`, `ToolNode`/`tools_condition`) 기반 OpenAI 호환 API(`/v1/models`, `/v1/chat/completions`, 스트리밍 포함). `TOOLS=[]`로 시작하되 도구 호출 루프는 이미 연결(`agent-runtime/app/graph.py`) |
| 설정 | `agent-runtime/app/config.py` | `OLLAMA_REASONING` 환경변수 추가(기본 `false`) — qwen3 reasoning 모드 기본 비활성화로 응답 지연 해소 |
| 배포 | `docker-compose.yml` | `agent-runtime` 서비스 추가(host 네트워크, `OLLAMA_MODEL` 환경변수로 모델 지정) |
| 배포 | `setup.sh` | `docker compose up -d --build`로 변경, `OLLAMA_MODEL` 전달 |
| 호환성 | `agent-runtime/app/main.py` | `/`, `/v1` 헬스체크 라우트 추가 — Open WebUI가 Connection 추가 시 베이스 URL로 직접 핑을 보내 404 나던 것 해결 |
| 연동 | Open WebUI Admin Settings > Connections | OpenAI API 커넥션으로 `http://127.0.0.1:38081/v1` 추가 — 기존 `qwen3:8b`와 `qwen3:8b-agent`가 모델 드롭다운에 동시 노출 |

## ✅ 검증 및 결과

- [x] `docker compose build/up agent-runtime` 정상, 컨테이너 로그 에러 없음
- [x] `/v1/models` → `qwen3:8b-agent` 정상 반환
- [x] `/v1/chat/completions` 비스트리밍/스트리밍(SSE) 모두 정상 응답
- [x] Open WebUI Connections에 등록 후 모델 드롭다운에 `qwen3:8b-agent` 노출 확인(스크린샷 확인)
- [x] reasoning 비활성화 전/후 응답 시간: "안녕" 기준 2분 49초 → 5초
- [ ] (후속) 실제 도구(Tool) 추가 — 지금은 `TOOLS=[]`라 기존 모델과 답변 차이 없음
- [ ] (후속) 체크포인터(Sqlite 등) 추가 — Human-in-the-loop/시간여행 기능을 쓰려면 선행 필요
- [ ] (후속) 샌드박스 — 코드 실행류 도구를 추가할 경우 필요
- [ ] (후속) MCP 클라이언트 연동 검토

## 🔗 참고

- [[../02_TechDocs/TF-Agent LangGraph 기능]]
- [[../04_References/LangGraph 공식 문서 및 참고 링크]]
