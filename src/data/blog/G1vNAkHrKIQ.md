---
author: AI Makers Club
pubDatetime: 2026-12-09T23:45:01.249Z
title: "AFK Engineering (Part 3): Gemini Audio & Live API - Thor Schaeff, Google DeepMind"
slug: G1vNAkHrKIQ
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "Gemini API의 개발자 경험 담당자인 Thor Schaeff가 Gemini의 오디오 기능(음성 이해, TTS, 음악 생성 등)과 라이브 API의 강력한 멀티모달 처리 능력을 "
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/G1vNAkHrKIQ/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [AFK Engineering (Part 3): Gemini Audio & Live API — Thor Schaeff, Google DeepMind](https://www.youtube.com/watch?v=G1vNAkHrKIQ)  
**채널명:** AI Engineer

## *AFK 엔지니어링 (Part 3): Gemini 오디오 & 라이브 API — Thor Schaeff, Google DeepMind* 핵심 요약

- Gemini API의 개발자 경험 담당자인 Thor Schaeff가 Gemini의 오디오 기능(음성 이해, TTS, 음악 생성 등)과 라이브 API의 강력한 멀티모달 처리 능력을 발표함
- Gemini 3.5 Transcribe를 활용한 실시간 텍스트 변환 및 ‘스마트’ 전사 기능으로, 사용자 발화의 의미 요약/정정 등이 가능함
- Gemini API를 이용해 음성/오디오 입력을 손쉽게 애플리케이션으로 통합하고, 음성 명령을 에이전트 조작에 활용할 수 있음
- Gemini 3.8 Flash TTS/Flashlight TTS 등 최신 TTS 모델을 통해 1,000개 이상의 다양한 목소리와 사용자 지정 음성을 생성 및 관리 가능
- AI Studio(https://ai.studio)를 통해 Gemini 오디오/음성 모델을 직접 실습·커스텀 보이스 제작 및 다양한 언어·액센트 적용 가능
- 실시간 상호작용이 가능한 Gemini 3.8 Live/Live Extended Thinking을 API(WebSocket)로 제공, 대화 중 실시간 오디오·이미지·텍스트 처리 지원
- AI Studio를 통한 여러 예제, GitHub 오픈소스 등을 활용해 Gemini Live API를 실제 애플리케이션에 통합하고 코드 자동화·음악 생성 등 사례 선보임
- 여러 명이 동시에 말하는 회의 등 복잡한 환경에서도 Gemini Live는 각 화자의 발화 구분 및 대화 내용 추출 가능
- 실시간 오디오 모델과 전통 ‘계단형(cascade)’ 파이프라인 모델 비교: 현재는 각각의 투명성과 관찰, 성능 튜닝 등에 따라 선택 필요하지만, Gemini의 네이티브 오디오 기능은 점차 기업용 서비스로 진화 중임
- Gemini API, Antigravity, Carbon 등 구글의 실제 제품/플랫폼 연동 및 과금 정책, API 티어(우선순위)에 대한 실무 정보 공유

---

## 세부 요약 - 주제별 정리

### Gemini API의 멀티모달 능력은 오디오, 음성, 이미지 등 모든 입력을 손쉽게 통합하고 이해할 수 있게 함

- Gemini는 텍스트뿐 아니라 오디오(음성, 음악 포함), 이미지, 비디오 등 다양한 형태의 입력을 받아 처리하는 대표적 멀티모달 모델임
- 예를 들어, 음성 파일 내에 여러 명이 동시에 말해도 각 화자를 분리해 이해 가능
- 감정, 발화 방식, 지역 방언, 언어 등 복잡한 오디오 컨텍스트도 파악 및 처리 지원
- 텍스트, 음성, 이미지, 영상 데이터를 동시에 입력받아 종합적 추론이 가능함

### Gemini 3.5 Transcribe는 실시간 음성 전사와 '스마트 전사(Marked Transcript)'로 사용자의 실제 의도를 정확히 추려냄

- Gemini 기반의 실시간 음성 전사 데모를 시연(카페에서 주문을 계속 정정하는 예시)
- Verbatim(모든 발화와 정정까지 원문에 가깝게 전사) 모드와 Smart Transcription(최종 의도만 간추려 요약) 모드를 제공
- 예시: "아메리카노 -> 라떼 -> 두유 -> 아몬드 우유 -> 아이스 -> 따뜻하게" 등 실제 사용자의 번복 내용 모두 기록 및 최종 의도만 요약
- 이 능력은 특히 다운스트림 음성 기반 애플리케이션(예: 바리스타 음성 주문, 음성 메모, 음성 기반 프로그래밍)에 효과적
- Gemini 3.5 Transcribe 기술은 AI Studio, MacOS의 Gemini 앱 등 실제 응용 제품에 탑재됨

### Gemini API 연동으로 텔레그램/왓츠앱 등 외부 메신저의 음성 메시지도 자동 처리 및 통합 가능

- Gemini API의 ‘credential’과 ‘skills’을 에이전트에 부여하여 음성 입력이 가능한 새로운 엔드포인트 생성 가능
- 텔레그램, 왓츠앱 등에서 음성 메시지를 받아와 에이전트가 Gemini API로 전사 작업을 진행
- 이 구조로 웹/앱, 사내 메신저 등 다양한 입력 경로의 음성을 자동 처리 및 요약/제어 가능

### Gemini 3.8 Flash TTS·Flashlight TTS는 1,000개 이상의 맞춤 목소리와 고품질 다국어 음성 합성을 지원함

- 최근 출시된 ‘Gemini 3.8 Flash TTS’ 및 ‘Flashlight TTS’ 모델은 다양한 음성 DB와 고품질 음성 합성 가능
- 1,000개 이상의 미리 준비된 목소리 선택 가능하며, 사용자가 직접 텍스트 프롬프트로 새로운 음성을 생성할 수 있음
- 목소리 톤(예: "아르헨티나 여성, 20대, 모닝 쇼 진행자" 등)과 언어/지역/성별 조합에 따라 다양한 커스텀 보이스 생성 실습
- 실제 시연에서는 스페인어, 일본어, 멕시코 스페인어 등 다국어 음성 생성이 가능하다는 점 강조
- 보이스 ID로 생성한 음성을 API를 통해 쉽게 재사용 및 관리 가능
- AI Studio Playground 및 API를 통해 신속한 텍스트-음성 변환(TTS) 실습 제공

### Gemini API와 AI Studio로 기존 에이전트(Philip 등이 만든 Managed Agent)에 음성 입출력 기능을 확장할 수 있음

- Gemini API의 개발자(dev) 스킬을 기존 관리형 에이전트에 추가해 음성 인식 및 생성 기능을 부여 가능
- 관리형 에이전트는 Linux 샌드박스 환경에서 동작하므로, 별도의 스크립트 작성 시 오디오 입력/출력이 가능해짐
- 음성메시지 업로드, 실시간 전사, 음성 응답 생성 등 다양한 음성 워크플로 구축 가능
- 실제 적용 예시로 Antigravity IDE, Carbon 등 구글의 개발자도구와 연계되어 직접 음성 입출력 액션 시현

### Gemini 3.8 Live/Extended Thinking으로 실시간 대화·이미지 인식·텍스트 변환·함수 실행까지 원스톱으로 구현 가능

- Gemini 3.8 Live 모델은 실시간 상호작용(UI: Gemini App)에 적용되어 있으며, Gemini Live API(WebSocket 기반)로 서드파티 통합 가능
- 텍스트, 오디오, 비디오 프레임 등 멀티모달 입력에 동시에 대응하며, 이미지(옷 색상, 문구 등)도 실시간으로 인식해 답변
- Extended Thinking 옵션은 Native Audio Model(실시간 대화) + 백엔드 Reasoning Model(고차 추론)을 결합한 하이브리드 방식
- 대화 중 함수 호출(tool call), 관리형 에이전트와의 연동이 자연스럽게 구현되어 실시간 피드백/상태 전달 가능
- Antigravity 등 실제 제품에서 사용 예, AI Studio의 playground에서 실시간 체험 가능

### 실시간 오디오 에이전트의 성능(정확도, 선호도)은 독립 벤치마크로도 입증되었으며, 사용자의 자연어 대화가 점점 더 부드러워짐

- Arena Preference Elo, 비용대비 성능 등 다양한 벤치마크에서 Gemini Live/Extended Thinking 모델의 우수함 강조
- 재미있는 사실로 사용자들이 더 ‘똑똑하지 않은’(extended thinking이 아닌) Gemini를 더 선호하는 경향도 발견됨
- 라이브 모델과 익스텐디드 씽킹 모델의 차이는 대화의 ‘유창함’과 ‘고차 추론’의 균형, 대기 시간, 도구 호출 빈도 등임

### Github 오픈 예시 및 AI Studio 데모를 통해 손쉽게 자신의 앱에 실시간 Gemini 음성 기능을 통합할 수 있음

- Gemini Live API 데모, 예시 코드들이 GitHub에 공개되어 있어 빠르게 통합 가능
- Ephemeral token 등 토큰·인증 구조로 클라이언트 직접 연결 및 함수호출(툴 콜) 시연
- Antigravity, AI Studio 등 실제 제품에서도 음성 기반 실시간 대화·실행 기능 적용 사례 공개

### Gemini API로 AI 음악 생성(예: Solaria 3 Clip, Lyria 3.5)을 시연하며, 음성 기반 음악 창작도 손쉽게 지원함

- Solaria 3 Clip(짧은 30초 내외), Lyria 3.5(긴 곡 생성) 등 오디오 생성 모델 탑재
- 라이브 주크박스 DJ(실시간 대화형 음악 생성) 데모 시연: 사용자가 장르·가사·스토리 지시, 실시간 생성
- 예시로 “샌프란시스코의 AI 엔지니어를 주제로 한 일본 메탈 음악” 등의 즉흥 생성 사례
- 음악 생성 기능 역시 AI Studio에서 QR코드/앱 형태로 체험 및 앱에 직접 활용 가능

### 회의 등 다중화자 환경에서도 Gemini Live는 각 사람의 발화 구분·요약 및 실시간 기능 연동이 충분히 가능함

- 질의응답에서 ‘여러 사람이 동시에 말하는 회의에서 화자별로 구분해 실제 기능으로 연결 가능 여부’ 질문
- Gemini Live와 에이전트 결합으로 각 화자를 인식하고 발언 취합, 실시간 빌드/구현도 가능
- 이미 기본 데모에서는 프론트엔드 명령(“입력 필드 추가”) 등 실시간 기능 구현 가능성 강조

### 실시간 오디오 모델과 계단형(cascade) 파이프라인 모델은 각각 장단점이 있어, 엔터프라이즈 용도엔 현재 cascade가 유리

- 실시간 네이티브 오디오 모델: 유창한 대화, 지역 특화 발화 이해, ‘마법 같은’ 경험 제공
- 계단형 파이프라인: 각 단계를 개별 벤치마킹·교체·관찰하기 간편해 대규모/기업 환경에 유리
- 예) 개선된 전사, 더 빠른 추론 단계 등 개별 모듈 교체 및 품질 관리가 쉬움
- Gemini 오디오 모델도 점차 기업 수준 신뢰도와 제어력을 갖출 예정, tooling·관찰력 강화 필요성 언급

### Gemini API, Antigravity, Carbon 등 실제 제품 및 요금제, API 티어 관련 실무 정보도 안내함

- AI Studio, Antigravity, Carbon 등 실제 구글 제품/플랫폼에서 Gemini 오디오/음성 모델을 활용 가능
- 요금제: AI Ultra 구독자, pay-as-you-go(사용량 기반), API별 우선순위 티어 존재
- API별 속도·신뢰성 티어, Fast Lane 등 이용 안내 및 문의처(부스 등) 안내
- AI Studio, 앱, API 등 다양한 채널에서 Gemini 오디오/라이브 기능을 조직 및 개발자가 쉽게 도입하도록 설계됨
