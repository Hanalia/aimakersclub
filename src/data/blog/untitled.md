---
author: AI Makers Club
pubDatetime: 2026-12-09T23:46:00.029Z
title: "Agentic RAG runs up a token bill on every question"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제작자는 올해 다양한 RAG(검색 증강 생성) 시스템(예: 세컨드 브레인, 팀 지식 베이스, AI 튜터)을 직접 구축함 RAG 에이전트에 질문을 하면 질문 자체의 토큰 소모는"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Agentic RAG runs up a token bill on every question](https://www.youtube.com/shorts/f2s7AwqAd3Y)  
**채널명:** Cole Medin

## *에이전틱 RAG는 매 질문마다 많은 토큰 비용을 발생시킴* 핵심 요약

- 영상 제작자는 올해 다양한 RAG(검색 증강 생성) 시스템(예: 세컨드 브레인, 팀 지식 베이스, AI 튜터)을 직접 구축함
- RAG 에이전트에 질문을 하면 질문 자체의 토큰 소모는 적지만(약 40토큰) 실제로는 검색 과정에서 훨씬 더 많은 토큰이 소비됨
- 에이전트는 질문을 이해한 뒤 검색어를 선정, 다중 검색을 수행하고 반환되는 여러 데이터 청크를 읽으면서 다량의 토큰을 사용
- 한 질문에 소모되는 전체 토큰은 단순 질의 토큰의 여러 배에 달함
- Dell, Signal65, Futurum Group이 행위중심(agentic) RAG 워크로드를 2년 간 구체적으로 모델링 함
- Dell의 데스크사이드 시스템 활용 시, 퍼블릭 클라우드 대비 최대 90%, 선두 AI API 대비 최대 98%까지 비용 절감 효과 확인
- Dell Deskside Agentic AI 시스템은 전체 RAG 파이프라인을 로컬(데스크톱)에서 실행해 별도의 토큰별 비용이 없음
- 에이전틱 RAG의 높은 토큰 사용 특성상, 데이터를 옆에 두고 데스크사이드로 전환하는 것이 합리적이라는 결론을 도출
- 영상 마지막에 Dell Technologies와의 협업 사실과 더 자세한 정보 링크를 예고함

---

## 세부 요약 - 주제별 정리

### 다양한 RAG 시스템을 구축하며 확인한 토큰 비용 문제

- 영상 제작자는 올해 검색 증강 생성(RAG) 시스템을 다양하게 직접 개발했다고 밝힘
- 대표 예시로 자신의 ‘두 번째 두뇌(Second Brain)’, ‘팀 지식 기반(Team Knowledge Base)’, ‘AI 튜터(AI Tutor)’ 등을 언급
- 반복적으로 놀라는 것은 바로 질문 한 번당 발생하는 토큰 비용(token bill)이라고 설명
- 단순히 질문 자체는 토큰 소모가 적지만 이후 과정에서 비용이 커지는 점을 강조

### 한 질문당 실제 소모되는 토큰 수가 급격히 증가하는 이유

- 사용자가 RAG 에이전트에 질문을 입력하면 질문만으로 들어가는 토큰은 약 40개 수준임
- 하지만 에이전트는 질문을 해석하여 어떤 정보를 검색할지 스스로 판단해야 함
- 이어서 여러 번의 검색, 그리고 각 검색 결과(청크)들을 모두 읽는 과정이 자동 실행
- 질문 하나마다 해당 워크플로우 전체에서 상당히 많은 토큰을 소모하게 됨
- 한 질문당 실제 전체 토큰 사용량은 단순 질의 토큰보다 훨씬 많음

### RAG의 행위중심(agentic) 워크로드 비용을 정확히 모델링한 Dell, Signal65, Futurum Group의 연구

- Dell, Signal65, Futurum Group이 이러한 행위중심 RAG 워크로드를 2년 동안 실측하고 계산함
- 분석을 통해 실제 운영 환경에서의 에이전틱 RAG 토큰 소비 패턴과 비용 구조를 데이터로 확인
- 영상에서는 ‘정확히 이 방식(agentic workload)’을 모델링했다고 강조

### 데스크사이드(로컬) RAG 시스템의 극적인 비용 절감 효과

- Dell의 데스크사이드 시스템(데스크톱 내 토착 실행) 적용 시 비용 효과 대폭 상승
- 실측 결과, 퍼블릭 클라우드에서 RAG를 운영할 때와 비교해 최대 90% 비용 절감 가능
- Frontier(선두 AI) API 대비 절감율은 최대 98%에 달함
- 데스크사이드 시스템 도입만으로도 엄청난 토큰 비용 차이가 발생함을 근거로 제시

### Dell Deskside Agentic AI 시스템은 토큰 기반 과금에서 자유로움

- Dell Deskside Agentic AI 시스템의 핵심은 RAG 파이프라인 전체를 로컬 PC에서 동작시키는 것임
- Dell Pro Precision 컴퓨터와 같은 고성능 장비에 RAG를 세팅하면, 하드웨어 비용 일시불 지불 이후로는 실질적인 토큰 당 비용이 '0'
- 요금 폭탄 걱정 없이 RAG 에이전시를 운영할 수 있음을 시각적으로 설명

### 에이전틱 RAG의 높은 토큰 활용 특성상 데스크사이드 방식이 가장 합리적임을 강조

- 본인이 운영하는 여러 AI 시스템(RAG 에이전트들) 중에서도 에이전틱 RAG가 질문당 토큰을 가장 많이 소모함을 언급
- 때문에, 높은 토큰 소모 특성을 고려하면 데스크사이드로 데이터를 옮기는 것이 가장 먼저 실현해야 할 전략임을 시사
- 이는 비용 측면에서 최대 효율을 추구하는 사례라고 압축 정리

### Dell Technologies와의 협업 및 영상 정보 안내

- 영상 마지막에 Dell Technologies와의 협업 사실을 알림
- Dell 시스템에 대한 더 자세한 정보는 영상 설명란 링크로 안내 예정임
