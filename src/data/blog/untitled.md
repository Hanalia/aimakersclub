---
author: AI Makers Club
pubDatetime: 2026-12-12T23:46:28.237Z
title: "Agentic RAG runs up a token bill on every question"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제목은 \"에이전틱 RAG는 질문마다 엄청난 토큰 비용을 발생시킴\"(Agentic RAG runs up a token bill on every question)임 제작자는 올해"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Agentic RAG runs up a token bill on every question](https://www.youtube.com/shorts/f2s7AwqAd3Y)  
**채널명:** Cole Medin

## *에이전틱 RAG는 질문마다 엄청난 토큰 비용을 발생시킴* 핵심 요약

- 영상 제목은 "에이전틱 RAG는 질문마다 엄청난 토큰 비용을 발생시킴"(Agentic RAG runs up a token bill on every question)임
- 제작자는 올해 여러 RAG(Relevant Augmented Generation) 시스템을 구축했으며, 대표적으로 세컨드 브레인, 팀 지식 베이스, AI 튜터 등이 있음
- RAG 시스템에서는 사용자의 질문(약 40 토큰 소요) 이후, 에이전트가 추가 탐색·검색·데이터 검토 과정에서 훨씬 많은 토큰을 소모한다고 설명함
- Dell 및 Futurum Group은 Signal65 연구를 통해, 2년간의 실제 에이전틱 워크로드를 모델링했음
- Dell의 데스크사이드 시스템에서 공용 클라우드에 대비 최대 90%, 최첨단 API 대비 최대 98% 비용 절감 효과가 있었음
- Dell Deskside Agentic AI의 핵심은 RAG 파이프라인을 Dell Pro Precision 로컬 장비에서 직접 실행하는 구조임
- 이 방식은 장비만 구매하면 이후에는 토큰별 추가 비용이 없다는 점이 핵심 장점임
- 에이전틱 RAG 시스템이 질문당 소모하는 토큰이 매우 많으므로, 해당 시스템을 데이터와 가장 가까운 로컬 환경으로 이전하는 것이 비용 효율상 적합함
- 영상은 델 테크놀로지스의 협력 하에 제작되었으며, 설명란에 링크가 제공될 예정임

---

## 세부 요약 - 주제별 정리

### 다수의 RAG 시스템은 질문 외 에이전트 동작에서 대량의 토큰을 소모함

- 제작자는 올해 다양한 RAG 시스템(세컨드 브레인, 팀 지식 베이스, AI 튜터 등)을 구현함
- 각 시스템은 질의응답 인터페이스를 중심으로 구축되었음
- 사용자가 RAG 에이전트에 질문하면 질문 자체는 약 40 토큰만 소요됨
- 그러나 에이전트는 답변 생성을 위해 "무엇을 검색할지" 고민하고, 여러 번 검색을 수행하며, 반환된 데이터 청크 전체를 읽는 추가과정을 거침
- 이로 인해, 전체 토큰 사용량은 단순 질문 대비 수 배 이상 증가하게 됨
- 매 질문마다 토큰 비용이 누적되어 최종 비용이 상당함

### 실제 기업 사례(델 및 Futurum Group)의 워크로드 분석 결과, 온프레미스 시스템이 압도적인 비용 효율을 보임

- Dell과 Futurum Group은 Signal65 프로젝트를 활용해, 2년간 실질적인 에이전틱 워크로드를 모델링함
- 측정 대상은 "Agentic" RAG 시스템의 운영 비용
- 분석 결과, Dell의 데스크사이드(온프레미스) 시스템은 퍼블릭 클라우드 대비 최대 90%의 비용을 절감함
- 또한 최첨단(Frontier) API를 사용할 때보다 최대 98%까지 비용을 낮출 수 있었음
- 해당 수치는 전체 AI 파이프라인 운영에서 발생하는 토큰 및 연산 비용을 기준으로 산출

### Dell Deskside Agentic AI의 구조는 모든 RAG 프로세스를 로컬에서 처리하여 장기적으로 토큰 비용을 없앰

- Dell Deskside Agentic AI 솔루션은 모든 RAG 파이프라인을 Dell Pro Precision 워크스테이션에서 자체적으로 구동함
- 장비 구매 이후에는 별도의 토큰 사용 요금이 발생하지 않음
- 퍼블릭 클라우드, SaaS 기반 RAG와 구분되는 ‘로컬 실행’ 방식임
- 즉, "상자를 한 번 구입하면(TCO 기준) 별도 토큰 요금이 없어지는" 구조임
- 장기적, 대규모 질의에 대해 특히 경제성이 높음

### 에이전틱 RAG의 높은 토큰 소모량 때문에 로컬 실행 환경의 필요성이 강조됨

- 에이전트형 RAG 시스템들은 사용자의 질의당 소비되는 토큰이 기존 챗봇이나 단순 질의 시스템보다 비약적으로 많음
- 이는 매 반복마다 "검색 → 읽기 → 응답 생성"이 모두 자동 실행됨에 기인
- 따라서, 토큰에 기반한 과금 체계에서는 비용 관리가 어려움
- 제작자는 자신이 운영하는 여러 RAG 중 에이전틱 RAG가 가장 토큰을 많이 소모한다고 언급
- 이러한 이유로, 데이터를 보관하는 곳과 계산·생성·검색이 모두 같은 로컬 장비(예: Dell Pro Precision)에서 처리하는 것이 비용 최적화 관점에서 타당함

### 영상의 협업 파트너(델)에 대한 언급 및 향후 참고 정보 제공

- 본 영상은 Dell Technologies와의 협업을 통해 제작됨
- 제작자는 영상 설명란에 Dell Technologies 관련 링크를 제공할 예정임
- Dell Deskside Agentic AI의 도입·사용에 관심 있는 기업, 개발자를 위한 참고 정보임
