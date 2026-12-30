---
author: AI Makers Club
pubDatetime: 2026-12-30T23:45:55.610Z
title: "How to Run Coding Agents Across a Whole Team"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "동영상은 API 키 유출 경험을 시작으로, Databricks Unity Gateway를 활용하면 로컬 API 키를 노출하지 않고 에이전트 운영이 가능함을 설명함 전체 개발팀에서 "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How to Run Coding Agents Across a Whole Team](https://www.youtube.com/shorts/X0dchaShHMQ)  
**채널명:** Cole Medin

## *팀 전체에서 코딩 에이전트를 안전하게 운영하는 방법* 핵심 요약

- 동영상은 API 키 유출 경험을 시작으로, Databricks Unity Gateway를 활용하면 로컬 API 키를 노출하지 않고 에이전트 운영이 가능함을 설명함
- 전체 개발팀에서 코딩 에이전트를 배포할 때 발생하는 보안 및 관리 문제(키 추적, 유출 등)를 한 번에 해결하는 솔루션 제시
- Unity Gateway를 통해 한 명의 관리자가 팀별 모델 사용 권한, 사용자별 요청 제한, 예산 관리 등 핵심 정책을 중앙에서 통제 가능
- Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 다양한 코딩 에이전트와 통합적으로 사용 가능
- 모든 API 요청과 툴 호출 내역이 단일 트레이스 테이블에 기록되어, 누가, 언제, 어떤 요청을 했는지 상세하게 추적 가능
- 예산 한도 및 알림, 사용 차단 등과 같은 정책이 게이트웨이 단에서 강력하게 집행됨
- 설정 예시로 Sonnet과 Haiku 모델만 허용하고, Opus 전환 시 게이트웨이가 차단하는 방법을 설명
- 개발자들은 기존에 쓰던 코딩 에이전트를 그대로 사용하면서도, 모든 관리는 백엔드에서 투명하게 이루어짐
- 영상은 Databricks 후원을 받아 제작되었으며, 단체 도입 시 Unity Gateway 시도 권장
- 영상 하단에 소개 링크가 제공됨

## 세부 요약 - 주제별 정리

### 라이브 스트리밍 중 API 키 유출 경험이 강력한 문제의식의 계기가 됨

- 영상 시작에서 제작자는 라이브 스트리밍 도중 실수로 API 키를 유출한 경험을 이야기함
- API 키가 노출되면, 누가 어디서 어떤 방식으로 사용하고 있는지 일일이 추적해야 하는 부담이 발생
- 한 개인도 복잡한데, 팀 전체에 이런 문제가 발생하면 관리가 사실상 불가능해짐을 강조
- 보안 사고의 잠재적 파급력에 대한 경각심을 환기시키며, 보다 안전한 관리 방식의 필요성을 제기

### Unity Gateway 도입으로 로컬 API 키 사용 자체가 불필요해짐

- Databricks Unity Gateway를 도입하면, 개발자 노트북에 API 키를 저장하거나 입력할 필요가 없어짐
- 에이전트 실행 시 Unity Gateway 단 하나의 명령어로 인증 및 연결 절차가 간소화됨
- API 키를 개별적으로 추적·관리할 필요 없이, 전체 요청이 게이트웨이를 통해 이루어짐
- 개발 환경의 보안성을 한층 높임

### 다양한 코딩 에이전트를 한 번에 통합적으로 사용할 수 있도록 지원함

- Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 인기 있는 코딩 에이전트를 모두 지원
- 새로운 툴 추가 시에도 동일한 절차로 관리 가능
- 한 번의 설정으로 여러 곳에 중복 로그인, 설정, API 키 배포 등이 필요 없음

### Databricks 계정으로 통합 인증 및 접근 통제가 이루어짐

- 개발자의 Databricks 계정으로 통합 로그인이 이루어짐
- 개별 에이전트나 툴의 별도 로그인 절차가 생략됨
- 인증 및 권한 관리를 중앙에서 일원화하여, 계정별 접근제어·감사 등이 용이해짐

### Unity Gateway가 팀, 모델, 툴 간 연결의 중간에서 중앙 관리 역할을 수행함

- Unity Gateway는 팀과 각종 AI 모델, 그리고 에이전트 및 개발 툴 사이에 위치
- 모든 트래픽, 요청, 에이전트 호출 등이 게이트웨이에서 집계·통제됨
- 관리자는 여기서 전체 사용 현황과 정책을 실시간으로 파악할 수 있음

### 관리자가 각 팀별로 허용 모델, 사용자별 사용량, 예산 한도 등을 지정할 수 있음

- 어떤 팀이 어떤 모델을 사용할지 관리자가 지정(예: 한 팀은 Claude Code, 다른 팀은 Copilot)
- 사용자별로 API 호출, 요청량 제한이 가능함(예: 1일 200콜 등)
- 예산 한도를 지정해 초과 시 알림 발송 혹은 사용 차단 정책을 게이트웨이에서 강제할 수 있음
- 설정이 단일 지점(게이트웨이)에서 이뤄져, 실질적인 통제력을 확보함

### 모델 사용 제한 및 실시간 정책 집행이 가능함(차단 예시)

- 영상에서는 Sonnet과 Haiku 모델만 허용하는 예를 그림
- 사용자가 Claude Code에서 Opus로 모델을 바꾸려 해도, 게이트웨이에서 즉시 차단됨
- 실시간 통제 및 사전 지정된 정책 집행이 실제로 동작하는 모습을 보여줌

### 모든 요청과 툴 사용 내역이 통합된 로그 테이블에 기록되어 감사 및 추적이 쉬움

- 누가, 언제, 어떤 요청(토큰, 지연 시간 등 포함)을 했는지 모두 단일 추적 테이블에 저장
- 이상 사용, 보안 사고, 예산 집행 등 감사가 필요한 상황에서 편리하게 데이터를 추출할 수 있음
- 로그가 상세하고 통합적이어서, 사후 관리와 문제 해결도 용이함

### 개발자 입장에선 기존 코딩 에이전트 사용법이 그대로 유지됨

- 새로운 시스템 도입에도 개발자가 사용하는 인터페이스나 환경에는 변화가 없음
- 기존에 쓰던 Claude Code, Copilot, ChatGPT 등 그대로 사용
- 백엔드에서 Unity Gateway가 모든 관리·통제를 대신하므로, 개발자는 추가 학습/설정 필요 없음

### Databricks의 공식 후원을 받아, 팀 단위 코딩 에이전트 활용 시 Unity Gateway 도입을 권장함

- Cole Medin 채널이 Databricks의 후원을 받아 해당 영상을 제작했음을 밝힘
- 팀 단위로 코딩 에이전트를 도입하려는 경우, Unity Gateway를 적극적으로 시도할 것을 제안
- 자세한 내용 및 설치 안내 링크가 영상 설명란에 포함됨
