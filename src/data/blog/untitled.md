---
author: AI Makers Club
pubDatetime: 2026-12-24T08:18:21.397Z
title: "How much would my daily token usage cost in cloud APIs vs running it locally? #ASUS #ProArtP16"
slug: untitled
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상은 오픈소스 프로젝트 관리에 필요한 대규모 토큰 사용의 비용을, 클라우드 API 사용과 로컬 머신 구동 방식으로 비교함 실험에 사용된 장비는 NVIDIA RTX Spark가 적"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/untitled/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [How much would my daily token usage cost in cloud APIs vs running it locally? #ASUS #ProArtP16](https://www.youtube.com/shorts/hPB0bepJ-pg)  
**채널명:** Cole Medin

## *클라우드 API 대비 로컬 구동 시 일일 토큰 사용 비용 차이* 핵심 요약

- 영상은 오픈소스 프로젝트 관리에 필요한 대규모 토큰 사용의 비용을, 클라우드 API 사용과 로컬 머신 구동 방식으로 비교함
- 실험에 사용된 장비는 NVIDIA RTX Spark가 적용된 ASUS ProArt P16 노트북임
- 사용자는 로컬에서 여러 AI 에이전트(동시 4개)가 Qwen 3.8 Flash next 모델로 이슈를 자동 관리하도록 설정
- 에이전트는 이슈 분류, 원인 분석, 간단한 해결책 작성 및 테스트, PR 오픈까지 일련의 과정을 자동화함
- 실험 첫날, 총 176개의 이슈를 처리하고 21개의 PR을 오픈했으며, 약 1억 6200만 토큰을 분석함
- 동일 모델을 클라우드 API로 사용할 경우 약 $6.60(미국 달러)의 비용이 발생하는데, 로컬에서는 전기료 24센트 정도만 소요됨
- 로컬에서의 토큰 처리 비용이 클라우드 대비 약 30배 저렴하다는 점을 강조
- 단순 계산 시 각 방식의 비용이 크지 않지만, 대규모 프로젝트 운영 상황에서는 누적 비용 차이가 매우 커질 수 있음
- 복잡한 이슈는 여전히 클라우드로 처리하지만, 대부분의 작업은 로컬에서 효율적으로 해결 가능
- 자세한 셋업 및 수치는 GitHub에 공개되어 있으며, 영상 제작에는 ASUS의 후원이 있었다고 언급함

---

## 세부 요약 - 주제별 정리

### 오픈소스 프로젝트 관리에는 대량의 토큰 사용이 필요함을 강조함

- 영상 제작자는 자신의 오픈소스 프로젝트에서 매일 수많은 이슈를 처리한다고 밝힘
- 이슈당 AI를 활용한 분석 및 조치에 상당한 토큰이 소모됨
- 일상적인 프로젝트 유지·관리에 토큰 비용이 실제로 얼마나 들고, 이를 합리적으로 절감할 수 있을지에 관심을 둠

### ASUS ProArt P16(엔비디아 RTX Spark 탑재)에서 로컬 에이전트로 프로젝트 이슈를 처리함

- ASUS ProArt P16 노트북 사용, NVIDIA RTX Spark GPU 탑재 언급
- 로컬 환경에서 AI 에이전트들이 24시간 프로젝트 이슈를 자동으로 처리하도록 구성함
- 각 에이전트는 issue triage(이슈 분류), 원인 분석, 단순한 경우 직접 코드 작성·테스트·PR 개설까지 담당

### Qwen 3.8 Flash next 모델을 활용한 동시 4개 에이전트로 대량 자동화가 이루어짐

- AI 에이전트는 Qwen 3.8 Flash next 오픈소스 모델을 사용 중임
- 동시 4개 에이전트가 병렬적으로 이슈 탐지와 해결을 추진
- “Four at a time”이라는 표현으로 멀티 태스킹 기반 반복 작업 구조 설명

### 로컬에서의 실제 성능: 하루 만에 176개 이슈 처리 및 21개 PR 제출

- 실험 결과, 단 하루 동안 176개의 이슈를 자동 처리함
- 그 중 에이전트가 새로 작성 및 제안한 Pull Request(PR)는 총 21개
- 전체적으로 분석한 텍스트는 1억 6,200만(tokens: 162 million)으로 집계됨

### 동일 모델을 클라우드 API로 운용할 경우 예상 비용은 $6.60로 산출됨

- 동일 Qwen 3.8 Flash next 모델을 외부 클라우드 API(예: OpenAI, Hugging Face 등)로 호출했을 경우 비용 계산을 제시
- 1억 6,200만 토큰 분석 기준으로 요금은 약 6.60달러로 예측(미국 달러 기준)
- 구체적인 클라우드 API 단가는 영상에서는 직접 언급되지 않았지만, 업계 표준 요금을 반영한 계산임

### 로컬 구동 시 실제 비용은 전기료 24센트에 불과함

- 로컬에서 처리 시, 비용은 성능 좋은 GPU 전력 소모분인 약 24센트(미국 달러)로 매우 저렴함
- 전기료 외 추가 사용료나 구독료, API 요금이 전혀 발생하지 않음을 강조

### 로컬 방식이 클라우드 대비 30배 이상 저렴하다는 점을 실사례로 증명함

- 같은 작업을 기준으로 볼 때 로컬이 클라우드보다 거의 30배 비용 효율적임을 데이터로 입증
- “Running everything locally was almost 30 times cheaper”라는 직접 인용 삽입
- 이 격차는 장기간, 대규모 프로젝트에선 누적적으로 더욱 커질 수밖에 없음을 시사

### 비용 차이는 단기적으로 작지만, 운영 규모가 커질수록 큰 차이로 이어짐을 강조함

- 단일 실험 상황에서는 $6.60과 $0.24의 차이가 크지 않을 수 있음
- 다만, 시스템이 커지고 연속 사용 시 총합에서 엄청난 비용 차이가 누적됨
- 특히, 토큰 사용량이 많은 프로젝트 혹은 다중 에이전트 환경일수록 효과가 극대화될 것임

### 복잡한 문제는 여전히 클라우드 상위 모델로 처리하고, 최종 검토는 직접 함

- 난이도가 높은 이슈나 로컬 모델이 해결하지 못하는 경우에는 클라우드 AI로 위임
- 에이전트가 자동 생성한 PR은 최종적으로 직접 검토 및 승인
- 로컬 에이전트가 ‘대부분의 문제’를 신속·효율적으로 처리할 수 있음을 사례로 입증

### 실험 셋업 및 수치는 GitHub에 공개되어 있으며, 실험 지원은 ASUS의 후원임을 밝혔음

- 영상에서 “Setup and all the numbers on my GitHub”라며 구체적 데이터와 실험 환경 공개
- 본 실험과 촬영에 ASUS(아수스)가 노트북을 후원·제공함을 명시
- 영상 내내 ASUS ProArt P16의 성능을 강조하며, 협찬의 투명성을 유지했음을 언급
