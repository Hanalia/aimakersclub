---
author: AI Makers Club
pubDatetime: 2026-12-07T08:19:03.764Z
title: "Agentic RAG runs up a token bill on every question"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제작자는 올해 다양한 RAG(검색 증강 생성) 시스템(예: 세컨드 브레인, 팀 지식베이스, AI 튜터 등)을 구축해옴 RAG 에이전트에 한 번 질문하면 직접 질문 토큰(약 4"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Agentic RAG runs up a token bill on every question](https://www.youtube.com/shorts/f2s7AwqAd3Y)  
**채널명:** Cole Medin

## *에이전틱 RAG는 질문마다 막대한 토큰 비용을 발생시킴* 핵심 요약

- 영상 제작자는 올해 다양한 RAG(검색 증강 생성) 시스템(예: 세컨드 브레인, 팀 지식베이스, AI 튜터 등)을 구축해옴
- RAG 에이전트에 한 번 질문하면 직접 질문 토큰(약 40개) 외에, 추가적인 검색 및 문서 읽기로 인해 실질 토큰 사용량이 크게 증가함
- 실제로 한 번의 질문마다 질문 자체보다 몇 배 더 많은 토큰이 소모되는 “Agentic RAG”의 토큰 과금 구조가 문제로 부각됨
- Dell이 Signal65 및 Futurum Group과 협력하여 2년간 이런 에이전틱 워크로드를 모델링한 결과를 소개
- Dell 데스크사이드 시스템(온프레미스 워크스테이션)에서 퍼블릭 클라우드 대비 최대 90%, Frontier API 대비 최대 98% 토큰 비용 절감 가능함을 시연함
- Dell Deskside Agentic AI 솔루션의 핵심은 RAG 전 과정을 로컬(예: Dell Precision Pro 데스크탑)에서 구동해 기기 구매 후에는 별도 토큰 비용이 없다는 점임
- Agentic RAG 시스템은 운영하는 여러 AI 서비스 중 질문당 토큰 소모량이 가장 높으므로, 데이터와 가까운 로컬 환경으로 옮기는 것이 합리적이라는 결론 제시
- Dell Technologies와의 협력에 특별한 감사를 표하고, 상세한 정보는 영상 설명란의 Dell 관련 링크로 안내함

---

## 세부 요약 - 주제별 정리

### 영상 제작자는 다양한 RAG 시스템 구축 경험을 바탕으로 토큰 과금 문제를 인식함

- 올해 제작자는 “세컨드 브레인”, “팀 지식베이스”, “AI 튜터” 등 여러 RAG 시스템을 직접 개발 및 운영해 봄
- RAG 시스템이란 Retrieval-Augmented Generation의 약자로, LLM이 답을 생성하기 전 관련 지식 베이스에서 문서를 검색해 맥락을 보강하는 방식임
- 사용자가 RAG 에이전트에게 질문할 때마다 실제로 예상보다 훨씬 많은 토큰이 소모되는 현상을 지속적으로 목격함

### RAG 시스템은 검색 및 문서 읽기로 인해 질문보다 훨씬 많은 토큰을 소모함

- 한 번의 질문(예: “팀 지식베이스에 최신 정책 알려줘”)의 질문 프롬프트는 약 40개의 토큰 정도로 구성됨
- 하지만 이 과정에서 RAG 시스템은 추가로 “어떻게 검색할지”를 고민하고 여러 차례 개별 검색을 진행함
- 반환된 모든 문서(“청크”)들을 읽으면서 결국 한 질문당, 단순 질문 토큰의 몇 배에 달하는 많은 토큰을 사용하는 상황 발생
- 실제 사용 환경에서는 단순 프롬프트 처리보다 검색 강화형 시스템(RAG)의 운영 비용이 월등히 높아짐

### Dell의 Signal65 및 Futurum Group 연구는 온프레미스에서의 비용 절감 효과를 구체적으로 증명함

- Dell은 Signal65 및 Futurum Group과 협력, Agentic RAG와 같은 실제 업무환경의 워크로드를 2년간 시뮬레이션 및 정량 분석함
- Dell의 “데스크사이드 시스템”(온프레미스 워크스테이션) 기준으로 퍼블릭 클라우드와 Frontier API에 대비하여 각각의 비용 차이를 산출함
- 연구 결과, 퍼블릭 클라우드 대비 최대 90% 비용 절감, Frontier AI API 대비 최대 98%까지 비용이 절감되는 것을 입증함
- 이러한 극적인 비용 절감은 토큰 단가, 데이터 전송, API 호출 과금 등 클라우드 기반 서비스의 누적적 비용에서 기인함

### Dell Deskside Agentic AI 모델은 로컬 실행으로 토큰 과금을 원천적으로 없앤다

- 핵심 전략은 전체 RAG 파이프라인을 Dell의 “Pro Precision” 데스크탑 내에서 모두 구동하는 것임
- 이렇게 하면 Dell 기기의 최초 구매 비용만 부담하면 되고, 추가적으로 발생하는 프롬프트 및 검색, 문서 읽기 등 토큰에 대한 과금이 없게 됨
- 반복적인 대규모 질문, 검색, 요약등을 자주 처리하는 환경이라면 토큰 요금에서 자유로울 수 있음
- 모든 데이터와 연산이 로컬에서 이루어지므로 민감정보 보안 측면에서도 이점 있음

### Agentic RAG 워크로드는 질문당 토큰 소모량이 매우 높으므로 로컬화가 비용상 유리함을 강조함

- 제작자는 자기가 운영하는 다양한 AI 시스템 중 “Agentic RAG”가 질문당 토큰 소모량이 단연 압도적으로 많다고 언급
- 따라서 이러한 에이전트형 RAG 워크로드를 가능한 한 데이터에 “최접점(로컬)”으로 옮기는 것이 효율적이라는 결론 도출
- 이는 곧 운영비용(특히 토큰 과금) 절감과 업무 효율 증대로 이어짐

### Dell Technologies와의 파트너십 및 추가 자료 안내로 영상 마무리

- 영상 후반에서 제작자는 Dell Technologies와의 협력에 감사를 표명함
- 관련 제품(Agentic RAG 구동이 가능한 Dell Pro Precision 등)에 대한 자세한 정보는 영상 설명란의 Dell 공식 링크를 통해 확인할 수 있음을 언급함
