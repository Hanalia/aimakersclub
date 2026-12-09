---
author: AI Makers Club
pubDatetime: 2026-12-09T08:18:16.995Z
title: "I deleted 90% of my harness (And It Got Better) - Philipp Schmid, Google DeepMind"
slug: AnUH-wLTizU
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "Google DeepMind 팀은 최근 6개월간 모델을 빠른 주기로 출시하며 혁신을 이어옴 Gemini Decision One 모델 및 Gemini 4 Carbon 등 주요 모델을"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/AnUH-wLTizU/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [I deleted 90% of my harness (And It Got Better) — Philipp Schmid, Google DeepMind](https://www.youtube.com/watch?v=AnUH-wLTizU)  
**채널명:** AI Engineer

## *나는 하니스의 90%를 삭제했다 (그리고 더 나아졌다)* 핵심 요약

- Google DeepMind 팀은 최근 6개월간 모델을 빠른 주기로 출시하며 혁신을 이어옴
- Gemini Decision One 모델 및 Gemini 4 Carbon 등 주요 모델을 연이어 발표함
- Gemini Carbon은 Cursor Bench Eval, Perplexity Benchmark 등 주요 평가에서 1위를 차지
- Gemini Decisions API는 텍스트, 오디오, 이미지, 비디오, PDF 등 다양한 입력을 지원하며 최대 1,000개의 질문을 한 번에 처리, 평균 150~250ms의 지연시간, 100만 토큰당 10센트의 저렴한 비용을 자랑함
- 에이전트 작업 효율 향상을 위해 도구(툴) 수를 극단적으로 줄이는 실험 실시 (하니스란: 에이전트가 작업 수행시 활용하는 도구 등 전체 구조)
- 기존에는 파일 편집, 계획 세우기, TODO 관리 등 다양한 도구와 복잡한 시스템 프롬프트가 필요했으나 새 실험에서는 "Bash" 단일 도구만 제공
- Bash 단일 도구 활용 시 모델은 더 적은 토큰·턴·시간으로 동일 작업을 성취, 전체 비용 2배 절감 효과 확인
- 정확도(accuracy)는 기존 하니스 대비 변화 없으나, 동일한 결과를 훨씬 적은 리소스로 달성함을 입증
- 모델의 성능이 좋아질수록 에이전트 하니스는 단순해지고, 토큰 효율성의 중요성이 커지고 있음
- 앞으로는 Bash뿐 아니라 Python/TypeScript 코딩 모드 도구로 발전 가능성, 보안 및 확장성도 고려 중

---

## 세부 요약 - 주제별 정리

### Google DeepMind는 최근 6개월간 혁신적 모델 개발·출시를 이어가며 모델 릴리즈 빈도와 속도를 비약적으로 높임

- 2023년 5월 Google I/O 이후부터 11월까지 약 6개월간 지속적으로 새로운 모델을 발표함
- 최근 출시된 대표 모델: Gemini Decision One, Gemini 4 Carbon
- 새로운 모델은 대략 몇 주마다 한 번씩 출시되는 높은 출시 주기를 기록 중
- Gemini 4 Carbon은 AI Ultra 구독자 대상 Antigravity, Gemini 앱, AI Studio 등에서 사용 가능함
- 내부적으로도 DeepMind 구성원들이 Carbon을 활발히 사용 중
- Gemini Carbon은 Cursor Bench Eval, Perplexity 벤치마크 등에서 모두 1위 기록
- Gemini Decisions API를 발표하며 멀티모달 입력 및 효과적인 대량질의 처리가 가능함을 강조함

### Gemini Decisions API는 멀티모달 입력과 저렴한 비용, 빠른 응답 속도를 결합해 실용성과 확장성을 높임

- Gemini Decisions API 및 Decision One 모델은 텍스트, 오디오, 이미지, 동영상, PDF 등 다양한 입력 포맷을 자체적으로 지원함
- 한 번의 요청으로 최대 1,000개의 질문 처리 가능
- 엔드 투 엔드 평균 지연(latency)은 150~250ms로 빠름
- 비용은 100만 토큰 당 10센트로 경제적임
- 예: “Antigravity”, “Gemini 앱”, “AI Studio” 등 다양한 구글 서비스에서 적극적으로 활용 중

### 기존 에이전트 하니스(도구 체계)는 복잡하고 다양한 도구를 필요로 했으나, 단일 도구로도 충분함이 실험을 통해 확인됨

- 2025년을 전후해 사용된 기존 하니스는 10~20개의 개별화된 도구(파일 편집, 계획, TODO 등)를 포함
- 시스템 프롬프트에 불필요하게 많은 규칙·제약이 포함되어 있었음
- 과거에는 예를 들어 파일 편집에도 읽기, 쓰기, 계획, TODO 각각의 별도 툴을 둠
- 초창기에는 agent 대신 미리 정한 워크플로우(플래너, 서치, 리플렉션 후 답변) 형태로 운영
- 여러 도구를 가진 하니스 구조는 에이전트 설계·관리에 많은 오버헤드(복잡도)를 야기함

### Bash 단일 도구 하니스 실험에서 모델이 동일 작업을 줄어든 토큰과 턴으로 성공적으로 수행함을 입증함

- Bash만을 단일 도구로 제공하는 새 하니스를 제안 및 실험
- Bash 하니스는 별도의 클린 서브쉘에서 실행되어 명령어의 독립성과 보안을 보장함
- async 파라미터: 긴 실행(지정 ms 초과) 명령어는 파일 핸들로 결과 조회(특히 웹개발 등에서 유용)
- 콘텍스트 관리, 로그 읽기 등도 Bash 자체로 수행 가능해 별도 계획/메모리 도구 불필요
- 파일 시스템이 콘텍스트 저장 역할을 대신, self-tracking 용이
- 예: 모델이 Bash를 통해 프로세스를 백그라운드로 전환, 로그 파일 접근, 자기 호출 등 다양한 패턴 수행

### 시스템 프롬프트 및 에이전트 하니스의 복잡성 감소와 모델 내재 지식 진화가 맞물려 성능·효율성 동반 향상

- 2025년 중반의 코딩 에이전트 시스템 프롬프트는 1회 요청에 1,000~2,000 토큰 소요(100 토큰 단위 점 표시)
- 불필요한 시스템 정보·규칙은 모델 자체가 학습 및 내재화함에 따라 점차 불필요해짐
- 실험 결과, 하니스 단순화에도 동일 정확도 및 더 적은 리소스 사용 확인
- "얼마나 전달해야 하는가?" vs "얼마나 덜어낼 수 있는가?" 명확한 tradeoff 정립

### 다양한 하니스별 비교 실험 결과 Bash 도구만 활용해도 성능을 손실 없이 비용을 현저히 줄일 수 있음이 드러남

- 4가지 하니스(1. Bash only, 2. Bash + 이미지 뷰어, 3. 구조화 파일시스템 도구 2종)로 350개 과제를 평가
- ‘점수’(정확도)는 대동소이하며, 평균 토큰 수·과제당 비용이 결정적 차이를 만듦
- Bash+Media 하니스는 더욱 단순한 반면, 복잡 다도구 하니스에 비해 과제당 비용 2배 저렴
- 캐시 히트율 상승도 확인
- Bash만 사용시 모델이 리딩이나 편집 작업을 더 큰 단위로 병합, 결국 더 적은 턴·토큰으로 처리함
- 복잡한 하니스 도구가 불필요하게 오버헤드를 유발함을 실측 데이터로 확인

### 실제 데모를 통해 하니스 구조별 에이전트 행동 패턴 및 토큰·툴 호출량 차이를 시각적으로 제시함

- Pi 하니스를 사용하여 동일 프롬프트/동일 과제로 Flash 3.5, Carbon 등 다양한 모델들에서 실험 실시
- Bash only, default tool 두 가지 세팅으로 모두 실험
- Flash PC(Bash only vs 디폴트 도구): 모델 호출/툴 호출/토큰량 유사
- Carbon의 경우 같은 작업에서 default tool로는 여전히 여러번 툴을 호출, Bash only는 Python 인라인 스크립트로 한 번에 처리
- Carbon(Bash only)은 복수 command를 한 번에 연쇄 실행(평균 2.2~3.7 커맨드/1회 Bash call), Flash는 1.3~1.8로 차이
- 같은 결과 산출에서 Carbon(Bash only)는 최대 3배 적은 토큰 필요

### 모델 성능이 높아질수록 도구(툴) 수와 복잡도는 줄고, 모델의 자체 논리구성과 chaining 능력이 크게 강조됨

- 하니스가 복잡해도 모델이 우회 솔루션을 찾아냄, 단 더 많은 토큰 및 턴이 필요
- 토큰 효율성이 중요한 시대가 오고 있음 - 동일 정확도라면 단순하니스가 압도적으로 유리
- 모델 리더의 성능이 좋아질수록 “하니스가 모델의 일부로 흡수(eat the harness)”되는 경향
- 앞으로 몇 년 내(2027년까지) 토큰 비용/효율 측정이 더욱 중요해질 전망

### 향후 발전 방향으로 여러 프로그래밍 언어 기반 도구, 보안성 강화 등 다방면 확장 가능성을 제기함

- TypeScript, Python 등 “코드 모드” 도구로의 회귀 조짐 (“bash only”에서 한 단계 더 위로)
- MCP(기존 코드 모드 툴, Model-centric program) 등은 구조화 출력, 하나의 호출로 다중 행동이 가능
- TypeScript 레이어는 보안성(실행 명령 감시) 면에서 Bash 대비 이점
- Bash 호출 추적/관리의 한계 극복을 위해 MCP 서버가 structured output 제공 등 진화 중
- 새로운 하니스 설계시 "모델에게 컴퓨터를 맡겨라, 도구상자가 아님"을 강조

### 실험 결과를 토대로 새로운 모델 배포 시 하니스를 적극적으로 단순화해보길 조언함

- 모델의 도구 사용 방식, 하니스 구조에 따라 작업 효율성이 크게 달라짐을 강조
- 모델 성능 개선시 하니스에서 무엇을 빼고 무엇을 남길지 과감한 시도가 필요함
- 단순화된 하니스 설계가 실제 업무 효율과 경제성 모두 증대시킴이 확인됨

### (마무리) 청중에게 최신 모델 및 API 직접 체험 기회를 제공하며 실험 취지와 향후 연구 의지를 밝힘

- 행사 참가자 대상 Carbon 및 Gemini Decisions API 체험용 무료 크레딧 제공 예고
- 새로운 “Decisions 모델”과 Carbon 사용을 권장하며 발표 마무리
