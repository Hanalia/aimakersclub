---
author: AI Makers Club
pubDatetime: 2026-12-30T08:19:03.638Z
title: "How to Run Coding Agents Across a Whole Team"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제목은 \"팀 전체를 위한 코딩 에이전트 실행 방법\"으로, Databricks Unity Gateway를 활용한 팀 단위 코딩 에이전트 운영 방안을 다룸 API 키를 노출했던 "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How to Run Coding Agents Across a Whole Team](https://www.youtube.com/shorts/X0dchaShHMQ)  
**채널명:** Cole Medin

## *팀 전체를 위한 코딩 에이전트 실행 방법* 핵심 요약

- 영상 제목은 "팀 전체를 위한 코딩 에이전트 실행 방법"으로, Databricks Unity Gateway를 활용한 팀 단위 코딩 에이전트 운영 방안을 다룸
- API 키를 노출했던 개인 경험에서 출발해, 단일화된 인증 및 관리의 필요성을 강조
- Unity Gateway를 사용하면 각 개발자의 노트북에 별도의 API 키 없이 코딩 에이전트를 실행 가능함
- Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 다양한 코딩 에이전트와 모델을 한 명령으로 연결 지원
- 모든 요청과 인증이 Databricks 계정과 연계되어 Gateway를 통해 처리됨
- Unity Gateway는 팀과 모델, 에이전트와 도구 간 중간 계층 역할을 하며, 중앙 집중식 접근 및 사용 제어를 담당
- 관리자는 팀별 사용 가능한 모델, 사용자별 속도 제한, 예산 한도(알림 및 차단 포함)를 자유롭게 설정 가능
- 예를 들어, Sonnet과 Haiku 모델만 허용 시, 다른 모델(예: Opus)로 변경하려 해도 Gateway에서 즉시 차단됨
- 모든 요청 및 도구 호출이 "통합 추적 테이블(unified trace table)"에 기록되어 감사 및 모니터링이 용이
- 개발자들은 환경 변화 없이 기존처럼 코딩 에이전트 사용 가능함을 강조

---

## 세부 요약 - 주제별 정리

### API 키 노출 경험을 통해 인증 관리의 중요성을 일깨움

- 제작자는 과거 라이브 스트리밍 중 API 키를 유출한 경험을 밝힘
- 키를 재설정하고, 코드 내에서 해당 키가 사용된 모든 위치를 일일이 찾아내는 불편함을 겪음
- 만약 전체 팀이 이런 방식을 쓴다면 관리가 더욱 복잡해진다는 문제점을 예시로 듦
- 팀 단위로 에이전트 및 키를 관리할 때 발생 가능한 보안 및 운영상의 리스크를 강조

### Databricks Unity Gateway 도입으로 별도의 API 키 없이 에이전트 실행이 가능함

- Databricks Unity Gateway의 도입으로 모든 개발자가 로컬에서 API 키 없이 코딩 에이전트를 실행할 수 있음
- 코딩 에이전트 실행을 위해 한 번의 Unity Gateway 명령만 입력하면 됨
- Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 다양한 에이전트와 통합 가능

### 다양한 AI 모델과 에이전트 도구를 한 번에 통합 설정할 수 있음

- Claude Code, Codex, GitHub Copilot, ChatGPT, Cursor, Gemini 등 여러 코딩 에이전트와 모델을 한 번의 명령으로 시작 가능
- 추가적인 에이전트나 모델도 확장해서 연동이 쉬움을 시사

### 인증 및 요청 처리가 Databricks 계정 단일화로 자동 관리됨

- 사용자 인증은 Databricks 계정으로 자동 처리되어, 별도 API 키 불필요
- 모든 에이전트의 요청은 Databricks Unity Gateway를 통해 서버측에서 중앙집중 관리됨
- 각 개발자가 별도의 로컬 환경을 신경 쓸 필요 없음

### Unity Gateway는 중앙집중식 관리 및 통제 계층을 제공함

- Unity Gateway가 팀과 AI 모델, 에이전트, 개발자 사이에 중간 계층 역할을 담당
- 모든 접근, 요청, 사용량 모니터링 및 제한을 중앙에서 관리 가능
- 팀 단위로 일관된 정책 적용 및 보안 강화 가능함

### 관리자는 사용 모델, 속도, 예산 한도를 세밀하게 설정할 수 있음

- 관리자는 각 팀별 사용 가능한 AI 모델을 직접 지정할 수 있음
- 사용자별로 요청 속도 제한(rate limit) 설정 가능
- 예산 한도를 설정하면, 설정값 도달 시 알림 또는 사용 자동 차단 기능 동작
- 사용자 및 팀별로 세부적으로 맞춤 설정 가능함

### 실시간 모델 접근 제한 및 에이전트 도구 변경 차단 예시를 설명함

- 예시로, 본인이 Sonnet과 Haiku 모델만 허용되도록 설정한 사례를 공유
- Claude Code 에이전트에서 Opus 모델로 변경 시도를 하면 Gateway에서 실시간으로 차단됨
- 관리자 정책이 실제 환경에서 즉시 집행됨을 보여줌

### 모든 요청 및 도구 호출이 통합 추적 테이블에 상세 기록됨

- 각각의 요청, 사용된 도구 호출 정보가 통합 추적 테이블(unified trace table)에 저장됨
- 테이블에는 요청자(누가 실행했는지), 토큰 정보, 지연 시간(latency) 등 상세 데이터까지 기록됨
- 추후 모든 이력 확인 및 감사(audit)가 가능하도록 설계되어 있음

### 기존 개발자 워크플로우와 환경을 변경할 필요가 없음

- Gateway 도입 후에도 개발자 입장에서는 기존 습관대로 코딩 에이전트를 사용할 수 있음을 강조
- 환경 변화 없이 보안성과 통제, 관리 효율을 동시에 확보할 수 있음

### Databricks 후원 사실 및 추가 자원 안내

- 영상 끝에서 Databricks의 후원이 있음을 명확히 언급
- 팀 단위로 코딩 에이전트 도입 시 Databricks Unity Gateway 사용을 권장
- 관련 정보와 공식 페이지 링크가 영상 하단에 있을 것임을 안내
