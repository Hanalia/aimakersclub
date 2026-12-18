---
author: AI Makers Club
pubDatetime: 2026-12-18T08:18:52.907Z
title: "How to Run Coding Agents Across a Whole Team"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제목: *팀 전체에 코딩 에이전트를 배포하는 방법* 연사 Cole Medin은 실시간 스트리밍 중 API 키를 유출했던 경험을 언급하며, 기존 방식에서는 노출된 키를 사용하는"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How to Run Coding Agents Across a Whole Team](https://www.youtube.com/shorts/X0dchaShHMQ)  
**채널명:** Cole Medin

## *팀 전체에 코딩 에이전트를 배포하는 방법* 핵심 요약

- 영상 제목: *팀 전체에 코딩 에이전트를 배포하는 방법*
- 연사 Cole Medin은 실시간 스트리밍 중 API 키를 유출했던 경험을 언급하며, 기존 방식에서는 노출된 키를 사용하는 모든 경로를 일일이 추적해 수정해야 했다 설명
- 여러 명의 개발자 팀에서 API 키 관리 문제는 더욱 복잡해짐
- Databricks Unity Gateway를 사용하면 노트북(로컬)에서 별도 API 키가 필요 없어 안전성이 크게 향상됨
- Unity Gateway는 한 줄 명령어로 에이전트를 실행하며, Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 다양한 코드 생성 모델에 적용 가능
- 모든 요청은 Databricks 계정 기반으로 인증되어 게이트웨이를 통해 처리됨, 중앙 집중형 관리 실현
- 관리자(어드민)는 각 팀별로 사용 가능한 모델 할당, 사용자별 호출 제한(레이트 리밋), 예산 한도 설정 및 알림/차단을 간편히 할 수 있음
- 게이트웨이가 강제 적용되어, 예를 들어 Sonnet과 Haiku만 허용했을 때 다른 모델로 변경 시 접근이 차단됨
- 모든 요청 및 도구 사용 기록은 단일 트래이스(추적) 테이블에 남아, 호출자, 토큰, 레이턴시 등 기록 관리를 강화함
- 개발자 사용자 경험은 변화 없이, 평소처럼 익숙한 코딩 에이전트만 사용하면 됨
- Databricks에서 공식 후원했으며, 팀 단위 코딩 에이전트 도입 시 Unity Gateway를 적극 추천

---

## 세부 요약 - 주제별 정리

### 실시간 스트리밍 중 API 키 유출과 기존 문제점 설명

- 연사는 라이브 스트리밍 도중 API 키 유출 사고를 직접 경험했다고 밝힘
- 기존 방식에서는 누출된 키가 사용된 모든 소스와 경로를 수동으로 찾아서 수정해야 하는 번거로움이 있었음
- 소규모 개인 개발 환경에서는 그나마 수월하지만, 팀 전체 규모에서는 관리가 훨씬 더 어려워짐
- API 키 관리 미흡은 잠재적 보안사고로 이어질 수 있음

### Databricks Unity Gateway의 도입으로 로컬 API 키가 불필요해짐을 강조

- Unity Gateway를 도입하면 로컬 노트북(개발자의 개인 PC) 내 API 키 저장 및 전송 자체가 필요 없어짐
- 개발 환경 상의 API 보안 위험을 원천적으로 차단
- 팀 내 다수 개발자의 실수로 인한 유출 위험도 대폭 줄어듦

### 다양한 코드 생성 모델과 에이전트에 한 번의 설정으로 적용 가능함을 설명

- Unity Gateway는 Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 대표적인 LLM 코딩 에이전트와 모두 호환됨
- 단일 명령(Command)으로 여러 모델에 적용할 수 있어 관리 효율성 극대화
- 향후 추가되는 LLM 기반 코드 생성 도구에도 추가 개발 없이 연동 가능함 시사

### 모든 요청은 Databricks 계정 인증 및 Gateway 경유로 일원화됨

- 사용시, 개발자는 본인 Databricks 계정으로만 로그인하면 됨
- 각종 모델 API 요청이 모두 Unity Gateway를 통해 일괄 송신/처리되어 보안과 관리를 강화
- 통합 인증 및 접근제어로 조직의 데이터 자산 보호

### 관리자(어드민)는 팀/모델별 접근 권한, 호출 제한, 예산 관리를 직접 설정할 수 있음

- 각 팀마다 사용 권한을 가진 LLM 모델을 지정할 수 있음
- 개별 사용자 또는 팀 단위로 분당/시간당 호출량(레이트 리밋) 한정 가능
- 예산(코스트) 한도 설정도 가능하며, 한도 초과 시 자동 알림(경고) 또는 사용 차단(블록)이 즉시 이뤄짐
- 이러한 설정들은 모두 Gateway 레벨에서 강제 적용되어 우회 불가능함

### 게이트웨이는 모델 접근 제한 및 정책 위반 시 실시간으로 요청을 차단함

- 예를 들어, 관리자 권한으로 Sonnet와 Haiku 모델만 허용했을 경우, 사용자가 다른 모델(Opus 등)로 변경을 시도할 때 자동 차단됨
- 실시간 정책 적용과 통제 기능이 강조됨

### 모든 요청, 사용 내역 및 성능 정보가 통합 로그 테이블에 기록됨

- Gateway는 모든 요청과 도구 호출 내역을 ‘단일 트레이스(TRACE) 테이블’에 기록함
- 누가 어떤 요청을 했고, 사용 토큰 수, 요청 지연(레이턴시) 등 상세 정보 포함
- 필요 시 언제든 추적/감사가 가능하여, 문제 발생 시 신속히 원인 분석, 대응 가능

### 개발자 입장에서는 사용 방식이나 경험에 변화가 없음

- 개발자는 기존에 사용하던 코드 에이전트(예: Copilot, ChatGPT, Claude Code 등)를 그대로 사용할 수 있음
- Gateway 도입이 개발자 워크플로우에 별도의 변경사항이나 추가 학습 요구 없이 투명하게 적용됨

### Databricks의 공식 후원 영상임을 명확히 밝힘

- 본 영상은 Databricks의 공식 협찬을 받았음을 명확히 언급함
- 팀 단위로 코딩 에이전트 도입 및 관리 자동화를 고민하는 환경을 위해 Unity Gateway 사용을 적극 권장
- 영상 마지막에 Unity Gateway 관련 참고 링크 제공 사실 언급
