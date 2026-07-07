# 권태향 · TaeHyang Kwon

> **생성형 AI를 '보조 도구'가 아니라 '운영 시스템'으로 쓰는 개발자입니다.**

매일 새벽 1시, 제 PC에서는 사람 개입 없이 AI가 그날의 AI 뉴스를 수집·정리하고, 전문용어를 용어사전에 등록하고, 2인 대화 팟캐스트 음성을 합성하고, 요약 인포그래픽을 생성해 지식 사이트에 발행합니다. 저는 이런 **무인 AI 파이프라인**과 **멀티에이전트 시스템**을 설계하고 운영합니다.

## 🛰️ 대표 프로젝트

| 프로젝트 | 한 줄 소개 | 상태 |
|---|---|---|
| [ai-nexus](https://github.com/Capernaum-user/ai-nexus) | Gemini(두뇌) + Claude(손) + Codex(감사) — 3-AI 교차검증 오케스트레이션 엔진, 다단계 파이프라인 | 공개 |
| [ai-terminal-pane-status](https://github.com/Capernaum-user/ai-terminal-pane-status) | 분할 터미널에서 여러 AI를 동시에 부릴 때 패널별 폴더·작업·상태를 보여주는 도구 — 원클릭 설치 | 공개 |
| [근성 AI 지식허브](https://capernaum-user.github.io/geunseong-ai-hub/) | Obsidian → Quartz 자동 발행 개인 지식 사이트 | 🌐 운영 중 |
| [portfolio](https://github.com/Capernaum-user/portfolio) | 프로젝트 산출물 모음 — IoT 관제 · 선박 응급의료 엣지 AI · AI 시스템 | 공개 |
| Cosmos Knowledge | 무인 콘텐츠 파이프라인을 갖춘 자체 학습 플랫폼 — 매일 자동 브리핑 · TTS 팟캐스트 · 인포그래픽 · 지식 그래프 | 비공개 · 시연 가능 |
| Agent Office v2 | 층별 전용 벡터DB(RAG)를 가진 4층 AI 가상 오피스 — 자연어→작업그래프 플래너, 암호서명 결재 | 비공개 · 시연 가능 |

## ⚙️ 일하는 방식

```mermaid
flowchart TB
  subgraph ROW1["요청 → 분업"]
    direction LR
    U["사용자 요청"] --> P["기획·아키텍처 AI"] --> B["구현 AI"]
  end
  subgraph ROW2["검증 → 발행"]
    direction LR
    Q["QA·보안 AI (세션 격리)"] --> D["문서화 AI"] --> O["지식 사이트 자동 발행"]
  end
  ROW1 --> ROW2
  classDef c1 fill:#CBE3F4,color:#1a1a1a
  classDef c2 fill:#C9E8DC,color:#1a1a1a
  class U,P,B c1
  class Q,D,O c2
```

- **CLI 멀티에이전트** — Claude Code · Codex CLI · Gemini CLI를 분할 터미널에서 동시 운용, 역할 분담
- **GraphRAG (Graphify)** — 지식·코드를 벡터가 아닌 그래프(노드·엣지·커뮤니티)로 구조화해 검색. 로컬 전용·평균 3.8배 토큰 절감(실측 168노드·354엣지·$0)
- **삼권분립 QA** — 구현하는 AI와 검증하는 AI를 세션 격리 (자기 코드 자기 검증 금지)
- **하네스 엔지니어링** — CLAUDE.md · AGENTS.md · GEMINI.md 규칙 계층으로 모든 AI에 동일한 품질 기준 주입
- **자동화 우선** — 반복 작업은 스케줄러 + AI 헤드리스 실행으로 무인화

_"AI에게 일을 시키는 법"이 아니라 "AI가 일하는 조직을 만드는 법"을 고민합니다._

📫 **Contact** · userkek@gmail.com
