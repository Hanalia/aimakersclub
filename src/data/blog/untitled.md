---
author: AI Makers Club
pubDatetime: 2026-12-17T08:19:23.998Z
title: "How much would my daily token usage cost in cloud APIs vs running it locally? #ASUS #ProArtP16"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상은 오픈 소스 프로젝트 이슈를 처리할 때 클라우드 API 방식과 로컬 환경 실행 간 일일 토큰 사용 비용을 비교함 Cole Medin은 NVIDIA RTX Spark가 탑재된 "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How much would my daily token usage cost in cloud APIs vs running it locally? #ASUS #ProArtP16](https://www.youtube.com/shorts/hPB0bepJ-pg)  
**채널명:** Cole Medin

## *클라우드 API와 로컬 실행 환경에서의 일일 토큰 사용 비용 비교* 핵심 요약

- 영상은 오픈 소스 프로젝트 이슈를 처리할 때 클라우드 API 방식과 로컬 환경 실행 간 일일 토큰 사용 비용을 비교함
- Cole Medin은 NVIDIA RTX Spark가 탑재된 ASUS ProArt P16 노트북에서 로컬 에이전트를 24시간 가동함
- 각 에이전트는 이슈를 자동 분류, 근본 원인 분석, 간단한 경우 테스트 포함 수정 및 PR(Pull Request) 자동 생성을 담당
- Qwen 3.8 Flash next 모델에 기반하여 한 번에 4개 에이전트가 병행 처리함
- 첫째 날 로컬 시스템 성과: 176건의 이슈를 처리, 21개의 PR 생성, 약 1억 6,200만 토큰 분석
- 동일 모델을 클라우드 API로 사용할 경우 하루 약 $6.60의 비용 발생
- 로컬에서 동일 작업 처리 시 전기료로 약 24센트만 소요되어, 30배 가까이 저렴함
- 확장 시 비용 차이가 크게 누적될 수 있음을 강조
- 복잡한 이슈는 여전히 클라우드에서 계획/처리에 사용하며, 모든 PR은 직접 검토함
- 정확한 세팅 방법 및 상세 수치는 Cole Medin의 GitHub에서 공개
- ASUS가 본 영상의 노트북을 후원 및 제공함

---

## 세부 요약 - 주제별 정리

### 오픈 소스 프로젝트 이슈 처리를 자동화하며 토큰 사용량이 상당히 많음을 실감함

- Cole Medin은 자신의 오픈 소스 프로젝트에서 발생하는 수많은 이슈를 매일 처리함
- 이슈 처리에 대량의 언어 모델 토큰이 사용되어 전체 사용량이 매우 높음
- 기존 방식(클라우드 API 이용 시)은 높은 운영 비용 문제로 고민

### ASUS ProArt P16과 NVIDIA RTX Spark 환경에서 로컬 에이전트가 24시간 이슈를 처리함

- ASUS ProArt P16(ASUS가 후원, 노트북 하드웨어)과 NVIDIA RTX Spark GPU 환경에서 로컬로 언어 모델을 운영
- ‘로컬 에이전트’라는 프로세스가 항시 동작하며 이슈 자동화를 실현함
- 낮은 지연 시간 및 자체 하드웨어로 인한 데이터 프라이버시 확보 가능

### 각 로컬 에이전트가 이슈 분류·원인 분석·수정 및 PR 생성을 자동으로 수행함

- 각 에이전트의 역할은 다음과 같음:
  - 이슈를 트리아지(자동 분류)하고, 근본 원인을 파악함
  - 간단한 경우 직접 수정 코드를 작성하고, 테스트까지 포함
  - 완료된 작업은 자동으로 Pull Request(PR) 생성까지 수행

### Qwen 3.8 Flash next 모델을, 동시에 4대의 에이전트로 병렬 실행함

- 언어 모델로는 Qwen 3.8 Flash next를 활용함
- 한 번에 4개의 에이전트가 병렬로 실행되며 효율을 극대화함
- 대량 이슈 처리가 실제로 가능한 것을 검증

### 첫날, 로컬 시스템만으로 176개 이슈와 21개 Pull Request를 처리함

- 시스템을 본격 가동한 첫날, 총 176개의 이슈를 자동으로 작업함
- 21개의 새로운 Pull Request(PR)가 자동 생성됨
- 해당 작업을 위해 모델이 약 1억 6,200만 토큰(162 million tokens)을 분석하고 처리함

### 동일 모델의 클라우드 API 사용 비용은 하루 약 $6.60에 달함

- 클라우드 API(동일 모델 가정)로 동일 작업을 진행할 경우 하루 약 6.60달러의 비용이 발생함
- 오픈 소스 프로젝트와 대량 처리 상황에서, 이는 매일 누적되어 부담이 커질 수 있음

### 로컬 실행 시 하루 총 전기 요금은 약 24센트로 집계되어 압도적으로 저렴함

- 로컬 환경에서는 하루 전기 요금이 고작 24센트 정도만 발생함
- 동일 처리량 대비 약 30배의 비용 차이가 발생하는 셈임
- “로컬이 거의 30배 저렴”하다는 점을 명확히 강조함

### 확장 시 비용 차이가 점점 크게 누적될 것을 언급함

- 소규모일 때의 차이 외에도, 대규모 스케일링 시 비용 격차가 훨씬 더 커질 수 있음을 명확히 언급함
- 실질적 비용 절감을 원하는 엔지니어, 기업, 오픈 소스 운영자에게 시사점 제공

### 복잡한 이슈와 최종 PR 확인은 여전히 클라우드/수작업이 병행됨

- “더 어려운 이슈”는 여전히 클라우드 기반 모델에 넘겨 계획을 짬
- 단순 자동화로도 해결이 안 되는 부분을 인간이 직접 확인함
- 모든 Pull Request(PR)는 Cole 본인이 마지막 검토를 수행함

### 정확한 셋업 과정, 비용 산식, 활용 방식 등은 GitHub를 통해 세부 공개함

- 전체 구성, 세팅 과정, 비용 관련 상세 자료 등은 Cole Medin의 GitHub에 공개됨
- 영상은 공식적으로 ASUS의 후원(노트북 제공 포함)을 받아 제작되었음
