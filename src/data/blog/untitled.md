---
author: AI Makers Club
pubDatetime: 2026-12-27T08:18:47.350Z
title: "How to Run Coding Agents Across a Whole Team"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상은 \"Databricks Unity Gateway\"를 이용해 팀 내에서 안전하고 효율적으로 코딩 에이전트를 사용할 수 있는 방법을 설명함 발표자는 과거 API 키를 실수로 공개"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How to Run Coding Agents Across a Whole Team](https://www.youtube.com/shorts/X0dchaShHMQ)  
**채널명:** Cole Medin

## *코딩 에이전트를 팀 전체에서 운용하는 방법* 핵심 요약

- 영상은 "Databricks Unity Gateway"를 이용해 팀 내에서 안전하고 효율적으로 코딩 에이전트를 사용할 수 있는 방법을 설명함
- 발표자는 과거 API 키를 실수로 공개한 경험을 언급하며, 이를 해결하려면 키를 사용한 모든 위치를 추적해야 했던 번거로움을 강조함
- Unity Gateway를 통해 개인 로컬 환경에 API 키를 저장할 필요가 없어 보안이 크게 향상됨
- 한 번의 Unity Gateway 명령으로 Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 다양한 코딩 에이전트를 손쉽게 실행할 수 있음
- Databricks 계정으로 로그인하면 모든 요청이 Unity Gateway를 통해 중앙에서 제어됨
- 관리자(애드민)는 각 팀별로 사용 가능한 AI 모델을 지정하고, 사용자 별 요청률 제한(rate limit)과 예산 한도(알림 및 차단 가능)를 설정할 수 있음
- 에이전트 및 툴의 모든 요청과 호출 내역은 통합 트레이스 테이블에 기록되어 누가 언제 무엇을 요청했는지, 토큰 사용량과 레이턴시까지 추적 가능함
- 개발자 입장에서는 기존에 사용하던 에이전트를 그대로 활용하면서 보안과 관리 효율성의 이점을 얻게 됨
- Unity Gateway가 팀-모델-툴-관리자의 흐름을 중앙에서 통제하므로, 통합된 정책 집행과 감사(audit)가 용이함
- 스폰서로 참여한 Databricks에 감사하며, 링크를 통해 Unity Gateway 사용을 권장함

---

## 세부 요약 - 주제별 정리

### 발표자는 API 키 노출로 인한 보안 문제를 경험해 대안을 모색하게 되었음을 밝힘

- 발표자는 과거 라이브 스트리밍 도중 API 키를 실수로 유출했던 경험을 언급함
- 문제 해결을 위해 해당 API 키가 사용된 모든 위치를 찾아 키를 교체해야 했던 번거로운 과정을 설명
- 이러한 보안 취약점이 개발자 개인에게만 한정된 문제가 아님을 강조
- 만약 이러한 실수가 '개인'이 아닌 '팀 전체'에서 발생한다면 관리와 통제가 훨씬 어렵다고 지적

### Databricks Unity Gateway를 활용하면 로컬 환경에 API 키 저장이 불필요해짐

- Unity Gateway를 활용하면 개발자의 노트북이나 로컬 환경에 더 이상 API 키를 저장, 관리할 필요 없음
- API 키 분실, 유출 위험이 근본적으로 줄어듦
- 실사용 예시로, 발표자는 노트북에서 API 키 노출로 인한 위험성을 바로 Unity Gateway로 해결할 수 있었다고 설명함
- 기존에는 각 개발자마다 키 관리 책임이 따랐으나, 중앙 집중식 게이트웨이를 통해 위험이 체계적으로 해소됨

### Unity Gateway는 Claude Code, Codex, GitHub Copilot, ChatGPT 등 주요 코딩 에이전트와 호환됨

- 한 번의 Unity Gateway 명령으로 여러 코딩 에이전트(coding agents)와 툴을 실행할 수 있는 구조
- 지원 에이전트로 Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini, 기타 다양한 모델을 언급함
- 각각의 에이전트는 별도 설정이 필요 없이 통합된 환경에서 바로 실행 가능
- 추가로 다른 모델 및 툴과의 연동성 확장이 가능함을 시사

### Databricks 계정 연동으로 모든 요청은 게이트웨이를 통해 안전하게 진행됨

- 사용자는 본인 Databricks 계정으로 작동 환경에 로그인함
- 모든 요청이 게이트웨이를 통해 자동으로 전달되므로 보안 및 중앙 관리가 실현됨
- 게이트웨이가 기존 OpenAI API 및 각종 코딩 에이전트와 팀/조직/관리자 사이의 중간 허브 역할을 수행

### Unity Gateway 관리자 권한으로 팀 단위의 모델 사용, 속도, 예산 제한 등 정책을 설정 가능함

- 관리자는 각 팀마다 어떤 AI 모델을 이용할 수 있는지 직접 선정 가능
- 사용자 단위로 rate limit(요청률 제한)을 설정할 수 있어 오남용 방지
- 예산(budget) 한도를 설정하면, 특정 한도 도달 시 알림(alert) 또는 자동 사용 차단도 가능
- 모든 정책은 게이트웨이 단에서 기술적으로 강제(enforce)됨
- 예시로, 어떤 팀엔 Sonnet과 Haiku만 허용했을 때 Claude Code에서 Opus로 변경을 시도하자 게이트웨이가 이를 차단함

### 에이전트 및 툴 사용 내역이 모두 통합 로그 테이블에 기록되어 감사가 용이함

- 모든 요청과 도구 사용 내역(tool call)은 통합 트레이스 테이블(trace table)에 기록됨
- 누가, 언제, 어떤 에이전트나 도구를 통해, 어떤 요청을 했는지를 세밀하게 로그로 남김
- 토큰 사용량, 레이턴시(지연 시간), 호출 이력 등도 저장되어 세밀한 분석, 감사, 보안 점검이 가능
- 전사 차원의 사용자 및 관리 효율성, 투명성이 크게 향상됨

### 개발자 경험은 변화 없이 익숙한 코딩 에이전트 사용 방식이 그대로 유지됨

- 개발자들 입장에서는 별도의 환경 변경이나 도구 전환 없이 계속 익숙한 코딩 에이전트(예: Copilot, Claude Code 등)를 활용 가능
- 로컬에 키를 관리하거나 직접적인 정책 변경이 불필요함
- 보안 및 정책 집행, 로그 추적 등은 모두 백그라운드에서 중앙 시스템이 관리

### 보안성과 팀 관리 효율성이 통합된 Databricks Unity Gateway 도입의 이점을 강조함

- 팀 단위로 여러 코딩 에이전트를 도입하거나 확장할 때 중앙통제형 게이트웨이와 정책 설정, 관리, 감사가 필수적임을 강조
- 기존 분산형 관리 구조의 한계를 Unity Gateway로 근본적으로 해결할 수 있음을 실제 예시와 함께 설명

### 영상 마무리에서 스폰서 Databricks와 Unity Gateway 링크를 언급하며 도입을 제안함

- 본 영상이 Databricks의 후원임을 투명하게 밝혔음
- 영상 하단에 Unity Gateway 공식 링크가 있을 예정임을 안내
- 해당 솔루션의 도입을 고려 중인 조직과 팀에게 직접적으로 사용을 권장
