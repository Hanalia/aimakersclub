---
author: AI Makers Club
pubDatetime: 2026-12-17T08:18:16.343Z
title: "Hands-on Gitar: An AI Code Verification Agent for Your CI - Taylor Luttrell-Williams, Sonar"
slug: d9EXwn1Eshs
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "**본 영상은 Sonar의 Taylor Luttrell-Williams가 진행하는 Gitar의 실제 사용 워크숍으로, Gitar는 GitHub 기반 CI 환경에서 사용할 수 있는 "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/d9EXwn1Eshs/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Hands-on Gitar: An AI Code Verification Agent for Your CI — Taylor Luttrell-Williams, Sonar](https://www.youtube.com/watch?v=d9EXwn1Eshs)  
**채널명:** AI Engineer

## *Gitar: CI를 위한 AI 코드 검증 에이전트 실제 사용법* 핵심 요약

- **본 영상은 Sonar의 Taylor Luttrell-Williams가 진행하는 Gitar의 실제 사용 워크숍으로, Gitar는 GitHub 기반 CI 환경에서 사용할 수 있는 AI 코드 변경 검증 에이전트임**
- **Gitar Pro 에디션은 14일간 무료 체험판을 제공하며, GitHub App으로 손쉽게 설치할 수 있음**
- **워크숍은 Gitar 설치부터 3단계 PR(풀 리퀘스트) 실습을 통한 기본 및 고급 사용법 습득에 초점**
- **AI 코드 생성은 코드 리뷰 병목, 프로젝트 규칙 미준수, 생산성 저하, 실망스러운 생산 사고 등 현실 문제를 야기함**
- **Gitar는 리뷰 신호 대비 노이즈 비율 개선, CI 실패 진단과 자동 수정, 유저 참여도 조절 옵션, 반복적 CI 기반 검증 등으로 인간 리뷰보다 빠르고 신뢰도 높은 대안을 제시**
- **테스트 프로젝트(Box Office API)는 티켓 예매 시스템이며, 각 단계별 실제 코드 변경 및 Gitar 검증 과정을 실습**
- **Gitar는 PR diff, 코멘트, CI 로그, 프로젝트 설정, 규칙 등 다양한 맥락정보를 종합하여 검증 및 수정 제안 제공**
- **고급 기능으로는 컨벤션 학습, 슬랙/지라 연동, 크로스 리포/PR 분석, 에이전틱(Agentic) 보안(프롬프트 인젝션 탐지) 등 포함**
- **설치와 실습 과정은 100% 브라우저 기반으로 진행되어 초심자도 접근 가능**
- **자동화(자동 수정, 자동 머지), 컨텍스트 기반 리뷰, CI 실패 자동 조치 등 실제 업무에 적용 가능한 구체적 시나리오 중심 진행**

---

## 세부 요약 - 주제별 정리

### Gitar는 AI 코드 생성 시대의 검증 문제를 해결하는 새로운 CI 도구로 제안됨

- AI 코드 생성 도입으로 인해 팀이 검토 처리할 코드 양이 대폭 증가
- 코드 리뷰 담당자는 증가하는 PR에 부담을 느끼며, 병목(Queueing) 현상이 빈번히 발생
- AI 에이전트가 프로젝트 컨벤션이나 아키텍처 원칙을 종종 무시, 사고/버그가 빈번
- 인간만의 리뷰로는 코드 변경 속도를 따라가기 어렵고 오류도 발생
- Sonar는 “신뢰도 높은 AI 기반 빠른 코드 변경 검증”이 해답이라 주장하며 Gitar를 출시

### Gitar는 '신호 대비 노이즈 비율'을 조절하여 실질적 생산성을 높임

- Gitar의 핵심 차별점은 “높은 신호 대비 노이즈(Signal-to-noise) 비율”
- 의미 없는 오류(resulting in false positive) 최소화 → 토큰 비용 및 불필요한 자동 변경 위험 감소
- PR 오픈 시 분석 엔진이 자동 트리거되어 즉시 코드 검사 진행
- 검사 결과는 actionable guidance(수정 가능 제안)로 PR 코멘트 등 통해 제공
- 유저 선택에 따라 수정, 머지 등 자동 실행도 가능

### 브라우저만으로 GitHub App 형태로 간편 설치 및 실습 환경 제공

- Gitar Pro 14일 무료 체험: QR코드 및 링크 안내
- 설치 시 GitHub App으로 연동하며, fork/프로젝트 선택, Actions workflow 활성화 등도 브라우저 내에서 수행
- 별도 로컬 환경 셋팅 불필요, 초심자/비개발자도 빠르게 실습 가능

### 세 단계 실습 시나리오로 Gitar의 다양한 능력을 실제 체험

- Box Office: 티켓 예매/구매, 환불, 결제 등 실습용 Python API 프로젝트 제공
- Stage 1: 단순 코드 변경 → “티켓 양도” 기능 도입 PR 생성
- Stage 2: 비즈니스 컨벤션(“all-in 가격 표시”) 추가 및 규칙 기반 리뷰
- Stage 3: QR 입장 기능 추가 및 CI 실패·자동 수정보험 시나리오 진행

### Gitar의 "기본 리뷰"는 코드 의도(비즈니스 로직) 문제도 정확히 집어냄

- 예시: 티켓 양도 기능 도입 시, 이전 소유자가 환불시 양도받은 티켓까지 무효→악의적 환불 가능성 발견
- Gitar가 이슈 위치/상세 설명 PR 코멘트로 요약, 수정 요청
- 사용자는 “Gitar fix” 코멘트로 자동 수정 명령 가능, Gitar는 테스트 케이스까지 통과시키도록 iterative patch 시도
- 최종 코드를 커밋으로 남겨 테스트/머지 진행

### 환경 특화 맥락 및 규칙(Rules) 제공시 Gitar 리뷰 수준이 한층 정교해짐

- 외부에 존재하는 문서/관례(예. 가격 정책, “all-in 가격” 정책)는 AI가 인지/준수 못함
- .gitar/review 디렉토리에 마크다운 등 컨벤션 문서 추가→Gitar가 참고하여 리뷰 방향/지적 조정
- .gitar/rules 디렉토리로 특정 조건(가격 로직 변화 등)에 PR 메타 코멘트 자동 출력 등 trigger rule 추가
- 실제로 “가격 표시 체크” 기능, 각 엔드포인트 별 가격정보 표까지 자동 생성

### CI 실패 진단과 자동 수정, 자동 머지까지 전 프로세스를 자동화할 수 있음

- stage 3 실습: QR 코드 입장 기능 코드 변경(PR)→자동화된 CI 테스트 실패 상황 발생
- 예: “티켓 중복 스캔” 테스트 실패(409 에러 미처리)
- Gitar가 코드/테스트/CI 로그를 종합적으로 분석하여 의도/실제 동작 차이 및 구체적 버그 보고
- 사용자는 “Gitar auto apply”, “Gitar auto merge on” 등 코멘트로 완전 자동화 가능
- 브라우저 내에서 모든 진행 상태(머지 blocked/통과, Test pass/fail 등)와 해당 과정 투명하게 확인

### Gitar의 자동화는 조직/레포지토리 단위로도 손쉽게 설정 및 운영 가능

- Guitar 대시보드(Gitar.ai.com)에서 전체 repo 또는 선택 repo에 자동화 정책 일괄 적용 가능
- org 전반/레포별 자동화, 유저가 개입수준 설정 가능(“자동 머지 전 수동 확인” 등)
- GitHub Rule Set(Enforcement status, target branches, “Require Status Checks to Pass” 등) 설정 방법 상세 안내

### 다양한 맥락 정보를 종합하여 코드 검증·수정의 깊이를 높임

- PR diff, 커밋 메시지, 달린 PR 코멘트, CI 모든 단계 로그, 조직별 프로젝트 instruction 등 다층 정보 활용
- 컨텍스트에 따라 자동 분석 반응이 다르며, 다양한 노이즈 감소 기능 내장
- PR 코멘트로 리뷰 결과뿐 아니라 수동 위임, verbosity(상세도) 조절, agent별 작업 지시 등 다양한 응답 가능

### 고급 기능: Jira/Linear/Slack 연동, 크로스 레포·크로스 PR 분석, 컨벤션 학습, 에이전틱 보안 탐지 등

- Jira, Linear, Slack 등과 직접 연동하여 티켓/메시지 기반 코드 검토 가능
- 컨벤션/노이즈 학습: 조직 피드백, 리뷰어 직급 등 반영해 리뷰 개선, 오탐 반복 학습
- Cross-repo 분석: 연관 레포간 병합시 타 레포 코드 깨짐 예측
- Cross-PR 분석: 병합 대기중인 PR간 상호 충돌 및 프로덕션 환경 깨짐까지 사전 탐지
- Agentic Security(에이전틱 보안): OpenAI, Daybreak와 협업해 에이전트 생성 코드의 프롬프트 인젝션 등 복잡/은밀한 취약점 탐지

### Gitar의 대시보드는 리뷰 결과, 컨벤션 학습, 크로스 분석, 탐지 현황 등 투명하게 가시화함

- 모든 검토 이력/의견 및 ‘중대/경미/주요’ 검증결과 한눈에 대시보드에서 확인
- Knowledge(컨벤션 학습) 기능은 실제 검토에 사용된 컨텍스트 소스 및 규칙, 반영 내용 명확히 확인
- 그래프 기반 cross-repo dependency 시각화, 오픈 이슈 추이, 사용량 통계 등 제공
- 크로스 PR, 에이전틱 보안(취약점)도 개별 프로젝트별 측정 및 관리 가능

---
