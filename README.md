# 권태향 · TaeHyang Kwon

> **생성형 AI를 '보조 도구'가 아니라 '운영 시스템'으로 쓰는 개발자입니다.**

매일 새벽 1시, 제 PC에서는 사람 개입 없이 AI가 그날의 AI 뉴스를 수집·정리하고, 전문용어를 용어사전에 등록하고, 2인 대화 팟캐스트 음성을 합성하고, 요약 인포그래픽을 생성해 지식 사이트에 발행합니다. 저는 이런 **무인 AI 파이프라인**과 **멀티에이전트 시스템**을 설계하고 운영합니다.

## 🛰️ 대표 프로젝트

| 프로젝트 | 한 줄 소개 | 상태 |
|---|---|---|
| [harness-engineering](https://github.com/Capernaum-user/harness-engineering) | Claude/Gemini/Codex 세션이 하나의 규칙을 따르게 만드는 17-document 거버넌스 템플릿 | 공개 · MIT |
| [peek-bridge](https://github.com/Capernaum-user/peek-bridge) | Peek 데스크톱 스티키 앱의 무료 Obsidian 동반 플러그인 — 네트워크 접근·동적 코드 실행 없음 | 공개 · MIT |
| [peek](https://github.com/Capernaum-user/peek) | Obsidian을 꺼도 화면에 남는 마크다운 스티커 앱 | 공개 |
| [Cosmos Knowledge](https://capernaum-user.github.io/cosmos-knowledge/) | 무인 AI 파이프라인이 매일 밤 발행하는 지식 정원 | 🌐 운영 중 · 공개 |
| [ai-terminal-pane-status](https://github.com/Capernaum-user/ai-terminal-pane-status) | 분할 터미널에서 여러 AI를 동시에 부릴 때 패널별 폴더·작업·상태를 보여주는 도구 — 원클릭 설치 | 공개 · MIT |
| [live-maritime-medic](https://github.com/Capernaum-user/live-maritime-medic) | 선박 응급의료 엣지 AI 대시보드 — React 18 + Vite + Recharts, 라이브 데모 | 🌐 라이브 데모 |

가동 중 대시보드: [duo-status](https://github.com/Capernaum-user/duo-status) — claude-duo 파이프라인 작업 현황 공개 보드(자동 발행 스냅샷)

라이브 사이트: [duo-status](https://capernaum-user.github.io/duo-status/) · [cosmos-knowledge](https://capernaum-user.github.io/cosmos-knowledge/) · [geunseong-ai-hub](https://capernaum-user.github.io/geunseong-ai-hub/) · [peek](https://capernaum-user.github.io/peek/) · [live-maritime-medic](https://capernaum-user.github.io/live-maritime-medic/) · [harness-engineering](https://capernaum-user.github.io/harness-engineering/) · [이력서(PDF)](https://capernaum-user.github.io/cosmos-knowledge/assets/resume/portfolio.pdf)

> cosmos-knowledge는 배포 산출물 저장소만 공개이며, 생성 파이프라인(로컬 스케줄러·야간 생성기)은 비공개로 운영됩니다.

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
