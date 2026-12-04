---
title: LangGraph 공식 문서 및 참고 링크
date: 2026-12-04
type: 참고자료
project: AI-TF
status: 완료
category: 에이전트 런타임
tags: []
---

# LangGraph 공식 문서 및 참고 링크

## 📋 개요

| 항목 | 내용 |
|:--|:--|
| **용도** | LangGraph 기능/API를 찾아볼 때, 버전별 변경사항을 확인할 때 |
| **대상 시스템** | 로컬 LLM(Ollama) 기반 에이전트 런타임 |
| **최종 확인일** | 2026-12-04 |

## ⚙️ 환경 및 전제

- 에이전트 런타임의 Python 의존성: `langgraph`, `langchain-core`, `langchain-ollama`(agent-runtime/requirements.txt)
- 빌드 시 확인된 버전: `langgraph-1.2.25`, `langgraph-prebuilt-1.1.3`, `langchain-core-1.9.0`, `langchain-ollama-1.2.0` (2026-12-04 기준, `docker compose build` 로그)

## 📖 상세 내용

### LangGraph
| 문서 | 링크 |
|:--|:--|
| 개념 설명(Concepts) | https://langchain-ai.github.io/langgraph/concepts/ |
| API 레퍼런스 | https://reference.langchain.com/python/langgraph |
| Prebuilt(create_react_agent 등) | https://langchain-ai.github.io/langgraph/reference/prebuilt/ |
| How-to 가이드 | https://langchain-ai.github.io/langgraph/how-tos/ |

### LangChain / Ollama 연동
| 문서 | 링크 |
|:--|:--|
| `ChatOllama` (reasoning 옵션 등) | https://python.langchain.com/docs/integrations/chat/ollama/ |

### 기타(이번 작업 중 확인한 외부 도구)
| 문서 | 링크 | 비고 |
|:--|:--|:--|
| Cloudflare security-audit-skill | https://github.com/cloudflare/security-audit-skill | Claude Code용 보안 감사 스킬. `npx skills add` 설치 시 번들된 `find-skills`(PromptScript 포맷)는 전역 설치 미지원 — 프로젝트 로컬 설치만 가능 |

## ⚠️ 주의사항

- API 레퍼런스/개념 문서는 지식 컷오프(2026-01) 기준 기억으로 1차 정리한 것([[../02_TechDocs/TF-Agent LangGraph 기능]] 참고). 실제 도구를 채택하기 전에는 위 공식 링크에서 시그니처/버전을 다시 확인할 것.
- LangGraph Platform/Cloud 배포 관련 문서는 현재 아키텍처(FastAPI 자체 래퍼)와 배타적 선택지라 이 목록에서 제외.

## 🔗 참고

- [[../01_Tasks/로컬 LLM 에이전트 런타임(LangGraph) 연동]]
- [[../02_TechDocs/TF-Agent LangGraph 기능]]
