---
author: AI Makers Club
pubDatetime: 2026-11-29T23:45:22.941Z
title: "Ontologies as Guardrails for Agents - Frank Coyle, UC Berkeley"
slug: 438fSpJ-FjE
featured: true
draft: false
tags:
  - AI
  - YouTube 요약
  - 자동 업로드
description: "1983년 웨스트코스트 컴퓨터 페어와 8080, 6502 칩 등장 시기의 흥분과, 오늘날 AI 시대의 분위기가 유사함을 밝히며 강연 시작 AI 발전에는 두 가지 계보가 있다고 소개"
---

<div style="text-align: center;">
  <img src="https://img.youtube.com/vi/438fSpJ-FjE/maxresdefault.jpg" alt="YouTube Thumbnail" style="width: 100%; max-width: 640px; height: auto; border-radius: 0.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" loading="lazy" />
</div>

**영상 링크:** [Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](https://www.youtube.com/watch?v=438fSpJ-FjE)  
**채널명:** AI Engineer

## *에이전트의 가드레일로서의 온톨로지: LLM과 지식표현 결합의 실제* 핵심 요약

- 1983년 웨스트코스트 컴퓨터 페어와 8080, 6502 칩 등장 시기의 흥분과, 오늘날 AI 시대의 분위기가 유사함을 밝히며 강연 시작
- AI 발전에는 두 가지 계보가 있다고 소개: 하나는 John McCarthy, Marvin Minsky의 ‘에이전트 기반 AI’, 다른 하나는 아리스토텔레스, Quine, Gruber 등에 뿌리를 둔 ‘온톨로지’
- 최근 신경-기호적 AI(Neuro-Symbolic AI)가 대두되어, 대형언어모델(LLM)의 확률적 추론과 온톨로지의 논리적 제약 결합이 주목받음
- LLM은 정보를 기억하는 데이터베이스가 아니라, 잠재공간 상에서 확률적으로 추론하여 답을 생성하기 때문에 ‘환각(hallucination)’은 결함이 아니라 본질적 특성임
- LLM에 루프(loop)와 같은 튜링 완전(Turing-complete)한 구조가 더해지며 통제가 어려워지고, 이런 위험성 때문에 가드레일 필요성 강조
- 에이전트 루프의 데이터플로우 모델링을 활용해, 프로세스 각 단계 사이에 가드레일(제약)을 삽입함으로써 LLM의 행동을 제어할 수 있음을 실례 코드와 함께 설명
- Claude 등 최신 LLM API들은 세션 및 툴 사용 전/후에 사용자 정의 훅(hook)을 제공, 외부에서 행동을 상세히 제어할 수 있도록 함
- 온톨로지의 실질적 구축 과정과 어려움 예시(핫도그-샌드위치 논쟁), 기존의 공개 온톨로지(schema.org, FOAF, SKOS 등) 활용, 도메인 용어/정의 합의 방식 제시
- 계층구조, 속성정의, 추론 등 온톨로지 구축법을 RDFS, OWL, Knowledge Graph로 연결해 구체적으로 설명
- 검증, 정책, 거버넌스(Shackle, Sparkle, Pydantic, ODRL 등)까지 포함한 AI 시스템 설계의 전체 구조와 도구를 단계별로 상세히 소개

---

## 세부 요약 - 주제별 정리

### AI의 역사적 맥락과 LLM 혁신은 새 이정표를 제시함

- 1983년 샌프란시스코 웨스트코스트 컴퓨터 페어에서 8080(인텔), 6502(모토롤라) 칩 등장, 스티브 잡스/워즈니악의 Apple II 소개 등 하드웨어 혁신의 분위기 언급
- 오늘날 샌프란시스코의 AI 발전과 비교하며, ‘칩’이 아니라 ‘칩이 주는 창의력’(AI, LLM)으로 세대 전환이 이뤄지고 있음을 강조
- 청중에게 “우리는 AI의 중심에 있다”고 환기하며 발표 주제 안내

### AI 발전에는 에이전트와 온톨로지 두 계보가 상호 보완적으로 작용함

- AI에는 두 계보: (1) 에이전트 기반 AI — John McCarthy(인공지능 용어 창시자), Marvin Minsky(‘Society of Mind’ 개념 도입)로 대표
- (2) 온톨로지 — 그리스/아리스토텔레스에서 출발, “존재의 이론” 질문으로부터, Quine의 수리논리학적 접근, Gruber의 “공유되는 개념화의 형식적 명세”라는 현대적 정의로 발전
- 오늘날 LLM이 등장하며 두 계보가 융합: 신경-기호적 AI 등장

### 신경-기호적 AI는 LLM의 확률추론과 온톨로지의 논리 제약을 결합함

- LLM(대형언어모델)은 ‘내부’에서 확률적 추론, ‘외부’에서는 논리적 제약(온톨로지) 필요 — “Inside: Probabilistic, Outside: Logical Constraints”
- AGI나 초지능에 대한 과대한 기대와 달리, LLM이 슈퍼 지능처럼 보이지만 실은 '팩트 저장'이 아닌 '확률적 생성' 방식임을 강조
- LLM은 데이터를 ‘임베딩’이라는 고차원(4096차원 등) 점으로 표현, 그 안에서 입력 토큰에 따라 출력을 생성함
- '환각(hallucination)' 현상은 결함이라기보다 LLM의 본질(인간처럼 창조/예측 본능)임을 설명
- “LLM은 상자 속의 두뇌, 토큰이 들어가고 토큰이 나온다”는 메타포 제시

### 루프와 튜링 완전성이 LLM의 잠재적 위험을 확대시킴

- 루프(loop)가 AI에 무엇을 가져왔는지 컴퓨터 언어(코볼, 포트란, 리스프) 역사와 함께 설명
- Beam과 Jacopini의 증명: 순서, 조건, 루프만 있으면 튜링 호환 시스템이 됨
- LLM이 루프 구조(반복, 조건제어 등) 활용할 수 있게 되면서, 사실상 “무엇이든 계산 가능”해짐 — 통제 필요성 대두
- Boris Cherny, Peter Steinberger 등의 예시 인용: 루프 설계와 에이전트 프롬프트 구조의 중요성 강조

### 에이전트 루프의 실제 내부 구조와 데이터플로우 모델링의 의의를 설명함

- 내부 구조: 사용자 프롬프트를 토큰화하며 LLM(“상자 속 두뇌”)에 전달하는 파이썬 코드가 존재
- 사용 가능한 툴(tool) 목록과 함께 LLM에 전달 → LLM이 사용/매개변수 제안 → 코드 실행 → 결과 반환 → 자연어 응답 생성
- LLM이 응답 ‘정지’(stop)의 다양한 이유: 목표 달성, 토큰 한도 초과, 툴 사용 요청 등, 각 단계별 제약 조건 안내
- while-루프 형태의 코드, API 응답 예시, 툴 호출과 입력/출력 검증 과정을 상세하게 해설

### 데이터플로우 다이어그램을 통해 루프 내 각 단계에 가드레일 삽입 기회가 있음을 보임

- 1960년대부터 활용된 데이터플로우 다이어그램의 장점을 에이전트 구조에 접목
- 루프(while loop)의 각 단계가 분리되며, 그 사이사이에 입력/출력, 툴 사용 등 ‘가드레일’을 배치할 수 있음
- 예시 코드에서 조건 체크, 파라미터 형식 검증, 결과값 검증, 형태(semantics) 검증을 구체적으로 설명

### 최신 LLM 플랫폼(Claude 등)에서는 ‘훅’을 통한 미세한 제어가 가능함

- Claude(Anthropic) 등 Frontier Model API는 세션 시작/종료, 프롬프트 제출, 툴 사용 전/후 실행 등 다양한 이벤트에 커스텀 훅(hook) 기능 제공
- 코드 수정 없이 이벤트 후킹만으로 검증 및 후처리, 권한 요청 수행 등 실질적 가드레일 설계 가능
- 주요 활용 이벤트: pre-tool use, post-tool use, user prompt submit 등, 각 훅마다 업무 지정 가능

### 실생활 예시(핫도그 논쟁)를 통해 온톨로지 정의의 중요성과 난점을 보여줌

- “핫도그는 샌드위치인가?”라는 질문을 던짐으로써, 지식 체계의 정의/합의의 어려움·필요성을 강조
- 일상 사례(핫도그 번이 없을 때 빵으로 대체한 부부의 논쟁)에서 개념정의의 주관성 보여줌
- 온톨로지의 구성 체계: (1) 용어집(택소노미) 합의 → (2) 클래스/속성 정의(온톨로지) → (3) 지식그래프(사실 기반 그래프) → (4) 제약/가드레일 적용 순서로 단계화

### 기존 온톨로지(FOAF, schema.org, SKOS 등)와 ‘ONTO Explorer’를 활용해 쉽고 빠른 온톨로지 구축을 권장함

- FOAF(친구 네트워크), schema.org(주문, 고객 등 비즈니스 개념), SKOS(개념 배열 방식) 등 다수의 공개 온톨로지를 활용할 것 권고
- 전문가 상향식(Top-Down) 정의와 사용자/고객의 하향식(Bottom-Up) 용어 수집 병행의 장점 강조
- ‘ONTO Explorer’(Code Supreme AI에서 제공): 도메인 설명 입력→관련 온톨로지 자동 검색/제안, 샘플 도메인 및 용어 매칭 기능 시연
- 각 온톨로지별 핵심 설명과 용어/개념 표시, 탐색 편의 제공

### RDFS, OWL 등 표준 도구를 통한 계층, 속성, 추론 등 온톨로지 구축 방법을 구체적으로 설명함

- 계층구조: (예) ‘고객’은 ‘사람’의 하위, ‘엘리트 고객’은 ‘고객’+‘사람’의 하위 등, OOP(객체지향) 구조와 유사
- RDFS 활용: (예) customer와 product사이의 orders 관계 정의 → domain, range 지정 → triple inference를 통한 지식 확장 가능
- OWL(Web Ontology Language)로는 추이성(transitive, ex: 덴버-콜로라도-미국) 및 역속성(inverse, ex: ‘Anna orders mug’ ↔ ‘mug ordered by Anna’)을 정의
- 고유성과 병합: owl:sameAs 이용, 다른 이름의 동일 엔터티 통합 가능
- 기존 ERD와 달리, Knowledge Graph 관계자체도 엔터티로 속성(생성자, 출처 등) 부여 가능
- provenance(근원성) 처리의 예시(엔터티/액티비티/주체를 통한 정보 출처 기록)

### 데이터 검증·정책·거버넌스 도구(Shackle, Pydantic, Sparkle, ODRL 등)를 결합해 온톨로지 기반 시스템의 신뢰성을 높임

- Pydantic: 필드 유효성 검사, 정규식 등으로 LLM 생성값 검증(예: 환불정보 정규식 형태 체크)
- Shackle: JSON 등 데이터 ‘형태’(shape) 제약조건을 검증(min/max count 등)
- Sparkle: 온톨로지 기반 쿼리언어로 지식기반에 질의/사실 검증 가능
- Swirl: 논리 규칙/정책 언어
- 정책/거버넌스 확장 도구: ODRL(정책표현), PROV-O(정보 근원성 모델) 등 권고
- LLM의 행동을 온톨로지/정책/논리적 가드레일로 둘러싸 통제 체계 완성

### 실패 없는 창조적 시도를 권유하며, 온톨로지 실천의 종합적 가치를 강조함

- “실패/성공 개념 없이 시도 자체를 존중하라”(Sister Corita Kent, John Cage)의 인용으로 강연 마무리
- ‘ONTO Explorer’ 및 Code Supreme AI 사이트 안내와 함께, 실생활 속 온톨로지적 관점의 중요성 제시(“핫도그를 먹을 때 온톨로지를 생각하라”)
