---
author: AI Makers Club
pubDatetime: 2026-12-30T08:18:43.224Z
title: "You NEED to Stop Using One LLM for All Your AI Coding"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상은 AI 코딩에 한 가지 대형 언어모델(LLM)만 사용하는 전략이 더 이상 최선이 아님을 강조함 대형 모델로 기획·리뷰를, GLM·Qwen 등 소형 오픈 모델로 코드 생성을 분"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [You NEED to Stop Using One LLM for All Your AI Coding](https://www.youtube.com/shorts/iUk8zzzqHkU)  
**채널명:** Cole Medin

## *AI 코딩에 단일 LLM 사용을 멈춰야 하는 이유* 핵심 요약

- 영상은 AI 코딩에 한 가지 대형 언어모델(LLM)만 사용하는 전략이 더 이상 최선이 아님을 강조함
- 대형 모델로 기획·리뷰를, GLM·Qwen 등 소형 오픈 모델로 코드 생성을 분리 사용하면 비용은 4분의 1로 절감되고 성과는 거의 동일함
- 지금까지 여러 모델·제공자를 혼용하는 과정은 도구적 난이도로 인해 널리 보급되지 못함
- 새로운 무료 코딩 에이전트 ‘Continue’(Sonar 제공)는 31개 모델/제공자와 연동해 이 문제를 해결함
- Continue는 Ollama, LM Studio, Codex, GitHub Copilot 등 수많은 API 키와 로컬 모델 통합을 지원
- 예시로, GPT로 설계·기획, GLM으로 빌드, Opus로 리뷰 작업 흐름을 동일 세션에서 구현 가능함
- 토큰 절약 기능으로 불필요한 파일·로그를 사전 정리, 실행당 10~33% 비용 추가 절감(소나 벤치마크 기준)
- Sonar Cube+Sonar Vortex 연동 시, 에이전트가 사전에 코딩 가이드라인을 참고하고 수정 사항도 자동 분석·보정 가능
- 각 단계별로 최적 모델을 쓸 수 있으면서도, 에이전트가 개입할 수 없는 독립적 검증 절차를 적용할 수 있음
- Continue는 베타 버전이자 무료로, 한 줄 명령어로 간편 설치 가능함

---

## 세부 요약 - 주제별 정리

### 단일 대형 언어모델만 사용하는 코딩은 더 이상 최적의 전략이 아님

- AI 코딩 작업에 한 가지 대형 LLM만 반복적으로 사용하는 방식은 현재 비효율적임
- 다양한 모델을 전략적으로 혼합하는 것이 성능과 비용 모두에서 유리하다고 주장

### 대형 모델로 설계·리뷰, 소형 모델로 코딩을 분리하면 비용 효과가 탁월함

- 대형 프론티어 모델: 기획(Planning) 및 리뷰(Review) 담당
- 소형 오픈 모델(GLM, Qwen 등): 실제 코드 작성 담당
- 이 조합으로 작업하면 비용이 약 4배나 저렴해짐
- 생성 결과(코딩 성능)는 사실상 동일하다고 강조함

### 여러 AI 모델을 혼용하지 못했던 이유는 도구 측면의 제약 때문임

- 다양한 모델과 제공자를 조합해 쓰기 위한 적절한 인프라와 툴이 부족했음
- 대부분은 각각 다른 에이전트 세션을 왔다갔다해야 하거나, 직접 별도 시스템을 만들 필요가 있었음

### Continue는 31개 이상의 LLM·API 제공자와 호환되는 새로운 무료 코드 에이전트임

- Sonar에서 개발한 ‘Continue’라는 무료 코딩 에이전트 소개
- 31개의 다양한 LLM·API 제공자와 연동 가능
- 사용자가 직접 소유한 API 키를 연결 가능
- Ollama나 LM Studio를 통한 로컬 모델도 지원
- 이미 구독 중인 Codex, GitHub Copilot까지 세션 내 한 번에 사용할 수 있음

### 여러 모델/제공자를 한 세션에서 자유롭게 조합하여 코딩 파이프라인을 구축할 수 있음

- 단일 세션 내에서 모델을 자유롭게 섞어 사용 가능
- 예시: GPT로 설계, GLM으로 코드 작성, Opus로 변경사항 리뷰 진행
- 모델별 특화된 강점과 요금제를 단계별로 최적화 활용

### 토큰 및 비용 절감을 위한 ‘자동 파일/로그 트리밍’ 기능이 제공됨

- 모델이 읽기 전에 사용하지 않는 파일, 로그 등을 미리 자동으로 잘라서 처리
- Sonar 벤치마크 기준, 이 기능으로 실행당 비용이 10~33%까지 절감됨
- 대형 모델 이용 시 특히 유의미한 토큰 절약 효과 제공

### Sonar Cube 및 Sonar Vortex 연동으로 AI 에이전트가 코드 품질 가이드라인을 실시간 반영 가능

- Continue에 Sonar Cube와 Sonar Vortex를 연결해 활용 가능
- 코딩 에이전트는 각 수정 전마다 코딩 가이드라인을 받아 참조
- Sonar Cube가 코드 변경 내역 전체를 분석
- 에이전트가 스스로 문제를 고치고, 다시 분석을 반복 적용
- 코드 표준과 품질을 자동으로 지키는 환경 제공

### 각 작업 단계별로 최적의 모델을 선택하되, 에이전트 통제 밖의 독립 검증이 가능함

- 사용자가 각 개발/검증 단계마다 필요한 최적 모델 지정 가능
- 동시에 Sonar Cube 등 외부 자동화 검증 시스템을 통해 ‘에이전트가 보지 못하는’ 추가 체크가 가능
- 이는 AI 코딩에 필수적이라고 강조

### Continue는 현재 베타 단계이며, 설치가 매우 간편함

- Continue는 현재 베타 버전으로, 누구나 무료로 사용 가능
- 한 줄 명령어로 쉽게 설치 가능(설치 명령어 상세 미공개)
- 영상 설명란에 Continue 공식 링크가 있음

### Sonar(개발사)와 영상 제작자가 협업했음을 투명하게 안내함

- 영상 마지막에 Cole Medin이 Sonar와 협업했다는 사실을 밝힘
- 해당 영상은 Continue 홍보를 겸한 영상임을 투명하게 표기
