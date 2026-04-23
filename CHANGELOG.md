# Changelog

## 현재 상태
<!-- /wrap이 매 세션 이 섹션을 업데이트합니다 -->
- **상태:** 파이프라인 완성 + 피드백 루프 구축 완료
- **주요 기능:**
  - `/card-idea` → `/card-write` → `/card-make` 스킬 체인 완성
  - `cards.html` — v2: SVG 배경 데코 + 라이트박스 + design-tokens.css 분리
  - `design-tokens.css` — 색상·타이포·간격 CSS 토큰 (카드 디자인 단일 진실 공급원)
  - `feedback-playground.html` — v1/v2 버전 탭, 카드별 피드백, 전체(공통) 피드백 섹션
  - `pipeline.html` + `pipeline-playground.html` — 파이프라인 뷰어/맵
- **알려진 이슈:** 없음

## 세션 로그
<!-- ⚠️ APPEND ONLY — 아래 항목을 절대 삭제/수정하지 마세요. 새 항목은 이 줄 바로 아래에 추가합니다. -->

### 2026-04-24
- `design-tokens.css` 생성 — 색상·타이포·간격 CSS 변수 분리로 구조적 디자인 관리
- `cards.html` v2: SVG 배경 데코 5종(스마트폰·캘린더·차트·막대그래프·타겟) + 클릭 확대 라이트박스 + 반응형 카드 크기 확대(540→780px)
- `feedback-playground.html` v1/v2 버전 탭 + 버전별 독립 피드백 + 전체(공통) 피드백 섹션(흐름·우선순위·전체별점)

### 2026-04-21
- `/card-idea`, `/card-write`, `/card-make` 스킬 3개 생성 — 파이프라인 완성
- 소재 "이거 몰랐으면 손해봤다" (2030 청년 금융혜택)로 첫 카드뉴스 `cards.html` 생성
- `pipeline.html` 정적 뷰어 + `pipeline-playground.html` 인터랙티브 맵 생성 (playground 플러그인 활용)
- git init 및 초기 커밋
