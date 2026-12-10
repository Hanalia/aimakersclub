---
author: AI Makers Club
pubDatetime: 2026-12-10T23:46:45.896Z
title: "Agentic RAG runs up a token bill on every question"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제작자는 1년간 여러 RAG(검색 확대 생성, Retrieval Augmented Generation) 시스템을 구축했으며 대표적으로 세컨드 브레인, 팀 지식 베이스, AI "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Agentic RAG runs up a token bill on every question](https://www.youtube.com/shorts/f2s7AwqAd3Y)  
**채널명:** Cole Medin

## *에이전틱 RAG는 질문 하나마다 많은 토큰 비용이 발생한다* 핵심 요약

- 영상 제작자는 1년간 여러 RAG(검색 확대 생성, Retrieval Augmented Generation) 시스템을 구축했으며 대표적으로 세컨드 브레인, 팀 지식 베이스, AI 튜터 등을 예로 듬
- Agentic RAG 시스템에 질문을 입력하면, 단순 질문 입력 토큰(약 40토큰)보다 훨씬 많은 토큰이 실제로 소모됨
- 그 이유는 에이전트가 생각, 검색, 다중 검색 수행, 복수 조각(chunk) 분석 등 여러 단계에서 추가 토큰이 발생하기 때문임
- 예를 들어, 한 번의 질문에 대해 여러 번의 검색 실행과 검색 결과 조각 여러 개를 읽는 과정이 반복되어 실제 소비되는 토큰 수가 폭증함
- Dell이 Signal65와 Futurum Group과 함께 2년에 걸쳐 이러한 '에이전틱 워크로드'를 모델링, 분석함
- Dell 데스크사이드 시스템에서 공용 클라우드 대비 최대 90%, 첨단 API 대비 최대 98% 비용 절감 성과 확보
- Dell Deskside Agentic AI의 핵심은 전체 RAG 파이프라인을 로컬(Dell Pro Precision)에서 실행함으로써, 장비 구입 후 별도 토큰 비용이 없다는 점임
- 영상 제작자는 Agentic RAG가 자신이 운영하는 어떤 시스템보다 질문당 더 많은 토큰을 소모하므로, 데이터 옆(즉, 로컬)으로 옮긴 것이 합리적인 선택이라고 언급함
- Dell Technologies와의 협업을 통해 이러한 시스템을 구현했다는 사실을 덧붙임

## 세부 요약 - 주제별 정리

### RAG 시스템 구축 경험에서 질문당 토큰 소모가 지속적으로 놀라운 수준임을 강조함

- 제작자는 지난 1년간 다양한 RAG(검색 확대 생성) 시스템을 직접 구축함
- 주요 구축 사례로 자신의 '세컨드 브레인(Second Brain)', '팀 지식 베이스', 'AI 튜터' 등을 언급함
- 지속적으로 RAG 시스템이 의도보다 훨씬 많은 토큰 비용을 발생시켜 놀라움을 느낌
- 토큰 과금은 단순히 질문 입력 시 발생하는 것 이상임을 실감

### Agentic RAG 시스템은 질문 처리 과정에서 복수의 연산 단계로 인해 토큰 사용량이 크게 증가함

- 사용자가 RAG 에이전트에게 질문을 입력하면 질문 자체는 대략 40토큰 정도임
- 하지만 에이전트는 답변 생성 전 '무엇을 검색할지'에 대해 여러 번 사고함
- 각 사고 단계마다 검색 쿼리를 생성하여 여러 권의 검색을 수행함
- 검색 결과로 돌아온 복수의 조각(chunk)들을 모두 읽어서 이해함
- 이처럼 단일 질문에 대해 검색과 분석 단계가 누적되어 실제 소모되는 토큰 수가 기하급수적으로 늘어남
- 즉, 한 질문에 소모하는 실제 토큰량은 입력 토큰의 여러 배에 달함

### 에이전틱 워크로드 모델링 연구에서 Dell이 상당한 비용 절감 효과를 확인함

- Dell이 Signal65, Futurum Group과 공동으로 '에이전틱 워크로드'를 2년간 모델링하는 프로젝트를 진행함
- 이 모델링은 RAG 기반 AI 시스템이 실제로 어느 정도의 토큰을 소모하는지 장기적으로 분석하는 것이 목적임
- 분석 결과, Dell의 데스크사이드 시스템을 도입하면 공용 클라우드 대비 최대 90%까지 토큰 비용 절감 가능함
- 첨단 API와 비교 시 비용 절감 효과는 최대 98%에 달함
- 이는 Agentic RAG 같은 고토큰 소모 워크로드 환경에서 더욱 중요하게 작용함

### Dell Deskside Agentic AI의 설계 목적은 RAG 파이프라인의 온프레미스화 및 토큰 단위의 비용 절감임

- Dell Deskside Agentic AI의 핵심은 전체 RAG 파이프라인을 로컬(데스크사이드) 환경에 구현하는 것임
- 이를 위해 Dell Pro Precision 장비 위에서 구동하도록 설계됨
- 하드웨어 비용을 한번 지불하면, 이후에는 추가적인 토큰 기반 과금이 사실상 없어짐
- 로컬 환경에서 데이터 근처에서 AI 연산 및 검색, 분석, 응답 생성까지 이루어짐
- “박스만 구입하면, 별도 토큰 과금은 없다”는 점을 강조

### Agentic RAG 시스템의 토큰 소모 특성 때문에 로컬 운영 방식이 경제적 선택임을 강조함

- 영상 제작자는 Agentic RAG가 자신이 운영하는 서비스들 중 질문당 토큰 소모량이 가장 높다고 밝힘
- 이런 이유로 RAG 파이프라인 전체를 로컬, 즉 데이터가 있는 환경 옆으로 우선적으로 옮겼음을 소개
- 토큰 소모가 많은 AI 워크로드에는 로컬화가 즉각적인 비용 절감 효과를 가져옴
- 이는 운영상 합리성과 경제성을 확보하는데 결정적임

### Dell Technologies와의 협업을 통해 실제 시스템 구축이 이뤄졌음을 밝힘

- 영상 제작자는 본 프로젝트 및 시스템이 Dell Technologies와의 긴밀한 협업 결과임을 언급
- 직접적인 덕분 인사와 더불어 Dell 관련 링크가 영상 설명란에 있음을 안내함
