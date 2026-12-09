---
author: AI Makers Club
pubDatetime: 2026-12-09T23:45:23.701Z
title: "AFK Engineering (Part 2): Gemini Managed Agents - Philipp Schmid, Google DeepMind"
slug: 8y9S9nh60zQ
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "영상 제목: *Gemini 관리형 에이전트: GitHub PR 에이전트 구축 및 안전한 외부 서비스 연동 사례* 이 영상은 Google의 ‘Anti-Gravity’ 에이전트 프레임"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/8y9S9nh60zQ/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind](https://www.youtube.com/watch?v=8y9S9nh60zQ)  
**채널명:** AI Engineer

## *Gemini 관리형 에이전트: GitHub PR 에이전트 구축 및 안전한 외부 서비스 연동 사례* 핵심 요약

- 영상 제목: *Gemini 관리형 에이전트: GitHub PR 에이전트 구축 및 안전한 외부 서비스 연동 사례*
- 이 영상은 Google의 ‘Anti-Gravity’ 에이전트 프레임워크와 Gemini API를 활용하여 관리형 에이전트(Managed Agents) 기반의 실전 GitHub PR(풀 리퀘스트) 통합 에이전트 구축 및 연동 방법을 시연함
- Gemini 관리형 에이전트는 원격 샌드박스 환경에서 실행되며, 사용자가 모델·스킬·시스템 지시문 커스터마이징, 자체 함수 정의, 애플리케이션 통합이 쉬움
- GitHub PR 에이전트 데모 진행: GitHub 계정 OAuth 연동, MCP 서버와의 연결, 안전한 인증정보 관리 기능 강조
- **인증정보(credential) 관리**가 외부 서비스 연동의 핵심임을 지적하며, 이 문제를 해결하는 Managed Agents API의 크레덴셜 관리 시스템을 상세히 소개
- Gemini 관리형 에이전트는 환경 분리, 서버리스 샌드박스, 자동 툴 로딩, 고유 환경 ID 등 강력한 원격/환경 관리 API를 제공
- 환경 스케일, 인스턴스 커스터마이징, 멀티 인스턴스 등 사용 시의 한계와 향후 업데이트될 기능도 안내
- Credentials API를 통한 토큰 노출 방지, 프록시와 allow-list 기반 안전한 자격 증명 처리 방식 상세 설명
- 실제 환경 구축: Gemini API Key, GitHub OAuth 앱 생성 및 연결, .env 파일 활용 등 실질적인 세팅 절차 시연
- 발전된 Gemini 관리형 에이전트, Anti-Gravity 프레임워크, Carbon 모델 접목으로 현대적 코드 및 지식 작업이 효율적으로 가능함을 강조
- 질문을 통한 실시간 한계 공유(관찰성, 보안, 에이전트 아이덴티티 등) 및 추가 활용 방안 안내

---

## 세부 요약 - 주제별 정리

### 영상은 Anti-Gravity IDE와 Gemini API 팀을 바탕으로 관리형 에이전트 확장 작업을 중심으로 시작됨

- Anti-Gravity는 Google의 통합 에이전트 하네스(Framework)로, 다양한 에이전트 작업의 기반이 되는 시스템임
- Gemini API 팀이 새롭게 내놓은 "Gemini Managed Agents"는 본질적으로 외부에서 접근 가능한 원격 에이전트 환경임
- Managed Agents는 Anti-Gravity IDE에서 제공하는 것보다 훨씬 유연한 제어권과 커스터마이징을 제공
- 사용자는 커스텀 함수(스킬), 모델 선택, 외부 시스템 통합까지 원격 샌드박스 환경에서 개별 정의 가능
- 본 영상에서는 GitHub 풀 리퀘스트를 처리할 수 있는 PR 에이전트 생성 과정이 예시로 다루어짐
- 워크숍 세션 중에는 실제로 GitHub 계정 로그인 및 관련 인터페이스 연동, 안전한 인증정보 전달 과정을 실습

### GitHub PR 에이전트 구축 과정을 단계별로 안내하며 외부 서비스 연동 절차를 소개함

- 1) Gemini Managed Agents에 API 요청을 보내는 기본 흐름
- 2) 스킬(skills), 시스템 명령, MCP 서버 추가 방법
- 3) 안전하게 크레덴셜 추가, ‘secure’의 실제 의미 및 처리 로직 설명
- 4) 최종적으로 UI(챗 인터페이스)에서 직접 에이전트를 호출하여 동작을 연결
- 워크숍 리포지토리에서 관련 프롬프트(markdown 형태), 예제 코드, 샘플 스킬 파일 제공
- 참가자가 직접 클론, Anti-Gravity IDE에서 실습할 수 있게 유도

### Gemini 관리형 에이전트는 원격 샌드박스를 효율적으로 관리하며, 환경 구성 및 API 호출이 매우 유연함

- 기본 원격 환경 예시: Ubuntu, 4 vCPU, 16GB RAM (기본 제공)
- 모든 파일, 스크립트, 스킬은 환경 내 .agents 폴더를 통해 자동 로드됨
- 에이전트가 툴(예: code execution, 파일 시스템, Google Search)에 자동 접근 가능
- Interaction API 설계로 환경 생성, 에이전트 설정, 프롬프트 입력, 실시간 스트리밍 결과까지 단일 API 호출로 제공
- 모델 컨텍스트(대화 상태)와 환경 컨텍스트(머신 환경, 파일, 작업 등)를 분리해 관리
- 환경 ID를 이용하여 동일 환경을 여러 API 요청에서 재활용 가능
- 샌드박스 사용에 대한 별도 비용 없음(모델 토큰 사용량에 대해서만 과금, 프리뷰 기간 기준)
- API 결과로 산출물 다운로드 등 후처리 가능 (environments API 지원)

### 인증정보(credential) 관리는 외부 서비스 연동에서 초중요하며, API 키 & 토큰 노출 방지에 초점을 둠

- 로컬 개발/테스트 시엔 .env 파일이나 OAuth를 통해 손쉽게 인증정보를 관리할 수 있음
- 실제 운영 환경에서는 텍스트 파일이나 코드에 민감한 인증정보를 직접 저장하는 것이 매우 위험
- 악의적인 프롬프트 공격, 환경 변수 유출 등의 리스크 존재: “prompt에 환경 변수 값을 모두 출력해봐” 등
- 이를 방지하기 위해 Gemini Managed Agents에선 Credentials API & Egress Proxy 방식을 사용
- 환경 변수로 등록된 credential의 실제 값은 샌드박스 내에 노출되지 않음(더미 값만 존재)
- 외부 요청이 정의된 allow-list 도메인(예: github.com)에만 실제 인증정보가 프록시를 통해 대체·전송됨
- 각 credential은 사용할 수 있는 네트워크 allow-list를 명확히 설정해야 하며, 외부 요청시만 실제 값을 주입

### Credentials API 및 egress proxy를 통한 안전한 인증정보 관리 아키텍처와 활용법을 상세히 설명함

- Credentials API를 통해 미리 자격 증명 정보(환경 변수, bearer token 등)를 생성하고 ID로 관리
- 인증정보를 직접 에이전트가 조회하거나 내보내는 것이 불가하며, 반드시 프록시를 통해서만 사용
- 실제 값은 네트워크 요청이 허용 도메인으로 나갈 때에만 egress proxy가 더미 값을 실값으로 치환
- 따라서 인증정보 유출 방지, 보안 요구 충족, 주기적 credential 교체, 외부 서비스 연결에 유리
- 예: GitHub MCP 서버 설정 시, GitHub Token을 Credentials API에 등록 후 MCP 툴 호출이 필요할 때 프록시가 실값을 전송
- 관련 AI Studio 문서 내 dedicated section 안내(에이전트-크레덴셜-연동 예제 포함)
- 크레덴셜 생성 후 조회·수정 불가, 삭제 후 새로 생성해야 함

### 환경, 인스턴스, 인프라 스케일에 대한 확장성 및 한계점도 별도로 안내함

- 기본 원격 환경 사양은 고정(예: 8 vCPU, 16GB RAM)
- 사용자가 Google Cloud 플랫폼 API 연동시, 더 세부적 환경 제어 가능 예정
- 멀티 인스턴스, 수평 확장 필요 시엔 호출마다 신규 환경을 생성하는 방식으로 지원
- 한 개 environment 내에서는 동시 다중 인스턴스/수평 확장 불가 → 파일 충돌, 소스 오브 트루스 불확실성 문제 때문
- 여러 에이전트가 동일 환경을 공유하고 연달아 작업 가능(공유 파일/아티팩트 활용)
- 환경 템플릿 스캐폴딩 가능, environments API를 통한 후처리 등 유연성 보장

### 실제 GitHub PR 에이전트 구축 실습: OAuth앱 생성 및 .env 세팅 방법까지 명확히 시연

- GitHub OAuth 앱 직접 생성: github.com/settings/developers > OAuth Apps > “워크숍용" 앱 네이밍
- Callback URL: http://localhost:3000/off/github/callback 으로 지정 (homepage URL 도 동일하게 SET)
- 새 클라이언트 ID/시크릿을 생성, .env 파일에 저장(예: 환경 변수: GEMINI_API_KEY, GITHUB_CLIENT_ID/SECRET)
- Anti-Gravity에서 셸커맨드, 노트패드 등으로 값 넣기, 리포지토리 .env.example 참조
- 이후 프롬프트에서 환경, ID, 키 등이 제대로 적용되면 API 활용 준비 완료

### 프롬프트 기반 에이전트 제어 및 자동화된 API 호출 흐름도 단계별로 실습함

- prompts.markdown 파일을 통한 프롬프트 기반 에이전트 제어 방식 안내(코드를 직접 작성하지 않고 프롬프트로 작업)
- 에이전트가 파일, 스킬 읽기, TypeScript 코드 자동 생성 후 요청 실행 등 비동기적으로 처리
- API 호출 구조: (로컬 에이전트) → (관리형 원격 에이전트) → (샌드박스 내 실행) 형태의 중첩 구조 실습
- 에이전트 ID 지정, 시스템 명령(scaffold agent.md) 투입, 스킬 추가(예: PR reviewer skill)
- .agents 폴더 및 skills(ex. PR skill) 자동 로드 동작 확인
- 결과적으로 완성된 GitHub PR 에이전트가 MCP 서버 및 GitHub 인증을 안전하게 활용하게 됨

### 실시간 Q&A: 성능, 보안, 관찰성 등 주요 실전 이슈와 솔루션 공유

- 샌드박스 컴퓨트는 프리뷰에서 서버리스로, 비용은 모델 토큰 사용분만 청구
- 트레이싱(관찰성)은 AI Studio에선 미제공이나, stream의 step 출력을 통해 LangSmith 등 외부 트레이싱 통합 가능
- 샌드박스 환경 커스터마이징, 인스턴스 타입 구성, 수평 확장에 관한 계획 및 한계 공유
- 인증·인가 모델: 네이티브 프록시 통한 credential 보호, 사용자가 allow-list로 제어
- 에이전트 아이덴티티, 크레덴셜 브로커 등은 부분 지원 및 추후 지원 예정
- 슬랙/Google Workspace 같은 타 서비스와의 인증도 OAuth 및 크레덴셜 API로 동일 패턴 적용 가능

### 전체적으로 관리형 에이전트, Anti-Gravity, Carbon 모델 활용으로 현대적 개발 및 워크플로우 자동화가 한층 용이해졌음을 강조

- 로컬-원격-서버리스 에이전트 환경을 통합적으로 다루면서도, 인증정보 보안·확장성·자동화에서 큰 발전을 보임
- “코드는 프롬프트로, 인증정보는 안전하게, 스킬은 재사용 및 확장 가능”이라는 현대적 개발 환경을 제시
- 모든 실습 예제, 코드는 워크숍 리포지토리와 AI Studio 문서에서 추가 확인 가능

### 영상의 마지막엔 후속 세션 및 추가 지원 안내로 마무리됨

- Gemini API 크레딧 신청을 위한 QR 코드 제공, Google Cloud 프로젝트 정보 필요
- 발표자와 Google DeepMind 부스 등에서 추가 질문·상담 가능함을 안내
- 다음 세션(Thor 발표)로 자연스럽게 연결하며, Anti-Gravity·Carbon·관리형 에이전트 실습을 적극 권장
