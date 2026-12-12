# Den Wiki Log

> 추가 전용 (append-only). LLM이 자동 관리합니다.

## [2026-12-13] create | 가게 정보를 쓰는 서비스의 데이터 설계

- created: [[place-data-sourcing-and-lifecycle]] — 카페·식당 같은 가게 정보를 바탕으로 서비스를 만들 때 데이터를 어디서 가져오고 어떻게 넣고 고치고 지우며, 출처에 없는 가게와 속성을 어떻게 채우는지 일반화해 정리. 공공 상가 데이터(분기)와 영업 신고 기록(매일)의 역할 분담, 지도 서비스 검색 결과의 저장 금지, 자체 고유 번호, 사라진 가게를 지우지 않는 규칙, 이용자 임시 등록(이름 입력·주소 고르기·지도에 찍기)과 관리자 합치기, 이름 표로 프랜차이즈 판정. 숫자는 2026년 12월 카페 데이터로 직접 계산한 사례 값. develop/architecture.

## [2026-12-09] create | 『AI 머니 전쟁』 강정수 인터뷰 팩트체크

- created: [[kang-ai-money-war-factcheck]] — 지식인초대석 EP.194(강정수 박사, 웅진 지원 영상)에서 검증 가능한 사실 주장 54개를 뽑아 촬영일(2026-11-24) 기준으로 판정하고, 책 『AI 머니 전쟁』(5인 공저, 2026-11-30) 공개 목차 1~10장·부록 2에 배치해 보강. Anthropic S-1·Nvidia·Alphabet 8-K·EIA·USGS·WHO 등 1차 출처 위주, IFCN 원칙과 PolitiFact 척도 적용, 반대 검토로 1건 상향(SpaceX 건설비, 자막 오인식 H100→Hut 8)·1건 판정 불가 전환(원전 ○기), 부정적 판정 숫자는 원본 음성을 두 음성 인식 모델로 재확인. 출처 보강 두 라운드로 54개 모두 자료 5곳 이상·52개는 독립 출처 5곳 이상(나머지 2개는 회사 내부 정보라 판정 불가·시도 내역 명시), 판정 5건 조정(구글 검색 이익률은 반독점 판결문으로 상향, 원전 3기는 음성 재확인으로 부정확 확정). 서점 미리보기 26쪽·출판사 발췌·정식본 서평 약 55건·저자 다른 출연 8건 자막으로 책 1~7장과 대조("4개의 시계"는 방송판 기술·수익·건설·금융 vs 정식본 칩·공사·빚·계약). 큰 그림은 대체로 맞고 구체 숫자(53/35/18%, 82만 TPU, 15GW, 120%)는 공시와 다름. research.

## [2026-11-25] create | 데이터 엔지니어 직무 이해: 역할, DBA와의 차이, DW 모델링, AI Agent용 데이터, 채용 판단 기준

- created: [[data-engineer-role-dba-dw-kb-guide]] — 데이터 엔지니어의 역할을 묻는 대화를 독립 참고 문서로 정리. 핵심 업무와 기술 스택, DBA와의 담당 구간 차이, DW 모델링을 데이터 엔지니어가 하는 이유와 Star Schema·grain·SCD 예제(PostgreSQL), DW는 수치 전용이 아니라 정형 데이터 저장소라는 정정, AI Agent KB용 비정형 문서의 저장 위치, DW 데이터를 RAG에 넣지 않는 주된 이유가 embedding의 숫자 약점이 아니라 top-k 검색으로는 집계가 불가능한 구조라는 점, 데이터 엔지니어 채용 판단 요소 6가지. [[managed-rag-search-services-comparison]]와 연결. 새 카테고리 develop/data-engineering.

## [2026-11-17] create | 사내 Wi-Fi(802.1X)에 리눅스 서버 연결하기

- created: [[wifi-8021x-linux-server-and-nac]] — 유선으로 운영하던 Ubuntu 서버를 사내 Wi-Fi로 옮기려던 사례를 따라가며 정리한 독립 참고 문서. IP와 MAC이 둘 다 필요한 이유, ARP, DHCP와 주소 고정, ping 기준 상대, 802.1X(PEAP·MSCHAPv2·RADIUS)와 CA 인증서 서명 검증, NAC와 ZTNA, netplan 설정·연결 스크립트, 인증은 통과했으나 접근 제어로 통신이 차단된 원인의 진단 기법. 회사 식별 정보는 대체 값으로 익명화. develop/network.

## [2026-11-04] update | OAuth state와 code_verifier 비교 문서의 회사 식별 정보 제거

- updated: [[oauth-state-vs-code-verifier]] — 특정 회사·서비스명과 도메인을 일반 OAuth 용어(클라이언트 앱, ID 제공자, 인증 서버, client.example)로 바꿈. 1장의 ASCII 도식은 mermaid 시퀀스 다이어그램으로 교체. security.
- updated: [[oauth2-oauth21-oidc-primer]] — 회사·서비스명, 도메인, 내부 문서 제목을 일반 용어(클라이언트 앱, IdP 서비스, 인증 서버, example 도메인)로 바꿈. 16장의 진행 상태·일정 서술은 일반 점검 항목으로 고쳐 씀. security.

## [2026-11-03] create | OAuth state와 code_verifier 비교

- created: [[oauth-state-vs-code-verifier]] — 두 서비스 사이의 계정 연동 동선을 검토하며 헷갈린 state와 code_verifier의 차이를 따로 정리. 막는 공격의 방향, 검사 주체와 시점, CSRF가 세션 탈취가 아닌 이유, PKCE의 부수적 CSRF 방어(RFC 9700), state를 relay/info 조회 키로 쓰는 연동 사례, nonce 구분. [[oauth2-oauth21-oidc-primer]]와 연결. security.

## [2026-11-03] create | OAuth 2.0·2.1·OpenID Connect 입문서

- created: [[oauth2-oauth21-oidc-primer]] — 두 서비스 간 인증 연동 논의를 정리한 뒤 원문 대조와 독립 리뷰로 오류를 고치고, 빠진 주제(인가 오류, 동의 화면, 토큰 폐기·조회, 세션·로그아웃, SPA·BFF, 네이티브 앱, 확장 표준, 공격 35가지의 원리와 방어, 체크리스트)를 보강한 18장 + 부록 2개 입문서. OAuth 2.1은 초안 17판 기준. 보류 중인 연동 결정 5건은 결정 사항으로 다루지 않음. 기존 [[oauth2-concept-explainer]]는 그대로 두고 링크로 연결. security.

## [2026-10-23] update | SigNoz·OTel APM 문서의 나머지 다이어그램 정렬 수정

- updated: [[signoz-otel-apm-architecture]] — 한글 두 칸 폭 때문에 테두리가 어긋난 상자 다이어그램 7개(span·metric 비교, 패키지 구성, SDK 내부, Datadog 비교, Operator·파이썬 몫, 수집 경로 A·B·C, 알림 채널·규칙)를 화면 폭 기준으로 다시 그림. 상자 없는 그림 13곳은 열이 어긋난 화살표·주석·두 번째 열의 위치만 맞춤(내용은 그대로). develop/observability.

## [2026-10-22] update | SigNoz·OTel APM 문서의 전체 그림 다이어그램 정렬 수정

- updated: [[signoz-otel-apm-architecture]] — 2절 "전체 그림" ASCII 다이어그램이 한글 두 칸 폭 때문에 테두리가 어긋나던 것을 화면 폭 기준으로 다시 그림. 좌우 배치를 위아래(앱 클러스터 → 관측 클러스터)로 바꾸고, 로그 수집 agent와 CloudWatch 경로가 query-service·화면이 아니라 OTel Collector로 들어가도록 화살표를 바로잡음. develop/observability.

## [2026-10-14] create | 관리형 RAG 검색 서비스 비교: Vertex AI Search(현 Agent Search)와 대안들

- created: [[managed-rag-search-services-comparison]] — 관리형 RAG 검색 서비스를 완전 관리형·검색 엔진형·부품형 세 유형으로 나누고, 다섯 단계 관리 범위·과금 구조·한국어 법령 검색 관점(형태소 분석, 조문 단위 chunk, 한국 리전의 저장/처리 구분)·애널리스트와 커뮤니티 평가로 비교. 주장 91개를 독립 출처/1차 자료 2종으로 재검증해 정정 반영(Agent Search 월 10만 쿼리 $135, Bedrock userContext 누락 시 0건, OpenSearch 관리형 nori는 선택형 plugin, Gartner Leader 6곳 등). OpenSearch 3.9.0에서 nori + delimiter chunking 예제 실측(max_chunk_limit 기본 100 함정). 회사 고유 내용은 일반화. ai-engineering.

## [2026-10-14] create | Kubernetes 파드 CPU·메모리 지표 읽는 법: request, limit, 사용률

- created: [[k8s-pod-cpu-memory-request-limit]] — SigNoz 파드 목록의 CPU/Mem Req·Limit Usage 컬럼이 실제 사용량 하나를 request·limit 두 기준선으로 나눈 비율임을 검산으로 확인. 보장(request 이하)·경합(request~limit, 노드 붐빌 때 request 비율 분배)·throttling(limit 도달) 구간 구분과 대응 차이, limit은 노드를 나눈 몫이 아닌 독립 상한(overcommit 허용, 메모리는 위험), request 증가 시 Pending·rolling update 추가 자리·replica 곱, manifest 단계 검증 한계(조각남·시점 차이)와 ResourceQuota·dry-run·cluster-capacity·progressDeadlineSeconds, 평균값과 100ms CFS 주기 함정. develop/k8s.

## [2026-10-02] create | SigNoz와 OpenTelemetry로 구성하는 Python 서비스 APM 아키텍처

- created: [[signoz-otel-apm-architecture]] — OTel 신호(span·metric·log)와 패키지 5종(API·SDK·Exporter·계측·자동 로더)을 구분하고, 자동 계측을 실제 소스(opentelemetry-instrumentation 0.66b0·SDK 1.45.0)로 추적: sitecustomize → initialize() → entry point → wrapt 바꿔치기(httpx·asyncpg·FastAPI), console exporter 재현. k8s OTel Operator 주입(init container cp, PYTHONPATH 접두·접미, 기본 OTEL_* 값)을 Operator 소스로 확인하고 OTel 없는 venv에서 재현 — Operator 패키지가 앱 site-packages보다 먼저 로드됨. OTel Collector=Datadog Agent 대응, 직접 전송 vs Agent 경유, OTLP·ClickHouse. 자동 계측 한계(aiobotocore가 _make_api_call 덮어씀, LLM SDK, 큐 경계 trace), Langfuse 전역 provider 공유로 생기는 두 충돌. SigNoz Services RED(진입점 span 기준)·워커 함정·Breakdown 부재·CloudWatch 별도 경로(One-Click은 Cloud 전용)·대시보드 JSON·알람(채널/규칙 분리, 코드 관리)·역할(Editor, custom role은 Enterprise). 운영 원칙: P50·P90·P99와 꼬리 증폭, Apdex 부적합 조건, 샘플링, cardinality, 임계값·판정 창. 회사·도메인 고유 내용은 일반화. develop/observability.

## [2026-09-30] create | Amazon SQS CloudWatch 지표 해설: 의미, 관계, 모니터링 방법

- created: [[sqs-cloudwatch-metrics-guide]] — SQS 지표 12종을 상태 지표(Approximate…, Maximum)와 사건 지표(NumberOf…, Sum)로 나눠 해설. Age(대기 시간)와 Visible(대기 건수)의 차이와 FIFO 그룹 막힘, NotVisible>GroupsWithInflight가 뜻하는 소비 규칙 위반(콘솔 폴링 등), EmptyReceives는 호출 수라 소비자 수와 대응하지 않음, FIFO 중복 제거(5분 창·성공 응답 후 미전달·삭제 후에도 기억), 지연 전송 용도와 FIFO 메시지별 지연 불가, 소비자 증설 판단 순서, Terraform 알람·CLI·boto3 예제. develop/observability.

## [2026-09-03] create | 업의 본질·기술 이해도·인문학적 소양 종합 검증

- created: [[business-essence-tech-and-humanities]] — 독서 중 접한 이건희 귀속 인용문("업의 본질을 꿰뚫는 통찰력은 높은 기술 이해도와 인문학적 소양에서 나온다")을 출발점으로, 백엔드 개발자 → AI Agent/LLM 개발 → CTO → CEO 경로의 실천 방안을 도출. 8개 축(원전 검증/기술 깊이/인문학 개념/리더십 경로/리소스 큐레이션)과 4개 페르소나(회의론/현장 CTO/인문학 옹호/한국 시장)를 서로 반박하도록 병렬 배치. 핵심 결과: ① **인용문이 이건희의 말로 확인되지 않음** — 완전일치 검색 4종 0건, 위키인용집·나무위키·어록집 부재, 3개 조사가 독립적으로 "이건희의 인문학 발언 확인 불가" 결론. "기술+인문학"의 실제 출처는 2011년 잡스 iPad 2 키노트이며 20년 간격 합성물(경향신문 2013 '아이폰 인문학') ② 대신 확인된 그의 실제 발언("영화를 시각을 바꿔가며 여러 번 본다" = 목적이 교양이 아니라 **사고 훈련**이라 본인이 명시)이 더 조작적 ③ "업의 개념"은 Drucker→Levitt Marketing Myopia(HBR 1960) 계보의 표준 도구이며, **재정의에는 대칭적 오류(marketing hyperopia/macropia)가 존재** — Cognition vs Anthropic이 하루 차이로 정반대 결론을 낸 사례로 "정답이 아니라 조건"임을 실증 ④ **네 페르소나가 독립적으로 같은 결론에 수렴**: "당신은 지금 무엇을 세고 있는가" ⑤ 인문학 실증 판정 — Flynn & Quinn S&P500 CEO 502명 전수에서 "인문학 34.3%"는 경제학·수학 포함한 착시이고 협의 인문학은 8.4%, 졸업자 대비 배출확률 **영문학 0.08 vs 경제학 1.00**(원문 Table 1·5 직접 대조), Mellon 재단 위촉 연구 2건 모두 "효과 확인 안 됨", 인문학→경영성과 인과 연구 0건, Kidd&Castano 재현 실패, 관점취하기 25개 실험 효과 부정 ⑥ 살아남은 것 — Chang et al. **1시간 미만 훈련이 Brier 점수 6~11% 개선**, Obermeyer Science 2019 **예측 정확도로 안 잡히는 개념 정의 오류**(흑인 환자 추가돌봄 17.7%→46.5%) ⑦ Lacerenza 335개 표본 메타분석에서 **자기주도 학습(혼자 책 읽기·온라인 코스)이 가장 효과 낮은 형태** → 실천안을 전부 산출물·채점 형태로 설계 ⑧ Wasserman **성공의 역설**(제품 완성·대형투자가 교체 확률을 올리고, 유일한 완충이 내부자 지분 과반, 위험비 0.030) ⑨ 한국 시장 — 2026 상반기 벤처투자 +54.3%(역대 최대)인데 **피투자기업·초기기업은 감소**, 60개 URL에서 배경 확인된 현직 CTO 단 1명(**CTO 자리의 비가시성**), "네트워크 병목"은 근거 0인 통념 ⑩ **백엔드 경력이 Anthropic 에이전트 플랫폼 공고 첫 문장이 호명하는 자격요건**이고 OpenAI Codex는 LLM 지식을 "Bonus"로 분류. ⚠️ 조사 중 **에이전트 조작 1건 발생**(한국 기술 리더 23인 인명·URL·인용문 전부 날조) — 자진 신고 후 즉시 격리하고, 핵심 수치 3건(Flynn&Quinn Table 1·5, Mellon 결론문, Abrami 341개 효과크기)은 오케스트레이터가 원문 파일을 직접 열어 재검증. 내 조사 지시의 전제 오류 3건(Vogels 글·Fowler 글·한국CTO클럽 미존재)도 에이전트가 적발. 산출물: 마크다운 본문 + 단독 실행 HTML 리포트(`business-essence-tech-and-humanities.html`, 검증 등급을 좌측 레일에 세로 정렬한 감사 원장 레이아웃, 고운바탕+IBM Plex Sans KR/Mono, 라이트·다크 양쪽 대응). research.

## [2026-08-26] create | 법인 폐업·해산·청산 세무 신고의무 정리

- created: [[corporate-liquidation-tax-filing]] — 가족법인 폐업 후 잔여자금 인출·미신고 세금 대응을 상담하며 확인한 법적 근거를 정리. 핵심 내용: ① 세무서 폐업신고와 상법상 해산·청산은 별개 절차(상법 제245조·제542조① — 해산 후에도 청산 목적범위 내 존속)이며 등기부 "현재 유효사항"에 해산 기재가 없으면 정상 영업 법인 상태 ② 미청산 법인은 소득 0원이어도 법인세(3개월)·법인지방소득세(4개월) 신고의무가 계속됨(법인세법 제60조③, 지방세법 제103조의23⑤) ③ 폐업사실증명원·완납증명서는 세금 정산이나 신고 완료를 증명하지 않음(국세징수법 제107조② — 체납액은 "이미 확정된 세액" 기준) ④ 무신고 부과제척기간 7년(국세기본법 제26조의2), 무신고가산세 20%/40%와 기한후신고 감면 구간(1개월 50%~6개월 20%, 이후 감면 없음) ⑤ 정식 해산·청산 절차(주주총회 특별결의→해산등기→청산인→채권자공고 2개월↑→지분비율 분배→청산종결등기)와 청산소득 법인세(제79조)·의제배당(소득세법 제17조②3호) ⑥ 홈택스·위택스로 미신고 세목 확인하는 절차. legal.

## [2026-08-20] create | dd.trace_id vs correlation_id

- created: [[dd-trace-id-vs-correlation-id]] — tax-agent 저장소의 `consult-task-engine`/`consult-task-orchestrator` 로깅에 correlation_id를 도입하기로 하던 중, Datadog APM의 `dd.trace_id`와 의미가 겹치지 않는지에 대한 논의를 정리. 핵심 내용: ① Datadog 공식 문서로 확인한 예약 속성(`host`/`source`/`status`/`service`/`trace_id`/`message` 6개)과 `ddtrace`가 자동 주입하는 `dd.*` 필드 — `correlation_id`라는 이름 자체는 충돌하지 않음(단, 접두사 없는 `trace_id`는 피해야 함) ② 진짜 질문인 "의미적 겹침"에는 정직하게 답변 — APM이 잘 계측된 단일 실행 안에서는 실제로 중복이라고 인정 ③ 트레이스가 구조적으로 못 하는 세 가지(시간을 못 거슬러 올라감, 재시도 시 트레이스 단절, SQS/SNS 큐 경계에서 전파 안 됨 — Datadog 자체 GitHub 이슈로 확인)를 correlation_id가 메꾸는 방식 정리 ④ "현미경(dd.trace_id, 실행 1건 내부) vs 책갈피(correlation_id, 여러 실행에 걸친 업무 단위)" 역할 분담 다이어그램. develop.

## [2026-08-19] create | 루브릭(Rubric) 개념 정리

- created: [[rubric-evaluation-criteria]] — `ce-resolve-pr-feedback` 스킬의 `evaluation-rubric.md`를 계기로 "루브릭"이 무엇인지 짚어본 대화를 정리. 핵심 내용: ① 어원(라틴어 rubrica → 20세기 교육 채점 기준표 → 최근 LLM-as-judge로 전이)과 AI 고유 용어가 아니라는 정정 ② 에세이 채점 루브릭 예시로 구체화 ③ `ce-resolve-pr-feedback`의 판정(verdict: fixed/not-addressing/declined/replied/needs-human)과 교육 루브릭의 대응 관계 ④ Golden Set과의 관계 — "골든 셋은 루브릭 통과작"이라는 사용자 프레이밍을 구축 단계(맞음)와 평가 단계(방향 반대, 루브릭이 골든 셋을 참조)로 나눠 정정, Reference 기반/Rubric 기반/혼합 3가지 채점 방식 다이어그램 ⑤ 업무 카드 자동 생성 워크플로우 사례로 생성 전 기준(템플릿/스키마/Acceptance Criteria)과 생성 후 기준(rubric)을 구분 ⑥ 최종 판별 규칙 — "판정 대상이 이미 존재해야 rubric". ai-engineering.

## [2026-08-17] create | Gemini API vs Vertex AI 응답 품질 차이 Fact-Check

- created: [[gemini-api-vs-vertex-ai-response-quality-factcheck]] — 중단된 Claude Code Workflow를 이어받아 Gemini Developer API(AI Studio)와 Vertex AI의 응답 품질 차이에 관한 7개 주장을 15개 관점으로 재검증. 이미지 258↔1,806토큰은 특정 GitHub 로그로 확인되지만 공식 원인·보편성이 없어 Confirmed→Likely로 조정, AI Studio 품질 우위 포럼 보고는 존재하나 설정 미통제·선택 편향·반대 사례로 플랫폼 전체 우열은 Uncertain, 샘플링 기본값은 양쪽이 사실상 같아 차이 원인 가설을 미검증으로 판정. Safety probability/severity 차이, 일반 모델 호출의 Search grounding opt-in, 동일 weights 미보장, DOJ FastSearch 자료의 정확한 범위(소비자 Gemini 앱 vs 제3자 Vertex grounding)를 정리하고 실제 세금 문서 A/B 평가 프로토콜 포함. 기존 [[vertex-ai-gemini-agent-migration-deep-research]]와 양방향 링크. gen-ai.

## [2026-08-15] create | Gemini API → Vertex AI 전환 Deep Research

- created: [[vertex-ai-gemini-agent-migration-deep-research]] — Gemini API(Google AI Studio)를 직접 호출해 AI Agent를 개발해온 팀이 Vertex AI 경유 호출로 전환할지 검토하기 위한 실무 조사. 5개 독립 리서치 에이전트(핵심 기술 차이/SDK 마이그레이션/Agent 개발 프레임워크/엔터프라이즈 보안·비용·관측성/실무 마이그레이션 경험) 병렬 조사 후 교차검증·종합. 핵심 발견: ① "Vertex AI"가 2026-04-22 Google Cloud Next '26에서 "Gemini Enterprise Agent Platform"으로 리브랜딩(API 엔드포인트·IAM 역할명·SDK 패키지명은 하위호환 유지) ② AI Studio 표준 API 키가 2026-09부터 전면 거부(서비스 계정 결합 키만 허용) ③ SDK는 `google-generativeai`(2025-11-30 지원 종료)→`google-genai` 통합 SDK로 전환, `vertexai=True`→`enterprise=True` 파라미터 리브랜딩(레거시 여전히 동작) ④ 독립 벤치마크상 AI Studio가 Vertex AI보다 latency 실측 우위(통념과 반대) ⑤ ADK(Agent Development Kit)/Agent Studio(구 Agent Builder)/Agent Runtime(구 Agent Engine)/A2A/MCP 프레임워크 지형과 역할 구분. IAM 최소권한·Workload Identity Federation·VPC-SC·CMEK·비용 최적화(Context Caching/Batch API/Provisioned Throughput)·관측성(OpenTelemetry) best practice와 Python 코드 예제(SDK 초기화/스트리밍/함수 호출/ADK+MCP 연동) 포함. gen-ai.

## [2026-08-15] update | Mutation Testing 노트에 실무 적용 판단 섹션 추가

- updated: [[mutation-testing-deep-dive]] — 개인 전역 CLAUDE.md의 `[Happy]`/`[Boundary]`/`[Error]` 테스트 카테고리 규칙을 coverage 툴로 대체할 수 있는지에 대한 이전 논의를 "실무 적용" 섹션으로 추가. 카테고리별 coverage 대체 가능 여부 표(`[Error]`는 branch coverage로 대부분 대체 가능, `[Boundary]`는 같은 분기의 다른 값 구분 불가로 대체 불가), 대안 비교표(A. 순수 coverage / B. branch coverage+mutation testing 병행(추천) / C. 완전 삭제)를 포함. develop.

## [2026-08-15] create | Mutation Testing 개념 정리

- created: [[mutation-testing-deep-dive]] — superpowers TDD(Test-Driven Development) 스킬 및 사용자 CLAUDE.md의 Happy/Boundary/Error 테스트 카테고리 규칙이 중복인지 논의하던 중, 대안으로 언급된 coverage 툴 vs mutation testing 비교 대화를 정리해 신규 작성. 핵심 내용: ① mutation testing의 정의 — "테스트가 실행됐는가"가 아니라 "테스트가 실제로 버그를 잡아내는가"를 검증 ② 동작 원리(mutant 생성 → 테스트 재실행 → killed/survived 판정) ③ `email=None` 레거시 계정 시나리오로 line/branch coverage 100%여도 버그가 남을 수 있음을 예시로 검증 ④ coverage 종류별(line/branch/mutation) 비교표, 언어별 도구(mutmut, Stryker, go-mutesting, PIT) 정리. vault 내 기존 [[spring-di-bean-test-deep-dive]]에 PIT/pitest 한 줄 언급만 있던 것을 계기로 별도 심화 노트로 분리. develop.

## [2026-08-12] update | A2A Discovery 메커니즘 상세 보강 (organize 병합)

- updated: [[a2a-protocol-agent-to-agent-deep-dive]] — "Client Agent가 Remote Agent의 Agent Card를 첫 조회하는 방법"과 "Discovery를 생략하고 URL만으로 직접 호출 가능한지"에 대한 후속 질문·조사 내용을 organize 스킬로 병합. 3️⃣ 아키텍처 섹션에 신규 소제목 "🔍 Discovery 상세 메커니즘" 추가: ① Well-Known URI 방식의 표준 경로(`/.well-known/agent-card.json`, RFC 8615 기반)와 조회 절차 ② 인증된 확장 카드(Authenticated Extended Card, v1.0부터 `GetExtendedAgentCard`로 메서드명 변경) 흐름 ③ "Discovery(선택) vs Invocation(필수)" 2계층 모델로 Direct Configuration이 스펙상 정식 허용된 생략 경로임을 GitHub 공식 문서 원문(`docs/topics/agent-discovery.md`)으로 확인, 단 URL 외 전송방식/메서드계약/인증방식 3가지가 추가로 필요함을 표로 정리. 7️⃣ 주의점에 "공개 카드 자체의 노출 위험"(인증 없이 조회 가능한 `/.well-known/agent-card.json`에 민감정보를 넣으면 안 되는 이유) 보강. Sources 3건(a2a-protocol.org agent-discovery, GitHub 원문, a2aprotocol.ai 확장 카드 워크플로우) 및 Research Metadata 갱신(WebSearch 8→11, WebFetch 4→8). gen-ai.

## [2026-08-12] create | A2A (Agent2Agent) Protocol 개념 Deep Dive

- created: [[a2a-protocol-agent-to-agent-deep-dive]] — vault에 A2A Protocol 전용 문서 부재를 확인(기존 [[genai-rag-agent-llm-workflow-concepts]]에 1줄 언급만 존재)한 후 concept-explainer + deep-research 프로토콜(WebSearch 7회 + WebFetch 4회, 출처 10개)로 신규 작성. 핵심 내용: ① A2A 정의·탄생 배경(2025-04-09 Google 발표 → 2025-06-23 Linux Foundation 기증 → 2026-04 v1.0 정식 릴리스, 150+ 조직 지지) ② Agent Card/Task/Message/Artifact/Skill 5대 구성 요소와 Task 상태 머신(submitted/working/input-required/auth-required/completed/failed/canceled/rejected) ③ 전송 계층(HTTP+JSON-RPC 2.0/REST/gRPC/SSE)과 인증 방식(API Key/OAuth 2.0/OIDC/mTLS) ④ MCP(수직: agent→tool)와 A2A(수평: agent↔agent)의 역할 차이 및 상호 보완 관계, ACP가 2025-08 A2A 프로젝트로 흡수된 배경 ⑤ N² 확장성 문제·신뢰 메커니즘 미흡·통합 관측성 도구 부재 등 실무 비판(N² 연결 문제, Tool Squatting, Agent Card Context Poisoning) ⑥ "150개 조직 지지"와 "실제 90일+ 프로덕션 운영"의 차이를 지적하는 신중론까지 균형 있게 포함. gen-ai.

## [2026-08-07] create | AWS VPC 네트워킹 아키텍처 종합 정리

- created: [[aws-vpc-networking-deep-dive]] — concept-explainer + deep-research 프로토콜과 AWS 공식 문서(AWS Knowledge MCP) 검증을 거쳐 신규 작성. 대화가 VPC 기초 질문에서 시작해 여러 정정 라운드를 거치며 심화된 내용을 목차 구조로 재배치. 핵심 내용: ① Public/Private Subnet 정의와 ECS Fargate+ALB 기반 Hello World API 아키텍처 ② VPC Peering vs Transit Gateway 비교와 "VPC 10개 미만" 권장 근거(n(n-1)/2 완전연결 수식, quota 50/125) ③ VPC Endpoint(Gateway/Interface)로 NAT을 대체할 수 있는 조건 — AWS 서비스 트래픽만 가능, 외부 SaaS 호출은 여전히 NAT 필요 ④ Lambda VPC 모드의 정확한 네트워킹 모델(Hyperplane ENI)과 "API Gateway 트리거 여부와 VPC 모드는 독립적 축"이라는 오해 정정 ⑤ SQS/SNS는 VPC 모드가 없고 VPC Endpoint(발행 방향)만 존재한다는 일반화 ⑥ SNS는 private HTTP(S) 엔드포인트로 직접 push할 수 없다는 공식 제약(Lambda/SQS 구독은 Invoke/SendMessage API라 예외)과, 이를 사용자의 실제 2022~23년 MSA 브로커 경험(SQS 없이 SNS→서비스 직결, 서비스가 private subnet)과 대조 검증한 결과 — ALB/NLB가 실제 진입점이고 컴퓨트만 private subnet이었던 것으로 확인. 전체를 관통하는 원칙("Public Subnet 진입점 없이는 아무것도 Private Subnet으로 들어올 수 없다")으로 마무리. develop.

## [2026-08-05] update | Terraform Core·terraform init 오해 정정 보강
- updated: [[terraform-concept-deep-dive]] — 대화 중 사용자 질문(`terraform init`이 `git init`처럼 skeleton을 생성해주는지, Terraform Core가 무엇인지) 계기로 두 부분 보강. ① 섹션 2에 "Terraform Core ↔ Provider 관계" 소절 신규 추가 — HashiCorp 공식 문서(`how-terraform-works`) 원문 확인 기반, Core의 5대 책임(설정 해석/State 관리/Resource Graph 구성/Plan 실행/RPC 통신)과 Provider가 별도 프로세스로 실행되며 RPC(원격 프로시저 호출)로 통신하는 구조 설명 ② 섹션 3의 `terraform init` 단계에 "`git init`과 달리 코드 skeleton을 생성하지 않으며, `.tf`가 이미 존재한다고 가정한다"는 흔한 오해 정정 콜아웃 추가, 공식 문서(`cli/commands/init`) 원문 인용. Sources 15~16번, Research Metadata 후속 보강 항목 추가. develop.

## [2026-08-05] create | Terraform Concept Deep Dive 신규 작성
- created: [[terraform-concept-deep-dive]] — vault 내 Terraform 전용 개념 문서 부재를 확인한 후 concept-explainer + deep-research 프로토콜로 신규 작성. 핵심 내용: ① HCL/Provider/State/Plan-Apply 아키텍처와 동작 흐름 ② Terraform vs OpenTofu vs Pulumi vs AWS CDK 비교 매트릭스 ③ 2023년 8월 BSL(Business Source License) 라이선스 전환과 OpenTofu 포크 배경(Open Terraform Manifesto, Linux Foundation 편입, 2024년 4월 cease-and-desist 분쟁)을 타임라인으로 정리 ④ 2025년 2월 IBM의 HashiCorp 인수 ⑤ state 관리 안티패턴(로컬 저장, 잠금 미적용, 모놀리식 state, 콘솔 수동 변경). 검증 과정에서 WebSearch AI 요약이 제시한 Terraform 최신 버전(1.15.2/1.15.4, 2026-05)을 GitHub 공식 릴리즈 페이지 직접 확인으로 v1.15.8(2026-07-08)로 정정했고, "IBM 인수 후 38% 사용자 이탈 의향"·"OpenTofu 연 300% 성장/1000만 다운로드" 수치는 원문 재확인 결과 출처·방법론이 불명확해 미검증으로 표시. develop.

## [2026-07-23] create | PRD 작성 실전 체크리스트 (실제 사내 PRD 리뷰·재작성 기반)
- created: [[prd-writing-checklist]] — 실제 사내 AI Agent PRD(세무상담 라우팅 에이전트)를 처음부터 끝까지 리뷰·재작성하는 과정에서 도출한 실전 적용 기준 정리. [[prd-templates-and-writing-guide]](외부 리서치 기반 개념/템플릿 참고서)와는 성격이 달라(이 문서는 외부 출처 없이 실제 문서 리뷰 대화에서 도출) 별도 파일로 분리하고 상호 링크. 핵심 내용: ① 컴포넌트 명칭 사용 기준 — "외부에 이미 존재하는 실체(Payroll Agent)"는 유지, "이 PRD가 새로 발명한 내부 구조(Router/Task Agent)"는 순화 ② timeout/fail-closed/API/로직/kill switch 등 엔지니어링 용어 순화표, 단 recall처럼 순화하면 다른 지표와 혼동되는 전문용어는 정확한 용어+쉬운 병기 유지 ③ recall/precision/accuracy 각각이 무엇을 측정하는지와 이 프로젝트가 recall+취소율(precision 대리지표)을 쓰고 accuracy를 안 쓰는 이유 ④ Acceptance Criteria는 조건부 규칙만 Given/When/Then, 불변식·지표 게이트는 서술 유지 ⑤ 문서 분량 실측 결과 핵심 제품 서사가 15%뿐이었던 사례 기반 장황함 방지 원칙 ⑥ 리스크(오너+기한 필수) 작성 기준. 마지막에 10개 항목 종합 체크리스트 포함. product-management.

## [2026-07-22] update | PRD의 AI/Agent 제품 특수 원칙 추가 (PRD-ERD What/How 경계)
- updated: [[prd-templates-and-writing-guide]] — 실제 사내 AI Agent PRD(세무상담 라우팅 에이전트) 리뷰 과정에서 나온 질문 — "PRD에 엔지니어링 내용이 이렇게 많이 들어가는 게 맞는가"를 계기로, §6 인접 문서와의 차이 섹션 끝에 "AI/Agent 제품 특수 원칙" 신규 하위 섹션 추가. 핵심: 전통적 PRD=What/ERD(FRD·FSD와 동일 역할군)=How 경계가 AI 제품에선 예외를 가짐 — AI는 확률적이라 "성능 임계치"(예: 분류 정확도 90% 이상)와 "에스컬레이션 트리거"(예: 모호한 입력 시 사람에게 확인)는 겉보기엔 기술 수치여도 PRD의 What에 속하고, 그 임계치를 계산하는 라벨링 스키마·평가 파이프라인과 내부 상태 추적 로직만 ERD로 이동해야 함을 Plane Blog·Ainna AI PRD 가이드 원문으로 검증. 용어 범례에 ERD 추가, Sources 21~22번 추가. product-management.

## [2026-07-22] update | PRD 목차 항목별 내용·깊이 가이드 확장 (Figma/Notion/실무자 사례 추가)
- updated: [[prd-templates-and-writing-guide]] — 기존 문서가 "템플릿 이름·목차 나열" 수준이었던 4️⃣ 섹션을, 각 목차 항목별 "담을 내용|깊이 기준|필수/선택|흔한 실수" 표로 확장(Amazon PR/FAQ·Atlassian 5섹션·Aha.io 9섹션·Product School 13섹션 원문 재확인, WebSearch 7회+WebFetch/Playwright 9회 2차 조사). 신규 발견 3건 추가: ① Figma의 Problem/Solution Alignment/Launch Readiness 3섹션 구조(Product Review 회의와 결합) ② Notion 공식 가이드의 "모든 PRD 공통 5속성"(Context/Goals/Constraints/Assumptions/Dependencies) 기준 템플릿 간 매핑표 ③ 실무자(Alex Debecker) 사례 — 섹션마다 깊이를 균등하지 않게 배분하는 실전 원칙. "잘 쓰는 법" 8번째 원칙과 "흔한 실수" 7번째 행(타부서 의존성 누락) 추가, 출처 5건 신규(Reforge, Notion, Coda/Figma, 실무 블로그 2). product-management.

## [2026-07-20] update | NLP 심화(토큰화·BPE, 도메인특화모델, 유즈케이스별 모델) Chapter 7 추가
- updated: [[ai-ml-dl-transformer-llm-introduction]] — rl-verify로 사실 검증을 마친 NLP 개념 설명을 병합. 신규 Chapter 7(7.1 불용어·BPE 알고리즘 단계별 예시, 7.2 도메인특화모델 Build/Fine-tune/Borrow, 7.3 유즈케이스별 실제 사용 모델) 전체 추가. 4.5절에 Post-LN/Pre-LN 심화 Q&A, 5.6절에 GPT-1 원논문 제목("...Language Understanding by Generative Pre-Training") 관련 Q&A 삽입 — 기존 문서의 잔차연결+정규화 구조는 이미 정확했으므로 "오류 정정"이 아닌 순수 보강. 참고논문 4개(Sennrich BPE, Radford GPT-1, Liu RoBERTa, Xiong Pre-LN) 및 nlp/tokenization 태그 추가. gen-ai.

## [2026-07-15] create | PRD (Product Requirements Document) 개념·템플릿·작성 가이드
- created: [[prd-templates-and-writing-guide]] — PRD의 정의·탄생 배경("What, not How" 원칙)부터 시작해, 4가지 템플릿 유형(Amazon PR/FAQ, Atlassian/Aha.io/Product School식 표준 멀티섹션, Lean 원페이저, ChatPRD 등 AI-네이티브)을 실제 구조까지 교차 검증(WebSearch 12회 + WebFetch 4회, 출처 15개+)해 비교 정리. BRD/FRD/SRS와의 역할 차이 매트릭스, 흔한 실수·안티패턴(해결책을 문제처럼 서술, 체크박스 나열, 범위외 미명시 등)과 Before/After 예시, 단계별 "잘 쓰는 법" 실전 가이드, 2026년 AI PRD 도구 트렌드(고객 근거 통합 여부가 핵심 차별점)까지 포함. product-management.

## [2026-07-14] create | Next.js 라우트 그룹 (Route Group) 정리
- created: [[nextjs-route-groups]] — 이 레포의 `app/(auth)`, `app/(main)` 구조를 계기로 Next.js App Router 라우트 그룹 개념을 Q&A로 심화 정리. (1) **정의**: 괄호 폴더는 URL에 안 나타나면서 하위 페이지들끼리 레이아웃을 공유시키는 조직화 장치임을 실제 `layout.tsx` 코드 대조로 확인 (`(auth)`=껍데기 레이아웃, `(main)`=Sidebar+MobileNav, `proxy.ts` 인증 게이트 경계선 겸함). (2) **일반 폴더와의 차이**: `auth/`(괄호 없음)로도 레이아웃 분리는 되지만 URL에 `/auth`가 강제로 남는다는 점 — 짧은 URL(`/login`)을 원하면 괄호 문법이 필수임을 비교표로 정리. (3) **흔한 오해 정정**: "라우팅을 묶는다"가 아니라 "URL에 안 남기고 폴더만 묶는다"는 정확한 프레이밍으로 교정. (4) **심화 기능 3종**: ① Multiple Root Layouts — 그룹마다 완전히 다른 `<html>`/`<body>`(언어·스크립트·폰트)가 필요할 때만 쓰는 이유를 마케팅 랜딩페이지+로그인 앱 예시와 "중첩 레이아웃이 못 하는 것" 비교표로 설명, ② `loading.tsx`/`error.tsx`/`template.tsx`도 그룹 단위로 스코프됨, ③ 서로 다른 그룹이 같은 URL을 만들면 빌드 에러 나는 이름 충돌 규칙. develop/fe.

## [2026-07-12] create | Ghostty 터미널 폰트 설정 방법
- created: [[ghostty-font-config]] — Claude Code CLI 자체에는 폰트 설정이 없고 터미널 에뮬레이터(Ghostty)가 담당한다는 결론에서 출발. Ghostty 설정 파일(`~/.config/ghostty/config`) 위치와 macOS 레거시 경로 충돌 주의사항, `font-family`/`font-size` 키-값 설정법과 fallback 폰트 다중 지정, `ghostty +list-fonts`로 설치 폰트 확인, `Cmd+Shift+,` 실시간 리로드, 아이콘 깨짐 시 Nerd Font 전환 팁, 고해상도 디스플레이 소수점 font-size 팁 정리. develop/os.

## [2026-07-12] create | Temporal 워크플로우 오케스트레이션 엔진 완전 정리
- created: [[temporal-workflow-orchestration-comprehensive]] — AWS Graviton 개념 설명에 이어진 대화에서, "Temporal 도입"이라는 문장 하나에서 출발해 Q&A로 깊어진 Temporal/SAGA 심층 정리를 논리 순서(배경→핵심→심화→종합 예제)로 재구성. (1) **Temporal 정의·구성요소**: Durable Execution, Workflow/Activity/Worker/Event History 역할. (2) **SAGA 패턴과의 관계**: Choreography vs Orchestration, Temporal = Process Manager 패턴 구현체, Self-hosted vs Temporal Cloud "직접 배포"의 의미. (3) **보상 트랜잭션**: 두 방식 공통 개념이나 트리거 주체가 다름, 보상 트랜잭션 자체의 실패로 인한 불일치 리스크와 대응 전략(멱등성, 정합성 검증 배치). (4) **Workflow 상태 관리**: order_id=Workflow ID로 트랜잭션 단위 상태 관리, 오케스트레이션 상태(Temporal 소유) vs 도메인 상태(각 MS 소유) 구분, Persistence 2계층(Default Store/Visibility Store) 물리 구조, WorkflowIdConflictPolicy(Fail/UseExisting/TerminateExisting)와 Signal-With-Start. (5) **Activity와 외부 통신**: Task Queue ≠ Message Broker 구분, 동기(gRPC)/비동기(Broker+Async Completion) 두 패턴, task_token 기반 콜백 코드, 멱등키 설계 오류 정정(Activity ID는 멱등키 부적합), Broker 자체 재전송과의 이중 retry 문제와 레이어 분리 해법, Kafka와 내부 Task Queue의 역할 분담 및 "Kafka가 앞단에 있으면 Temporal scale-out은 문제 없다"는 흔한 오해 정정. (6) **Heartbeat**: 4가지 목적(Worker 생존/진행 체크포인트/취소 전달/비동기 완료 대기) 정리, "raise_complete_async 호출 시 메모리에 살아있다"는 오해 정정, Activity 단위 vs Workflow Task Timeout 구분, heartbeat_timeout 장기 설정의 숨은 비용과 백그라운드 감시 잡 병행 전략. (7) **결합도 트레이드오프**: Temporal/Space/Design-Time Coupling 3분류로 "비동기가 결합을 없애는 게 아니라 종류를 바꾼다"는 통찰, gRPC 동기 호출의 결합을 Temporal Retry Policy가 흡수하는 메커니즘. (8) **종합 예제**: 배달 서비스(결제→조리·배차 병렬→알림) SAGA Orchestrator 전체 Python 코드(shared/activities/workflow/worker/starter/resolve_stuck_order)와 정상/보상실패 시나리오 트레이스, 코드-개념 매핑표. Temporal 공식 문서·블로그, xgrid, Kai Waehner 등 20여 개 출처 교차검증. develop/architecture.

## [2026-07-08] update | PRD의 역할·문서 간 분업·시각자료 범위 보충
- updated: [[lean-startup-product-dev-workflow-deep-research]] — 6️⃣ PRD 작성 절에 (1) PRD는 "결정을 기록하는 문서"가 아니라 "결정을 만들어가는 도구"이며 얼라인이 PR/FAQ(1차, 개략 Go/Kill)와 PRD+Tech Spec 자체(2차, 최종 승인) 두 번 일어난다는 정정 (2) 그럼에도 승인된 PRD는 "완성되면 이런 제품"이라는 팀 공통 acceptance 기준이 된다는 확인 (3) PRD/Design Spec/Tech Spec 3문서 역할분담(무엇을·왜 / 어떻게 보이는가 / 어떻게 구현하는가)과 PRD엔 저해상도 와이어프레임·유저플로우까지만 포함되고 고해상도 디자인은 Design Spec에 링크된다는 점, 전형적 PRD 섹션 구성 예시 추가. 📊 검증 메타데이터 절에 검증 전후 변경 7건 중 "내용/구조 자체 변경"(3건) vs "확신도 라벨만 하향"(3건) vs "부분적"(1건) 구분표 추가. product-management.

## [2026-07-08] create | 린 스타트업 "아이디어 → PRD → 개발" 표준 워크플로우 Deep Research (검증 완료)
- created: [[lean-startup-product-dev-workflow-deep-research]] — 린 스타트업 맥락에서 소프트웨어 제품을 빠르게 만드는 표준 워크플로우(아이디어 발굴→기획/발견→우선순위화→기술검토→기획확정→PRD→개발→출시)를 deep-research로 조사 후, rl-verify로 2라운드(1차 4관점 병렬 + 2차 블라인드 재검증 2관점) 수렴 검증. **확정 오류 4건 수정**: (1) 최초 버전의 파이프라인 다이어그램/비교표(확정→PRD 순)와 본문 절 번호(PRD→...→확정) 간 순서 자기모순 — 통합 순서로 재정렬 (2) 종합 비교표에 "아이디어 발굴" 행 누락 + "기획/발견" 1단계가 2행으로 인위 분할된 구조 결함 수정 (3) "팀 규모별 실전 가이드" 표에 [Synthesized] 태그 누락 및 무출처 문장("1~5인 PRD 생략 가능") 발견 → 태그·출처 명시 (4) Stage-Gate "미국기업 88% 채택" 통계가 벤더(stage-gate.com) 자사 재인용 구조이며 실제 조사기관별 60~88% 편차 존재 → 확신도 [Confirmed]→[Likely] 하향. 그 외 RICE/ICE 전환규칙, PRD-TechSpec 병행 서술, YC MVP 데드라인 구체 수치 등 3건도 단일 출처 근거로 확인되어 하향 권고. BML/PR·FAQ/RICE공식/Shape Up/OST/PoC·Prototype·MVP 3분법 등 핵심 사실은 원문 대조로 정확함 확인. product-management (신설 카테고리).

## [2026-07-07] create | "필수(Blocker)/핵심(Major)/참고(Minor)" 평가기준 표현과 우선순위 프레임워크 조사
- created: [[evaluation-criteria-priority-frameworks]] — Dify 도입 검토 Notion 문서에서 본 "필수(Blocker)/핵심(Major)/참고(Minor)" 3단계 평가기준 표현이 일반적인 표준 용어인지, 그리고 이런 가중치 기반 평가를 돕는 도구가 있는지 deep-research로 조사. (1) **Blocker/Major/Minor 자체는 Jira의 기본 Priority 값**(버그 트래커 severity 도메인 어휘를 의사결정 기준 가중치 목적으로 차용) (2) **정식 대응 프레임워크**: MoSCoW(Must/Should/Could/Won't — Dai Clegg 1994 Oracle→DSDM 표준화)가 가장 가까운 개념, RFC 2119(MUST/SHOULD/MAY — IETF 기술표준 문서 관행)도 유사 대응 (3) **실제 도구**: Weighted Decision Matrix(기준별 숫자 가중치×점수 합산), 벤더 평가 스코어카드(Smartsheet 등 완제품 템플릿)가 build-vs-buy 의사결정에 실무적으로 쓰이는 형태 (4) 권장: 라벨을 MoSCoW로 바꾸거나 각주 병기 + 채점표를 숫자 가중치로 확장. 6개 공식/1차 출처 교차검증(Atlassian, Agile Business Consortium, IETF RFC 2119, Lucid, Smartsheet). research.

## [2026-07-06] create | PWA(Progressive Web App) 아키텍처 종합 정리
- created: [[pwa-architecture-overview]] — 대화형 Q&A로 진행된 PWA 아키텍처 심층 정리. (1) **Service Worker**: "모듈/인스턴스"가 아니라 브라우저가 origin당 관리하는 이벤트 기반 백그라운드 스레드임을 정정, origin(프로토콜+호스트+포트)과 scope의 관계, "브라우저 닫혀도 코드가 계속 동작한다"는 오해를 Push Service의 wake-up 구조로 정정(Android/데스크톱/iOS 지속성 차이), skipWaiting/clients.claim 업데이트 라이프사이클. (2) **설치 가능성**: Web App Manifest 조건(Service Worker는 필수 아님, MDN 원문 확인) + 플랫폼별 "설치"의 실체 — Android WebAPK(서버가 실시간 컴파일해 조용히 설치, WebView 아닌 Chrome 그대로 렌더링)·데스크톱(chrome_pwa_launcher.exe 하드링크, 새 실행파일 없음)·iOS Web Clip(plist XML 한 장, Web.app 컨테이너) — 및 TWA vs WebAPK(자동 vs 개발자 수동 빌드+Play Console 심사) 구분. (3) **웹 푸시**: Service Worker+Push API+Notification API 3분할 구조, VAPID, 클라이언트/SW/서버(web-push) 전체 코드, 권한 UX 안티패턴(90% 거부 데이터), 도달률(웹 33% vs 네이티브 95%+). (4) **데이터 저장**: Cache Storage(Request↔Response 쌍, 비동기, SW에서만) vs localStorage/sessionStorage(문자열, 동기, SW 접근 불가) vs IndexedDB 비교, 캐싱 전략 3종, App Shell 패턴, 브라우저 로컬 디스크의 origin별 물리적 저장 구조. (5) **TWA vs React Native/Flutter**: TWA는 iOS 미지원(Apple Guideline 4.2.2)이 결정적 한계, 호스트 앱↔웹 콘텐츠 간 진짜 네이티브 브리지 부재(URL 파라미터/Intent뿐) vs RN/Flutter의 Platform Channel. (6) PWA/TWA를 쓰는 이유가 "백그라운드 처리 필요시"로 좁게 오해되기 쉬움을 앱스토어 회피/크로스플랫폼/SEO 등 다축 이유로 정정. MDN/web.dev/Chromium/Android Developers 등 11개 공식 출처 교차검증(deep-research 3단계 프로토콜 2회 적용). develop/fe.

## [2026-07-03] create | MSA(Microservices Architecture) Shared Database 안티패턴 Concept Deep Dive
- created: [[msa-shared-database-antipattern]] — N개 마이크로서비스가 하나의 DB를 공유하는 구조의 실존 여부·안티패턴 판정·Database per Service와의 트레이드오프를 8섹션으로 정리. 핵심: Shared DB는 "분산 모놀리스"를 만드는 안티패턴이지만, 모놀리스→MSA 전환 과도기(Strangler Fig)·PoC·소규모 팀에서는 로드맵 있는 한시적 타협으로 정당화 가능. 완화책은 스키마/계정 분리, read-only 제한, Saga(분산 트랜잭션)+CQRS(크로스 서비스 조회) 조합. microservices.io/AWS 공식 문서 + Hacker News 커뮤니티 토론 교차 검증. develop/architecture.

## [2026-07-01] create | Claude Code 스킬에서 경로·설정을 환경변수로 빼는 표준 방법
- created: [[skill-env-var-config]] — SKILL.md 본문의 `$VAR`는 확장 안 됨(스킬=지시문). 권장 표준은 settings.json `env` 정의 → 스킬이 Bash로 `${OBSIDIAN_VAULT:-기본값}` 읽기 + 폴백. 하드코딩은 anti-pattern. save-obsi 스킬을 이 방식으로 리팩터링한 사례 포함. develop/claude-code.

## [2026-06-12] create | 쉘에서 `-`로 시작하는 디렉토리 탐색 문제
- created: [[shell-dash-prefix-directory]]

## [2026-06-09] create | NAT & NAT Server Concept Deep Dive (검증 반영판)
- created: [[nat-and-nat-server]] — concept-explainer 8섹션 리포트를 rl-verify(Tier 3, 4관점 RESEARCHER/CONTRARIAN/ARCHITECT/SIMPLIFIER + 1차 출처 교차검증)로 검증·교정한 반영판. **핵심 골격 "틀린 인과 0건" 확인**, P0 1건·P1 2건·P2 7건 교정. 주요 교정: ①(P0) 100.64.0.0/10은 RFC 1918 사설이 아니라 **RFC 6598 Shared Address Space**(CGNAT 가입자 측 주소, "사설처럼"·인과·biconditional 오류 정정) ②(P1) "NAT=상태 기억"→PAT/Dynamic은 stateful·**Static은 stateless**로 한정 ③(P1) "일반 SNAT" 예시(3344→50001)는 포트 변환하므로 **정확히는 PAT** ④RFC 2663(NAT 전체 용어)/3022(RFC 1631 obsolete) 관계 ⑤포트 ~64K는 **per-5-tuple**(고갈은 동일 목적지 집중 시) ⑥별점 제거→출처 기반 ⑦"20년·사실상 표준" 완화(실제 IANA 고갈 2011, IETF 표준화) ⑧방화벽 부수효과 정밀화 ⑨Dynamic vs PAT 고갈 ⑩5-tuple·체크섬·TTL·conntrack 생명주기·reverse-DNAT·hairpin 심화 ⑪Cisco 헤어핀 "플랫폼·버전 의존" 단서. NAT Server=Huawei `nat server`(=DNAT/포트포워딩) 벤더 표기는 본문에 이미 있어 False-alarm. 검증 산출물: docs/demiurge/rl-verify/nat-nat-server/. develop/network.

## [2026-06-05] update | IDOR 문서 RLS 방어 기법 추가
- updated: [[idor-concept-explainer]] — PostgreSQL RLS(Row-Level Security)를 IDOR 예방 기법으로 추가: 7-5 신규 섹션(동작 원리·SQL 예시·방어 범위 표), 요약 매트릭스 RLS 행 추가, 면접 Q&A 1개 추가("RLS로 IDOR 완전 방지 가능한가")

## [2026-06-05] update | IDOR 문서 rl-verify 검증 반영
- updated: [[idor-concept-explainer]] — rl-verify 3 Iteration 수렴 후 7개 항목 수정: ①한줄 요약에 "direct object reference" 조건 추가 ②"대표 하위 유형"→"대표적 예시 중 하나" ③Python FLA 주의 주석 추가 ④CVE-2025-27507 설명 정확화(LDAP) ⑤RAGFlow CVE-2025-25282 번호 기재 ⑥HackerOne 번호 제거+[Unverifiable] ⑦간접 참조 맵 scale-out 주의사항 추가

## [2026-06-04] create | IDOR (Insecure Direct Object Reference) Concept Deep Dive
- created: [[idor-concept-explainer]] — IDOR 개념 정리. 인증 vs 인가 구분, 공격 벡터 6종(URL/쿼리/POST바디/폼필드/파일경로/쿠키), 수평/수직 권한 상승, 취약/안전 코드 예제(Node.js/Python), 실제 CVE 사례(CVE-2025-27507 외), 예방 기법(서버사이드 인가·UUID·간접참조맵), OWASP A01:2025 분류. Deep Research 3단계 프로토콜 적용, 출처 5건 교차 검증.

## [2026-06-02] restructure | AX 시리즈 재제작 — 개념·회의론 → 실천 Playbook
사용자 피드백("문서들이 AX 성공 사례·실천 위주가 아니다")으로 AX 시리즈 완전 재제작. 개념·DX비교·회의론 중심을 폐기하고 "성공 회사가 어떻게 했는가" 실천 Playbook으로 전환.
- deleted: 01-ax-concept-vs-dx, 02-ax-success-cases, 03-ax-process-framework — 개념·회의론(falsification gate·Acemoglu/RAND 등) 중심 3-노트 폐기 (사용자 명시 삭제).
- Phase 0 재선별: 렌즈를 "markdown 사용"→"AX 성공 자체"로 전환. 4축 스코어링(측정성과·외부평가·transformation 깊이·자료충분성) 재발굴 → DBS(⭐⭐⭐⭐⭐ Forrester 검증)·Moderna·John Deere·Duolingo·Klarna(반면교사) 선정. 기존 Spotify/GitLab/Microsoft(markdown 렌즈)·JPMorgan/Maersk/Siemens(전환중·자료부족)는 탈락/미선정.
- created: [[00-ax-practice-guide]] — 통합 실천 가이드(허브, 20.3KB). 5개 기업 cross-case 7대 공통패턴(①데이터기반 선행 ②CEO 정량목표 공개선언 ③증강>대체 ④플랫폼 사고 ⑤스킬링 병행 ⑥거버넌스 선행 ⑦측정 절제) + AX 4단계 로드맵(진단→설계→실행→측정확산) + 백엔드 엔지니어의 자리 + 우리회사 적용 체크리스트 + 회색지대 분류 부록표 8케이스.
- created: [[dbs-bank]] — 금융·장기체계(21.8KB). PURE 윤리(2019)→Data Chapter 700명→ADA(5.3PB)+ALAN→배포 12~15개월→2~3개월, AI 경제가치 SGD 1B(2025 조기달성, Forrester 독립검증). NAV Planner 넛지(저축 83%↑·투자 4.3배·보험 2.3배). 출처 10건.
- created: [[moderna]] — 바이오·AI-first 문화(22.6KB). HR+IT "People & Digital Technology" 통합, 2개월 750→2025년 3000+ GPT 플랫폼, 역할별 6트랙 교육(NPS 50→71), 챔피언 네트워크, 고위험 Human-in-the-loop. AI 채택률→사업성과 인과 미입증 [Uncertain] 명시. 출처 12건.
- created: [[john-deere]] — 전통제조·BM전환(23.6KB). Blue River $305M 인수(2017)→See&Spray 성과기반 과금(에이커당 $1/$5)·2025 500만에이커·3,100만갤런 절감, Iowa State 독립연구 76% 절감, 제품판매→데이터·자율주행 구독 전환, Leap Ambitions 2030 10% 반복수익. 출처 12건.
- created: [[duolingo]] — AI-first 스타트업(18.6KB). "AI-first" 선언→콘텐츠 레버리지(12년치→1년 148코스), Duolingo Max BM, CEO 메모 논란 양면, Birdbrain, Q3 2025 매출 $271.7M +41% YoY(SEC 공시). 출처 15건.
- created: [[klarna-lessons]] — ⚠️ 반면교사(19KB). "AI로 700 FTE 대체"→고객만족 하락→2025 재고용 역전. 안티패턴 8가지(비용1차KPI·볼륨지표·fallback제거·L1확대해석·자체수치과장·감정채널AI전담·채용동결인과혼동·브랜드어조부재). 출처 11건.

## [2026-06-01] create | PostgreSQL RLS (Row-Level Security) Concept Deep Dive
- created: [[postgresql-row-level-security]] — concept-explainer 8섹션 리포트. PostgreSQL 9.5(2016) 도입 RLS를 deep-research(7쿼리/14출처)로 정리. (1) **정의**: 모든 쿼리에 자동으로 "보이지 않는 `WHERE` 절"을 주입해 행 단위 접근을 DB 엔진 차원에서 강제 — 정책은 **테이블에 묶임(쿼리 아님)**, default-deny. (2) **핵심 구성**: `ENABLE ROW LEVEL SECURITY`(스위치) + `CREATE POLICY`의 `USING`(읽기 필터) vs `WITH CHECK`(쓰기 검증) + `TO role` — `WITH CHECK` 생략 시 `USING` 자동 복사, 둘이 다르면 "못 보는데 INSERT 되는" 구멍. (3) **동작**: 쿼리 플래너가 사용자 WHERE보다 **먼저** 정책 주입. 기본/멀티테넌트 SQL 예시 2종. (4) **멀티테넌트 베스트 프랙티스**: 테넌트별 DB 유저 ❌ → **런타임 변수 + 트랜잭션 내 `SET LOCAL`**(`SET` 금지 — 커넥션 풀에서 다음 사용자가 컨텍스트 상속 → 테넌트 누수), 모든 테넌트 테이블에 RLS, 정책 컬럼 인덱싱, 통합 테스트. (5) **장단점**: ✅ DB 강제·코드 단순화·단일 진실·Defense in Depth / ❌ 성능 오버헤드·디버깅 난이도·정책 code drift(pg_policies에 살아 Git 추적 누락)·ABAC 등 복잡 권한 한계. (6) **vs App-Level 인가**: RLS는 접근 경로 무관 강제(누수 위험 ↓)·복잡 로직 약함·디버깅 어려움 vs 앱 인가는 유연·누수 위험 ↑ → **정답은 "둘 다"**(Supabase 권고, RLS=최후 방어선). (7) **🚨 함정**: ① 테이블 소유자 접속 시 RLS **우회**(→ `FORCE ROW LEVEL SECURITY` 필수, 실무 1순위 사고) ② `SET` vs `SET LOCAL` ③ `BYPASSRLS`/superuser 절대 금지 ④ `WITH CHECK` 오설계 ⑤ VIEW는 기본 SECURITY DEFINER로 우회(PG15 `security_invoker=true`). Anti-pattern: 행마다 함수 호출(N행=N콜)·non-LEAKPROOF 함수(인덱스 차단·풀스캔)·rate limit 부재(쿼리 자체는 계속 실행 → CPU 낭비). **성능 최적화 SELECT wrapper**: STABLE SECURITY DEFINER 함수를 `IN (SELECT fn())`로 감싸 쿼리당 1회 평가(~450ms→~45ms, 10x). (8) 도구: Supabase/PostGREST/Bytebase. 출처: PostgreSQL 공식 docs, Supabase, AWS, Crunchy Data, Bytebase, PlanetScale(비판적 관점), SupaExplorer, The Nile. develop/database. 관련: [[advisory-lock-vs-for-update-vs-redlock]].

## [2026-06-01] create | 동시성 제어: Advisory Lock · FOR UPDATE · Redlock
- created: [[advisory-lock-vs-for-update-vs-redlock]] — PostgreSQL advisory lock(권고 잠금: "내가 정한 키"에 거는 자율 잠금으로 COUNT-then-INSERT race 직렬화, 다중 키는 정렬 획득으로 deadlock 방지)을 `SELECT FOR UPDATE`(존재하는 행만 잠금) 및 Redis Redlock(분산 락, TTL 기반·Kleppmann 안전성 논쟁/fencing token 필요)과 비교. 핵심 구분: ① FOR UPDATE와는 **"아직 없는 것을 잠글 수 있는가"**(advisory는 미존재 엔티티·INSERT race 직렬화 가능) ② Redlock과는 **"락-데이터 거리"**(advisory는 DB·트랜잭션과 밀착, Redlock은 별도 Redis로 분리되어 불일치 위험). 동시성 정확성의 최후 보장은 락이 아니라 **DB unique constraint**(강제적 차단). 출처: PostgreSQL 공식 docs, Kleppmann "How to do distributed locking". develop/database.

## [2026-06-01] update | Set-Cookie 노트 위치 이동 + rl-verify 검증 반영
- restructured: [[http-cookie-security-concept-explainer]] — 위치 `develop/network/` → **`develop/fe/`** 이동(index.md 섹션 갱신).
- updated: [[http-cookie-security-concept-explainer]] — rl-verify Tier 3 수렴 검증(2 iteration, 5관점: ce-web-researcher/ce-security-sentinel/ce-best-practices-researcher/ce-adversarial-document-reviewer/convergence-evaluator) 결과 **14건 정정 반영**. High: (F2) Google third-party 발표 2024.7 폐지철회/2025.4 prompt철회·현행유지 시간순 정정 — "user choice 전환" 과대해석 교정, (F4) 토큰 "XSS·CSRF 양쪽 방어"→"완화(제거 아님)"+메모리 access token도 XSS 런타임 탈취 명시, (F8) BFF/Token-Handler가 IETF/OWASP 1순위·하이브리드는 차선으로 균형, (F14) Domain 미지정=host-only가 가장 안전(명시 시 서브도메인 확대 역효과), (F18) first-party "무영향" 안일 보강(정책 휘발성·Safari ITP first-party 만료 단축·GDPR 동의의무). Med: (F1) Firefox 미지정 시 None 기본값(Bugzilla #1617609), (F6) refresh token rotation/재사용 탐지, (F7) __Host- "쿠키 덮어쓰기 방어"로 한정+host-only라 SSO 공유 불가, (F9) CHIPS Baseline 2025(Chrome114+/FF141+/Safari18.4+)+Partitioned Secure 필수, (F11) Lax는 cross-site POST 복귀(PG/OAuth form_post)에 미전송, (F13) localhost Secure 예외는 브라우저 구현 한정, (F15) 레거시 브라우저 None→Strict 오인, (F16) localStorage CSRF없음에 "XSS 무방비→종합위험 큼" 각주. Low: (F3) HttpOnly IE6→IE6 SP1. 기각: (F10) SameSite 표 "자기모순" 주장은 REFUTED(표 정확). Sources 8→13건(Bugzilla/OWASP Session Cheat Sheet/IETF draft-oauth-browser-based-apps/MDN Partitioned/OneTrust 추가). 검증 리포트: docs/demiurge/rl-verify/http-cookie-security/report.md.

## [2026-05-31] create | Set-Cookie & 쿠키 보안 속성 Concept Deep Dive
- created: [[http-cookie-security-concept-explainer]] — `Set-Cookie` 응답 헤더와 쿠키 보안 속성(HttpOnly/Secure/SameSite/Domain/Path/Max-Age·Expires)을 concept-explainer 8섹션으로 정리. 핵심: (1) **HttpOnly**=JS `document.cookie` 차단으로 XSS 토큰 탈취 방어(단 JS-initiated fetch엔 여전히 첨부) (2) **Secure**=HTTPS 전용(localhost 예외) (3) **SameSite** Strict/Lax/None 3값 비교 + 브라우저 기본값(Chrome/Edge/Opera는 미지정 시 Lax, Chrome 80~2020.2 / **Firefox·Safari는 미적용** → 항상 명시 권장) (4) **공격↔방어 매핑**: XSS↔HttpOnly, CSRF↔SameSite+CSRF토큰(SameSite는 토큰 대체 ❌, defense in depth) (5) **localStorage vs HttpOnly Cookie** 토큰 저장 트레이드오프 + 2025 하이브리드 합의(access=메모리, refresh=HttpOnly Secure 쿠키) (6) `__Host-`/`__Secure-` 접두사, CHIPS(`Partitioned`), Max-Age>Expires 우선순위 (7) **third-party cookie**: Google 2024.7 폐지 철회 → 2025.4 user choice 모델(first-party 세션 쿠키 무영향). 기존 [[oauth2-concept-explainer]]·[[sso-oauth-comparison-and-architecture]]·HTTP 시리즈와 cross-link. 출처 8건(MDN, web.dev, OWASP, PortSwigger, Microsoft Learn, Privacy Sandbox 등).

## [2026-05-30] create | API Rate Limiting 실무 가이드 (slowapi vs nginx)
- created: [[api-rate-limiting-practical-guide]] — FastAPI/Starlette 기반 백엔드의 rate limiting을 앱 레이어(slowapi)와 인프라 레이어(nginx)로 나눠 정리한 실무 가이드. 3회 iteration 수렴 검증(rl-verify Tier 3) 결과 반영: (1) **C14 P0 안티패턴** `key_func=lambda r: get_user_plan(r)` 정정 — 모든 동일 plan 유저가 단일 버킷 공유 + DoS amplification 보안 결함, `key_func`=식별자/`limit string`=정책 분리 원칙 명시 (2) **멀티워커 N배 정확도** — "정확히 N배" → balls-into-bins로 ~3.4-3.6× (N=4), keep-alive sticky 시 1× 수렴 (3) **nginx JWT 옵션 축소 정정** — Lua/OpenResty 필수 ❌ → njs(공식) + auth_request + nginx-plus + OpenResty 4가지 (4) **"Defense in Depth 정석" 단정 제거** — OWASP API4도 레이어 처방 안 함 (5) **"10만 RPS 신화" 정정** — 진짜 L7 DDoS면 nginx도 무력, CDN/Shield 영역 (6) **Retry-After 의미론 정정** — slowapi는 모든 응답에 주입(RFC와 다름) (7) **응답 헤더 app config 커스터마이즈** (RATELIMIT_HEADER_*). 5가지 핵심 시나리오(외부 API 비용/DB 자원/봇/ATO/SaaS 차등), 8가지 안티패턴, 6단계 의사결정 가이드, 11개 1차 출처 포함. 검증 출처: docs/demiurge/rl-verify/slowapi-vs-nginx-ratelimit/report.md (CONFIRMED 8 / PARTIAL 3 / REFUTED 4 / CONTESTED 0).

## [2026-05-28] create | Rate-Limit 설계 & 클라이언트 IP 추출 종합
- created: [[rate-limit-and-client-ip]] — 회원가입 OTP 선검증에 적용할 rate-limit 정책(재전송 쿨다운 60초·이메일당 일 한도 10~20통·IP /64 한도·Resend 응답 fallback·timing equalization) + 클라이언트 IP 추출(TCP 소켓 vs HTTP 헤더, XFF 위조 가능성·CWE-348, "오른쪽에서 신뢰 hop N번째" 규칙, 호스팅 검증 헤더 — **Vercel `x-real-ip` 우선** (`@vercel/functions` SDK 일치), **Cloudflare `TRUST_CLOUDFLARE` 환경변수 게이트**, IPv6 /64 prefix·IPv4-mapped 정규화, Next.js 16 base-server.js XFF socket fallback 함정) 종합 정리. brainstorming 토론과 rl-verify 다관점 검증(ce-web-researcher/adversarial-document-reviewer/security-sentinel/feasibility-reviewer)으로 정정된 결론 반영 — 초안의 "이메일당 한도 제거 가능"은 NIST §5.2.2와 충돌해 REFUTED → 일 한도 복원, "Vercel `x-vercel-forwarded-for` 우선"은 공식 SDK 코드 확인으로 `x-real-ip`로 정정. 보강 헬퍼 함수 `lib/get-client-ip.ts` 패턴 포함 (`ipaddr.js@1.9.1` 이미 transitive 설치 — 추가 의존성 0). Sources 13건(RFC 7239/4291/4862, MDN, NIST 800-63B, OWASP Auth/API Top10, CWE-348, Cloudflare WAF/CF-Connecting-IP, Vercel docs, in-tree Next.js base-server.js:511 + @vercel/functions headers.js:36).

## [2026-05-28] create | aria-activedescendant vs Roving Focus 키보드 네비게이션 패턴
- created: [[aria-activedescendant-vs-roving-focus]] — WAI-ARIA 공식 속성 aria-activedescendant(DOM focus 고정 + 시각 하이라이트) vs Roving Focus/Roving Tabindex(실제 DOM focus 이동) 두 패턴 비교. activeIndex 용어 설명(React 관용 변수명), tabindex 동적 관리 원리, 구현 코드 스케치

## [2026-05-27] create+update | AI Native Engineer 발표용 조사·보강 (brainstorming→plan→4조사관 실행)
- created: [[ai-native-engineer-talk-outline]] — 개발자 청중 20-30분 교육 발표 골격. 8슬롯(훅→정의→실제업무★→자격요건→도구→냉정한현실→자가진단→Q&A), 콘텐츠 22분+Q&A 5-8분 재배분. 각 슬롯 [메시지/근거(노트 링크)/출처/화면/전달팁]. 자가진단 10항목. 벤더/비-벤더 출처 규칙 + Q&A 핵심 반론 5개(재브랜딩/일자리/도구/신입진입/19% 역설).
- updated: [[ai-native-engineer-role]] — 4-조사관 병렬 deep-research 결과 통합 보강. (1) §1 정의에 **인접 용어 4형제 지도**(Vibe Coder/AI Native/Agentic/AI Engineer, 책임구조 축, Karpathy 출처) (2) §4 업무에 **실제 워크플로 루프**(spec→agent→verify, Harper Reed/Addy Osmani/Sakasegawa — 비-벤더 독립 실무자 수렴 강조, "70/30" 같은 미측정 수치 배제) (3) §5에 **해외 실제 JD 3건**(Libra/Ramp/Legion $140-220K) 추가 → 국내외 1차 공고 6건, 공통요건은 "표본6·경향" 명시(비율% 금지) (4) **§7 도구 생태계 지도 신규**(Claude Code/Cursor/Copilot/Codex/Augment/Windsurf + MCP/하네스5계층, 벤더 벤치마크 라벨 필수) (5) §⚖️ 비-벤더 검증 대폭 보강: METR 후속(머지가능 PR 0%, 고품질OSS 한정)·2026-02 재참여자+18%(선택편향)·Stanford -20%(전체) vs -16%(AI노출직무) 분리+금리/팬데믹 교란·MIT 95% zero-value(기업ROI≠개인코딩)·Gartner Hype Cycle 재브랜딩 비판(단 [미결]) (6) 자가진단 부록 10항목. **검증**: T2 ce-adversarial-document-reviewer(P0 3건: 미근거 수치·선택편향·벤더라벨 + P1 5건 전량 반영) → T6 ce-doc-review(coherence+feasibility, P0 2건 "숙련"표본불일치·시간예산초과 + P1 4건 반영). 출처 21→다수 비-벤더 추가(METR arXiv·Stanford DEL·BLS·MIT). spec/plan: ~/.claude/plans/2026-05-27-ai-native-engineer-research-{design,plan}.md.

## [2026-05-27] update | AI Native Engineer 노트 비-벤더 검증 + 출처 편향 보정
- updated: [[ai-native-engineer-role]] — 사용자 비판("Augment Code 6가지 빼면 건질 게 없다")을 비-벤더 deep-research로 검증·반영. (1) **편향 진단**: 정의·역량론 핵심 1차 출처(Howdy/Augment Code/Agentic Engineering Jobs)가 모두 AI 코딩 생태계 이해당사자 = "독립 출처"가 아닌 "벤더 합창" → 확신도 과대 태깅 식별 (2) **새 섹션 "⚖️ 비-벤더 독립 검증/회의론"**: METR RCT(독립 평가기관 — 경험 개발자 AI 사용 시 19% 슬로우다운, 본인은 20% 빨라졌다 착각, arXiv 2507.09089, 단 과잉일반화 금지 경고) + Stanford 노동시장(22-25세 개발자 고용 ~20%↓, 인턴십 30%↓, 신입 경력요구 1-2년→2-5년) + 구조신호(LinkedIn AI스킬 JD 8%→42%, BLS 22%→15%) + 용어 hype 회의(Julio Pessan) (3) **Contradictions 갱신**: "모순 없음"→표로 [생산성: 벤더 "압도적 빠름" vs METR 19% 느림 = 조건부] [독립성: "합의" vs 벤더 합창]. **종합 판정**: 라벨·역량론은 벤더 거품, 그러나 노동시장 재편은 비-벤더가 입증하는 실재. 직군 가치는 "속도"가 아니라 "판단"(→[[engineering-taste-concept]]) (4) **확신도 정직화**: 정의·6대 역량·Agent Wrangler [Confirmed]→[Likely](서술적 사실은 유지, 규범적 주장만 하향), 한국시장·직군비교는 비-벤더 1차라 [Confirmed] 유지. 분포 ✅2/🟡6/❓2. Sources 14→21(METR/Stanford/IMF 등 비-벤더 7건 추가). Executive Summary에 균형 blockquote 추가.

## [2026-05-26] create | "Taste" 엔지니어링 심미안/판단력의 정체
- created: [[engineering-taste-concept]] — [[ai-native-engineer-role]]의 "Product & Outcome Taste" 역량에서 출발한 "taste" 개념 deep-research. (1) **정의**: taste = "취향(주관적 선호)"이 아니라 "불확실성 속 트레이드오프를 가려내는 훈련된 판단력(disciplined judgment about tradeoffs)". 코드 짜는 능력(skill) ≠ 무엇이 좋은지 알아보는 능력(taste) — "요리 평론가의 혀" 비유 (2) **계보 3단계**: ① Steve Jobs 1995 "Microsoft has no taste"(겉멋 아닌 독창성·문화 부재 비판, Cringely 인터뷰) ② Paul Graham "Taste for Makers" 2002(통념 반박 "taste is just personal preference... it's not true", 취향은 객관적·학습가능, 좋은 디자인 4원칙: simple/solves the right problem/suggestive/redesign) ③ Karpathy 2025-26 vibe coding→agentic engineering(가치가 syntax·구현→판단·taste·감독으로 "moves up") (3) **작동 정의**: Sean Goedecke "almost every decision in software engineering is a tradeoff", bad taste="고장난 나침반(broken compass)", OfferZen "when speed is cheap, judgement becomes the differentiator" (4) **product vs outcome taste 분해**: product=사용자가 진짜 원하는 것 / outcome=올바른 결과를 냈는지 — Graham "solves the right problem"과 동일 뿌리 (5) **반론(Edge)**: Antonio Agudo "Tests, Not Vibes"(taste도 검증 근거 필요) / Shrivu Shankar "Taste Is Not a Moat"(AI가 평균 taste 학습하면 차별화 안 됨) [Uncertain] (6) **훈련법**: 많이 보기/트레이드오프 언어화/재설계 반복/맥락 이해. 원문 직접 확인 2건(paulgraham.com, seangoedecke.com), 8 출처, ✅Confirmed 4/❓Uncertain 2. develop 카테고리.

## [2026-05-26] update | AI Native Engineer 노트 3️⃣ 6대 역량 상세 보충
- updated: [[ai-native-engineer-role]] — 6대 역량이 이름+한 줄 질문뿐이라 Augment Code 원문(WebFetch 1회 재확인)으로 상세 확장. 각 역량(Product & Outcome Taste / System & Architectural Judgment / Agent Leverage / Communication & Collaboration / Ownership & Leadership / Learning Velocity & Experimental Mindset)에 **의미 + 원문 인용구 + ✅좋은 신호/❌나쁜 신호** 추가. 핵심 인용 6종("가장 영향력 있는 엔지니어는 가장 많은 코드를 작성하는 사람이 아니다"/""작동한다"는 쉽다, "프로덕션에서 계속 작동"은 어렵다"/"Like delegation — 보고서가 빠르고 자신감 있게 틀림"/"가장 빠른 팀은 가장 빠르게 명확성에 도달하는 팀"/"소유권=팀과 결과 사이 모든 장애물 제거"/"실험은 한 단계가 아니다, 지금이 곧 일이다"). **🎤 면접 평가 신호 3가지**(모호한 문제 명확화/아키텍처 위험 사전 인식/AI 작업 지시·검증) + **🧭 4가지 채용 프로필**(Systems/Product/Applied AI/Early Professional — 역량 가중치 차이) 추가. 백엔드 배경→Systems Engineer 프로필 매핑 가이드. 원문 직접 인용 5→18건+.

## [2026-05-26] update | AI Native Engineer 노트에 Augment Code 회사 설명 보충
- updated: [[ai-native-engineer-role]] — 3️⃣ 6대 역량 섹션에 `> 💡 Augment Code란?` blockquote 추가 (Context Engine 시맨틱 검색·"도서관 사서" 비유·타겟 200-500명 조직·2026 신제품 Intent/Context Engine MCP·ISO 42001 최초 인증·"대장장이가 쓴 검술 채용 기준" 출처 신뢰도 + 자사 홍보 편향 주의). Sources 11→14 (공식 사이트/SiliconANGLE/VS Code Marketplace), Metadata 갱신. Quick Research(WebSearch 1회) 기반.

## [2026-05-26] create | AI Native Engineer 직군 완전 해부
- created: [[ai-native-engineer-role]] — AI Native Engineer 직군 deep-research 3-phase 결과. (1) **정의**: "AI 코딩 에이전트(Claude Code/Cursor/Codex)를 핵심 인프라로 오케스트레이션하여 소프트웨어를 빌드하는 직군" — 3개 독립 출처(Howdy/Augment Code/Agentic Engineering Jobs) [Confirmed]. 모델을 만드는 ML Engineer도, 모델 호출해 앱 만드는 AI Engineer도 아닌 "에이전트 부대를 지휘하는 설계자(architect & editor)" (2) **병목 역전**: "코드 생성은 순식간, 인간의 판단이 새 병목" / "from craftsperson to architect — from typing to thinking" (3) **3-direction 비교**: ML Engineer(모델 생성·수학)/AI Engineer(API 호출·RAG)/AI Native Engineer(에이전트 오케스트레이션·CLAUDE.md·검증 인프라) — 7차원 매트릭스 (4) **Augment Code 6대 역량**: Product Taste / System Judgment / Agent Leverage("위임과 같음 — 다만 보고서가 매우 빠르고 자신감 있게 틀림") / Communication / Ownership / Learning Velocity (5) **Agent Wrangler 5대 업무**: Task Decomposition / Context Curation(CLAUDE.md/ADR) / Harness Design(CI gate/타입체크) / Verification Ownership(라인 리뷰가 아닌 의도 일치도) / Intervention(plausible-but-wrong 감지) (6) **한국 시장**: 무신사 2026-01-16 4년 만의 주니어 대규모 공채(6개월 인턴 전환형·이력서 없는 간편 지원·CTO 전준희) / 그루우 상시 1-7년 "Claude Code, Codex, opencode 경험" + **"컨텍스트 엔지니어링과 하네스 엔지니어링의 경계를 이해"**(글로벌 정의와 거의 동일 표현) / GroupBy·Sionic AI 추가 (7) **연봉**: 미국 AI Engineer 중위 $150-165K base, 시니어 토탈 $200-312K, AI Native 프리미엄 일반 대비 +20-30% [Likely·IIT Kharagpur 단일 출처] / 인도 신입 ₹10-18 LPA (8) **Edge Cases**: 마케팅 용어 vs 실질 직군 / 신입 온보딩 "보일러플레이트→에이전트 코드 평가" 전환 / AI 도구 의존 리스크 / 프리미엄 지속성 [Uncertain] / 포트폴리오 평가법 = 프로덕션 배포+컨텍스트 파일+프로세스 변화 (9) **커리어 권장**: 단기 사이드 프로젝트 CLAUDE.md 포트폴리오 / 중기 팀 단위 워크플로우 개선 사례 / 장기 Den vault Claude Code 4-scope·Trivy 노트 활용. 출처 11건 (1차 자료 5 + 기술 블로그 6), 원문 직접 인용 5건, ✅Confirmed 5/🟡Likely 1/❓Uncertain 1.

## [2026-05-25] create | AI 시대 Confluence/JIRA 대체 도구 조사·검증 종합
- created: [[ai-era-confluence-jira-alternatives]] — AI 시대 Confluence/JIRA를 마크다운·git·AI 네이티브로 대체하는 도구 조사 + rl-verify 2회 검증 종합. (1) **전제 검증**: 마크다운 AI 친화는 대체로 맞으나 Cloudflare "토큰 80% 감소"는 단일 표본·raw HTML 기준(과장), 토큰절감≠이해도(상관/인과 혼동), llms.txt 1835% 출처불명(Refuted) (2) **대체재 지형**: 위키(Wiki.js/BookStack/Outline/Docmost)·이슈(Backlog.md/Beads/GitHub Issues)·통합(GitLab/Gitea/Forgejo/Fossil/Plane/Huly) — "빈 공간" 주장 부분 반증(Fossil이 위키+이슈+VCS 통합 전례) (3) **목적 정렬**: 빌드 아님, Atlassian 탈출+회사 도입+OSS 기여+학습 (4) **도구 비교(gh 실측)**: Plane(49.6k★, MCP 128tools, AGPL, SSO유료, GFI 0), Huly(26k★, 14서비스, EPL-2.0, AI베타), Forgejo(통합·GPL·비영리·경량), Backlog.md(MCP 코어내장, MrLesk 98.5% 솔로=버스팩터1) (5) **라이선스 리스크**: GitLab CE/Gitea(MIT)<Forgejo(GPL)<Huly(EPL, network조항 없어 SaaS안전)<Plane/Docmost(AGPL, Google 등 대기업 전면금지) (6) **정정 추천**: 분리전략(Plane+Docmost) 과설계 → **Forgejo(또는 Gitea) 통합 도입 + "Forgejo용 MCP 서버" 기여**가 통합·permissive·기여복리·AI학습을 한 우물로 충족. AI 공백=기여 기회로 전환 (7) **검증이 바로잡은 것**: 빈공간 부분반증/토큰 인과오류/Markplane 169★/GitLab 평가누락(alternative blindness)/AGPL 회사정책 게이트/Backlog.md 학습 비전이·버스팩터1. 액션: 법무 AGPL 확인→Forgejo 파일럿→GFI 첫기여→MCP RFC. Sources: Cloudflare, AGPL/EPL 1차출처, Google AGPL금지정책, gh api 실측

## [2026-05-22] create | Vercel 스킬 3종 + 워크플로우 연계 가이드
- created: [[vercel-skills-and-workflow-integration]] — Vercel 공식 Claude Code 스킬 3개 카탈로그 + Superpowers/Plan Mode 워크플로우 연계 방법. (1) **Part 1 스킬 3종**: ① `vercel-react-best-practices` (69 룰, 8 카테고리: async/bundle/server/client/rerender/rendering/js/advanced — React/Next.js 성능 안티패턴 방지, 웹 프로젝트 최우선) ② `vercel-composition-patterns` (4 카테고리: architecture/state/patterns/react19 — boolean prop 폭증 방지, compound components, React 19 use/no forwardRef) ③ `vercel-react-native-skills` (8 카테고리: list-performance/animation/navigation/ui/state/rendering/monorepo/configuration — Expo/RN 전용, 웹 프로젝트 무관) (2) **Part 2 워크플로우 연계**: 🅰️ Superpowers 3단계 — brainstorming(룰을 옵션으로 제시: "use client 패턴 vs Server Component 권장")/writing-plans⭐(룰을 사양으로 — 플랜 전 invoke + Task별 "적용 룰" 라벨 + Self-Review 시 룰 기준 점검)/executing-plans(ce-code-review에게 "Vercel best-practices 기준 audit" 명시). 🅱️ Plan Mode 5-Phase — CLAUDE.md 5번 "Skill Discovery" 섹션이 핵심 연결점 + Phase별(Explore/Plan agent/Final Plan/ExitPlan) 끼워넣기 (3) **비유**: Vercel 스킬 = "건축 시방서", brainstorming = 컨셉 스케치(시방서 안 봐도 가능), writing-plans = 구조 도면(시방서 절대 필요), executing-plans = 공사, Plan Mode = "약식 도면 + 즉시 시공" (4) **추천 3중 안전망**: ①작업 시작 시 스택별 스킬 invoke ②플랜 Task에 "적용 룰" 라벨 ③완료 후 code-review에 audit 의뢰 (5) **자동화 강화**: CLAUDE.md 매핑 강화 / settings.json PreToolUse hook / Plan 템플릿 강화 (6) **핵심 통찰**: "룰북이 있어도 펴지 않으면 의미 없다" — 스킬은 자동 강제력이 약하므로 플랜 단계에서 명시적 매핑이 핵심. CLAUDE.md "Skill Discovery" 섹션이 그 안전망.

## [2026-05-22] create | React Transition (useTransition / startTransition) 개념 정리
- created: [[react-transition]] — React 18 Transition API 개념 설명. 상태 업데이트 우선순위 2종(긴급/비긴급) 구분, startTransition으로 폴링 업데이트를 non-blocking 처리, useTransition의 isPending 활용법, 편의점 계산대 비유, React 18 async 제약 주의사항

## [2026-05-22] create | Next.js 페이지 성능과 SWR/Server Component 개념 정리
- created: [[nextjs-performance-and-swr-concepts]] — Next.js App Router(React 19) 환경 페이지 전환 속도 저하 원인 분석 + FE 초보용 핵심 개념 5섹션 정리. (1) **핵심 문제 3가지**: ① `"use client"` 남용 — 햄버거 셀프 조립 비유, JS 다운로드→실행→fetch→렌더 waterfall ② "마운트 후 fetch Waterfall" 시간순 시퀀스 (50→300→500→501→1000→1050ms vs Server Component 0→500ms) ③ "SWR 미사용" — 단골 카페 비유, 매 페이지 이동마다 캐시 부재 재요청 (2) **SWR 심화**: 라이브러리(Vercel/swr.vercel.app) + 전략(RFC 5861 stale-while-revalidate) 두 의미, 4단계 사이클(즉시 표시→백그라운드 fetch→캐시 비교→리렌더), 우유 사오기 비유, 자동 기능 5종(dedupe/revalidateOnFocus/revalidateOnReconnect/자동 재시도/mutate) (3) **캐시 위치**: 브라우저 메모리 JS Map, F5/탭닫기로 사라짐, 5계층 캐시 매트릭스(SWR/HTTP/Service Worker/Redis/CDN) — "책상 위 메모 vs 책장 vs 사서가 외운 정보" 비유 (4) **Single-Threaded인데 어떻게 Background Fetch**: JS 엔진(V8) 메인 스레드 1개 + 브라우저(C++) multi-thread(네트워크/타이머/렌더링/Disk I/O), 1인 피자집 비유(셰프=메인스레드, 오븐=네트워크 스레드, "띵!"=callback, 할일목록=Task Queue, 셰프 확인=Event Loop), fetch 0ms 위임→다른 코드 계속→300ms 응답→Task Queue→302ms 콜백 실행, "non-blocking I/O" + async/await도 syntax sugar, 진짜 멀티스레드는 Web Worker/Service Worker/SharedArrayBuffer (5) **Server Component vs SWR 관계**: "절반은 맞고 절반은 아님" — 첫 페이지 로드는 RSC 충분, 그러나 5가지 상황(데이터 변경/같은 데이터 여러 곳/백그라운드 자동 갱신/Optimistic UI/페이지 재방문)에서 SWR 필요, 식당+미니바 비유("첫 상차림"=RSC vs "식사 중 운영"=SWR), 7시나리오 매트릭스, 2 패턴(Server-First 공식 권장 vs Hybrid 현실) (6) **처방 매트릭스**: Streak SQL 단일화(`async-parallel` ~30x)/SWR 도입(`client-swr-dedup`)/Server Component 전환(`server-parallel-fetching`)/Suspense 경계(`async-suspense-boundaries`) (7) **부록**: Vercel react-best-practices 69개 룰 8 카테고리(async/bundle/server/client/rerender/rendering/js/advanced) 개요 + 문서 개념↔룰 매핑 5건 + `client-swr-dedup` Incorrect/Correct 원문 코드. Sources: SWR 공식(swr.vercel.app), RFC 5861, Vercel react-best-practices 스킬 룰 파일

## [2026-05-22] create | Two Pointer Read/Write 패턴 완벽 가이드
- created: [[two-pointer-read-write-pattern]] — read/write 두 포인터 in-place 필터링 패턴 8섹션 정리. (1) 핵심 정의: read(스캔, 항상 전진) + write(유효 원소 자리, 조건 시 전진), `read ≥ write` 불변량으로 덮어써도 안전 (2) 12살 비유: 사진첩 정리 — read=손가락, write=새 앨범 다음 페이지 (3) 일반화 코드 구조 + 3가지 구성요소 (4) `move_zeroes([0,1,0,3,12])` 단계별 ASCII 시각화 (5) **불변량**: `nums[0:write]`=확정 유효, `nums[write:read]`=스킵됨, `nums[read:]`=미탐색 — "불변량 먼저" 사고법 (6) 패턴 식별 신호 5종 (in-place 제거/중복 제거/끝으로 이동/순서 유지 필터링/O(1) 공간) (7) LeetCode 매핑 6선: 26 Remove Dup / 27 Remove Element / 80 Remove Dup II / 283 Move Zeroes / 905 Sort by Parity / 1089 Duplicate Zeros (8) 변형 A swap (원본 보존, 283/905) vs B overwrite (버려도 됨, 26/27/80) (9) 자주 하는 실수 3건: read 조건부 전진, write 덮어쓰고 원본 손실, write +=1 누락/중복 (10) 다른 two-pointer 비교 매트릭스: read/write vs left/right(수렴) vs fast/slow(속도차) vs sliding window(구간) — 암기 팁 4종 (11) 연습 문제 LeetCode 27 빈칸 채우기 (12) 다음 확인: 역방향 read/write (88/1089), 다중 조건 (80), 불변량 작성 훈련. 관련 풀이: `da_python/src/leetcode/move_zeroes_283.py`

## [2026-05-21] create | Dutch National Flag (DNF) Concept Deep Dive
- created: [[dutch-national-flag]] — concept-explainer 8섹션 리포트 + 포인터 초기값 Q&A 통합. (1) Dijkstra 1976, 3-way partitioning, in-place + O(1) 공간 + 1-pass 알고리즘 정의·역사 (2) 핵심 개념: low/mid/high 3-포인터 + 불변 조건(invariant) — `[0,low)`=0확정, `[low,mid)`=1확정, `(high,n-1]`=2확정, `[mid,high]`=미검사 영역 (3) 분기 다이어그램 + Python 구현 + 복잡도 증명 스케치 (미확인 영역 매 스텝 1씩 감소) (4) **3️⃣-A 포인터 초기값 Deep Dive** (사용자 질문 통합): L=0/H=n-1 은 "값이 있는 자리"가 아니라 "영역의 경계선", M=0 은 "배열 크기 1" 때문이 아니라 "검사 안 한 영역의 시작점" — 책장 비유(L칸=다음 빨간책 자리/H칸=다음 파란책 자리/M=지금 보는 책), n=1 케이스 추적, 사고 프레임(초기값은 어떤 invariant를 처음부터 만족시키나로 정한다) (5) 유즈 케이스: LeetCode 75 + 3-way QuickSort(Bentley-McIlroy) + Pivot equal-key 처리 + 카테고리 데이터 in-place 그룹화 (6) 비교 매트릭스 4종: DNF vs Counting Sort vs 2-pointer Partition(Lomuto/Hoare) vs Bentley-McIlroy 3-way — 패스 수/공간/안정성/카테고리 수 차이 (7) 흔한 실수 5건: `mid < high`로 마지막 칸 누락, `2` 분기에서 `mid++` 동시 호출, `0` 분기 `mid++` 누락, `high = n` off-by-one, invariant 없는 즉흥 코딩 (8) 학습 리소스: Sedgewick & Wayne *Algorithms 4e* / Dijkstra *A Discipline of Programming* / Bentley-McIlroy 1993 / David Gries Cornell 2018 강의노트 / LeetCode #905·#922 일반화 연습 (9) 트렌드: pdqsort (Pattern-defeating QS, Rust/C++ 표준) + Branchless variants. Sources 9 (Wikipedia, Princeton algs4, Baeldung, GeeksforGeeks, Dev.to, OpenGenus, arXiv 2106.05123, Medium). 관련 풀이: `da_python/src/leetcode/sort_colors_75.py`

## [2026-05-20] create | AX(AI Transformation) Deep Research 3-노트 시리즈
- created: [[01-ax-concept-vs-dx]] — AX 개념·DX 관계·falsification gate(양론 병기)·배경(시장/정책/산업 도입률). 16 출처(`[Independently-Audited]` 7건 + `[Self-Reported]` 9건). 회색지대 분류 8 케이스 부록표 신설. **사실 정정**: ① "AX"는 **Korean-Japanese coinage** 확인 (영문은 "AI Transformation" 풀네임) ② McKinsey 70~80% 실패율 → **RAND 2024 RRA2680-1** 정정 ③ Acemoglu **단독** (Restrepo 미포함), "Simple Macroeconomics of AI" NBER w32487 (2024-04, TFP 0.53~0.66%). Falsification gate 평가: (i) 학계 회의론 "AX≠DX 구분 불가" 명시 X = 불충족 + (ii) 컨설팅 정의 90%+ DX 중복 = 모호 → **양론 병기 채택**.
- created: [[02-ax-success-cases]] — 4 사례 카테고리 분리: (b) JPMorgan LLM Suite + Maersk AI 물류, (c) Siemens Industrial Copilot, (a) Microsoft Copilot 사내 전환. **JPMorgan deep dive** (6요소 전수): OpenAI+Anthropic 다중 벤더 + Azure/Snowflake/AWS 3-스택 + RAG+권한 필터 + 8주 모델 업데이트 사이클 + Firmwide CDO AI Model Risk Framework + COiN(2016)≠LLM Suite(2024) 분리. **Induced 패턴 5건 추출** (Task 4 framework용): ① 5-레이어 하이브리드 아키텍처 ② 도메인 IP self-build + 모델 외부 ③ Pilot Happy path 편향 ④ 측정 가능성 카테고리 격차 ⑤ 거버넌스 ∝ 규제 강도. 15 출처(`[Independently-Audited]` 4건).
- created: [[03-ax-process-framework]] — **6단계 framework** (① 진단 ② 비전 ③ 우선순위 ④ 파일럿+CoE ⑤ 스케일링+Responsible AI ⑥ 측정·KPI) — induced 사례 ID + imported 출처 URL 부착. 컨설팅 5사 비교표 (McKinsey/BCG/Deloitte/Accenture/Gartner). **백엔드 엔지니어 횡단 부록** (framework 외 별도 H2): DevOps→MLOps→LLMOps→AI Platform Engineer 진화 + 5 레이어 기술 스택 (vLLM/pgvector/RAGAS/Langfuse/NIST RMF) + 30/60/90일 학습 로드맵 + AX 인터뷰 framing. **Anti-Pattern**: RAND 5대 실패 원인 + Acemoglu/Evans/Marcus 외부 비판 3각 + 컨설팅 자인 신호 (McKinsey 6%·BCG 5%·MIT SMR 40%·HAI 사건 56.4%↑). 19 출처(`[Independently-Audited]` 7건).
- **plan validation**: v1→v2→v3 3차 정제. document-review 5 페르소나 14건 → 5건 v2 반영(B/C/D/G/H+I). rl-verify 4 페르소나 20건 → P1 7건 + P2/P3 best judgment v3 반영. plan 파일: `~/.claude/plans/ax-kind-rabbit.md`, 검증 산출물: `~/.claude/rl-verify/ax-plan-verify/`. Memory 저장: [[reference_skill_mapping_deep_research]] + [[reference_ax_term_status]] (회색지대 8케이스 부록표 포함).

## [2026-05-16] update | 홍길동 design doc v2 + v3 갱신 (document-review + rl-verify 합의)
- updated: [[hong-gildong-service-design]] — v2 (6 페르소나 document-review 반영) + v3 (rl-verify Iteration 1 사실 검증). **v2 변경**: §0 Phase 0 + Kill Criteria 신설 / MVP 카테고리 7→4 축소 / GlobaLeaks·K-MHaS·entity_links·Impact Report·3위원회 Phase 2 deferral / 실 운영비 ₩5,900-11,630K/월 보강 / §7.4 SLAPP·SLA·신고 폭주 / §7.5 정치 중립 모순 처리 / §8 보안 11항목 / §9 v1 결정 vs v2+ 유보 매트릭스 / §10 KPI 사이드카. **v3 사실 정정 8건**: ① 대법원 2007다8333 → 2008다53812 (2009.4.16. 전합) 사건 번호 정정 ② 공직선거법 250조 처벌 구조 (1항 5년·3,000만 / 2항 7년·500-3,000만 / 4항 딥페이크 5,000만) 분리 ③ Fly.io 가격 (2GB $20→$11, 1GB $10→$6) 초당 과금 ④ Cloudflare R2 "외부 클라우드 egress $0.09" 삭제 (R2 egress 전방향 무료) ⑤ 공익신고자 보호법 "498개" 표기 제거 (471개 내외) ⑥ ProPublica "$45-50M (2025)" → "$64.3M (2024)" ⑦ 헌재 결정 병합 번호 2018헌바330 병기 ⑧ 위법성 조각 판결 사건번호 2022도13425 명기. **v3 부분 수정**: 정통망법 70조 2항 자격정지 10년 추가 / 44조의2 "즉시 발동" → "판단 어려움 전제 선택적 발동" / 2022다284513 인용 맥락 주의 / 뉴스타파 ~3.7만 명 [Uncertain] / iOS PWA opt-in 10x + delivery 3x 구분 / 한국 데스크톱 40-50% [Likely] / App Store 거부율 25% 명시. **v3 아키텍처 Issues**: Fan-out 1K/10K 근거 부재 → §4.1-2 read fan-out 기본 / Phase 2 big bang → 2a(데이터)/2b(품질)/2c(인프라) 서브페이즈 분해 + 2-4주 stabilization gap. 6 페르소나 document-review + 4 agent rl-verify = 10 관점 검증 완료. 잔여 v4 권고 7건 (observability/legal_log standby/R2 1h→15분/Fly portability 등).
- created: [[docs/demiurge/rl-verify/hong-gildong-design/plan.md]] + [[docs/demiurge/rl-verify/hong-gildong-design/report.md]] — Tier 3 수렴 검증 산출물

## [2026-05-16] create | 홍길동(Hong Gildong) 부조리 폭로 SNS 종합 디자인 v1
- created: [[hong-gildong-service-design]] — 4개 ce-web-researcher 병렬 리서치 합성: (1) 글로벌 ICIJ($6.4M)/ProPublica($45-50M)/OCCRP Aleph/I Paid A Bribe/GlobaLeaks vs 한국 뉴스타파(3.7만 후원)/청와대 국민청원(정권교체 후 트래픽 -99.3%)/디시·네이트판 비교, (2) 한국 법 4대 리스크 (사실적시 명예훼손 형법 307조 1항 2021헌마1113 합헌 + 정통망법 70조 + 임시조치 §44조의2 30일차단 + SLAPP 반-SLAPP법 부재 + 공직선거법 250조), 위법성조각 형법 310조 + 대법원 2007다8333 운영자 책임 3요건 + 2024.1.4. 인터넷운영자 판례, (3) 7카테고리 택소노미 (TI 5분류 × ACFE Fraud Tree × 권익위 교차 도출: 공직권한 남용/금품향응/예산횡령/재무부정/이해충돌/사법방해/구조적 포획) + ICIJ 4노드 그래프 데이터 모델 + Santa Clara Principles 2.0 + IFCN + K-MHaS 한국어 분류기, (4) 익명(GlobaLeaks Tor)/실명(SNS) 채널 아키텍처 분리 + "So What?" 권익위·언론사 연계 파이프라인, (5) Web-first PWA 권장 (한국 데스크톱 ~48% + App Store Guideline 1.1.1 UGC 폭로 앱 리스크 + iOS 푸시 10-15x↓), Next.js + Postgres(recursive CTE 지식그래프) + Redis + Meilisearch + Cloudflare R2(zero egress) + BullMQ + Fly.io 스택 월 $87-100, (6) 수익모델 복합형 70% 시민후원 + 20% 데이터/API 라이선스(OCCRP Aleph) + 10% 그랜트 + 광고/정부지원/암호화폐 단독 회피, (7) 12-24개월 3-Phase 로드맵 + 정치중립 헌장 + SLAPP 대응 + 콘텐츠위원회·시민자문위원회·법무자문단. 출처 16건. 본 v1은 document-review + rl-verify 검증 대기.

## [2026-05-15] update | URL Mention 문서 — Favicon 섹션 보강
- updated: [[url-mention-unfurling]] — favicon 관련 내용 6가지 위치에 병합. (1) 2️⃣ 핵심 개념 fallback chain 다음에 💡 보충 박스 추가 (favicon은 메타 우선순위와 별개의 5번째 추출 단계 = `<link rel="icon">` 직접 탐색), (2) 7️⃣ 흔한 실수 테이블 #8행 추가 (favicon 상대 경로 미변환 → urljoin 필수), (3) 8️⃣ 예제 2의 favicon_tag 코드에 인라인 주석 보강 (OGP/Twitter Card에 favicon 없음, "icon"/"shortcut icon"/"apple-touch-icon" 부분일치 감지), (4) 🔮 트렌드 항목 추가 (다크모드 대응 SVG favicon + prefers-color-scheme + PWA theme_color), (5) **🔖 Appendix: Favicon — URL Mention 카드의 사이트 로고** 부록 신설 7개 하위 섹션: A-1 정의(IE5 1999, "이름표 스티커" 비유, 등장 6곳) / A-2 포맷 비교 매트릭스 5종(.ico/.png/.svg/.gif/.jpg, JPG 비권장 이유=투명 배경 불가+압축 노이즈) / A-3 HTML 발행 방법 2가지(/favicon.ico convention vs <link> 명시 + apple-touch-icon + manifest) / A-4 권장 사이즈 매트릭스(16/32/48/180/192/512) / A-5 발행자 측 흔한 함정 4가지(캐시/HTTP-HTTPS/iOS touch icon/상대 경로) / A-6 발행자·추출자·렌더러 3관점 역할 분리 / A-7 더 알아볼 것(다크모드/PWA/SEO/Shodan fingerprint), (6) Sources 2건 추가(RealFaviconGenerator, MDN link rel=icon 사양 → 12→14건). frontmatter tags에 favicon 추가, updated 필드 추가

## [2026-05-15] create | URL Mention (URL Unfurling) Concept Deep Dive + Python 구현
- created: [[url-mention-unfurling]] — concept-explainer 8섹션 리포트. (1) URL Mention = 텍스트 속 URL 자동 감지 → 메타데이터 추출 → 미리보기 카드 렌더링. Facebook OGP 2010 → Slack "Unfurling" 용어 대중화, (2) 3-레이어 구조 (Detector/Fetcher/Parser) + Cache + Renderer, (3) 메타 우선순위 폴백 체인: Open Graph → Twitter Card → HTML `<title>/<meta>` → oEmbed, (4) Slack 32KB / Facebook 512KB / Twitter 1MB / LinkedIn 3MB 다운로드 한도, (5) OGP vs Twitter Card vs oEmbed 비교 매트릭스 (정적 메타 vs 인터랙티브 iframe 임베드), (6) SSRF 5계명: URL 정규화 → IP 해석 검사, 사설 대역 차단(10/8, 172.16/12, 192.168/16, 127/8, 169.254/16, fc00::/7), DNS Rebinding 방어(매 hop 재해석), egress default-deny, Content-Type 검증, (7) AWS 메타데이터 서버(169.254.169.254) 명시 차단 패턴, (8) Python 구현 4종: ① BeautifulSoup 최소판 ② SSRF-safe 동기판(ipaddress + socket.getaddrinfo + stream chunk 누적 한도 + charset-normalizer) ③ async + Redis 캐싱(httpx + 병렬 unfurl + URL detect regex max 5) ④ linkpreview 라이브러리 한 줄, (9) iMessage 클라이언트 사이드 unfurl 프라이버시 트레이드오프 + Reddit Embedly 위임 사례, (10) Anti-pattern 3대(검증 없는 fetch / 동기 메시지 응답 결합 / 캐시 부재). Sources 12 (Slack 공식, ogp.me, oembed.com, OWASP SSRF Cheat Sheet, PortSwigger, linkpreview/metadata_parser PyPI, 9to5Mac 보안 리서치)

## [2026-05-13] create | Claude Code 컨텍스트 자산 4-Scope 모델 (CLAUDE.md/Rules/Skills 로딩 메커니즘)
- created: [[claude-context-assets-4-scope-model]] — 3차 수렴 검증 결과 정리. (1) 4-Scope 모델: Always-on(CLAUDE.md+paths 없는 rule) / Pattern-gated(paths 있는 rule) / On-demand(skills/agents) / Enforcement(hooks/permissions), (2) 사실 오류 5건 정정 (override→concatenate, AGENTS.md 자동 인식 안 됨, 8단계→5계층+동시 로드, Rules ↔ nested 직교 관계, 사람용/AI용 이분법→3분법+공유 카테고리), (3) 통합 자산 매트릭스 14종(README/CLAUDE.md/nested CLAUDE.md/.claude/rules/.claude/skills/.claude/agents/.claude/commands(레거시)/output-styles/hooks/.claudeignore/.worktreeinclude/.mcp.json/AGENTS.md), (4) Skills vs Rules 결정 주체 차이: Skills=LLM 주도(description 보고 자율 호출) vs Rules=런타임 주도(paths 매칭 자동 주입, frontmatter는 LLM 미노출), (5) Rules 컨텍스트 잔존 모델: 매칭 시 message history 누적 → compaction 시 제거 → 다시 매칭 시 재로드 → "시간 지연 로드"이지 "영구 제외" 아님, (6) 진짜 토큰 절약 수단 3가지(.claudeignore, Skills disable-model-invocation, root CLAUDE.md 200줄 이하), (7) Nested CLAUDE.md 생존 7가지 이유(하위 호환성/근접성/계층 누적/거버넌스 분산/도구 호환/Git blame/폴더 진입 UX), (8) 의사결정 가이드 4축(팀 규모/규제 강도/도구 다양성/변경 빈도) + Hook 트리거 신호 + 단일 팀→보안 규제 마이그레이션 4단계. UNVERIFIED 3건(중복 로드/`/clear` 동작/frontmatter LLM 노출 여부). Sources 7건 모두 docs.claude.com 공식

## [2026-05-13] update | Trivy 자동 보안 패치 운영 — 6시간 빈도 디테일 후속 검증 추가
- updated: [[trivy-auto-patch-cron-vs-ci-design]] — §4 환경 사실 5→8개 확장 (E-6 macOS 캐시 경로 `~/Library/Caches/trivy/`, E-7 Trivy 0.69+ 기본 OCI 타깃 `mirror.gcr.io/aquasec/trivy-db:2`, E-8 NextUpdate TTL=24h). §8 보완 #1 옆 후속 참조 💡 추가. §10 회고 "권고를 한 번 더 깨러 가기" 메타 교훈 추가. §11 신규 섹션 "6시간 빈도를 어떻게 운영할 것인가" 추가 (7개 하위 절): 처음 권고한 metadata.json UpdatedAt 폴링 3계층 패턴이 두 번째 rl-verify로 사실 오류 4건 + 설계 결함(NextUpdate TTL 24h라 폴링 무의미, "정각 회피 마진"은 공식 권고 아님, 안전망 cron은 폴링과 race) 드러남 → Random jitter(Google SRE Book Ch.24, thundering herd 방지, `sleep $((RANDOM % 600))`) SRE 표준 도입 → Healthchecks.io는 over-engineering 인정(부재 감지 dead-man switch 본질이지만 우리 케이스엔 Slack webhook으로 충분) → 최종 단순화 코드 1줄로 수렴(6h cron + random jitter + Slack webhook + 환경변수 4개). §11-7 처음 vs 최종 비교표 8개 항목. 출처 추가: Google SRE Book Ch.24, AWS Exponential Backoff and Jitter, Trivy 소스코드 (pkg/db/db.go, pkg/metadata/metadata.go, cron.yml), Healthchecks.io, trivy-action 2026-03 공급망 사고

## [2026-05-13] create | Trivy 자동 보안 패치 운영 모델 — Cron 배치 vs CI 트리거
- created: [[trivy-auto-patch-cron-vs-ci-design]] — 모노레포(Go/Python/Kotlin) 의존성 취약점 자동 패치 워크플로우를 5개 검증 관점(CONTRARIAN/SecOps/DevOps/Researcher/Simplifier)으로 교차 검증. 옵션 A(Cron 배치 매시간 → trunk 별도 보안 PR) vs 옵션 B(CI 시점 PR 브랜치 자동 패치) 비교. 발견사항 9개(D-1~D-9): D-1 Dependabot/Renovate 산업 표준은 default branch 전용 → 옵션 A 정렬 / D-2 옵션 B는 branch protection enforce_admins+race+2024 Confused Deputy/Merge Conflict Tango/Branch Merge Shuffle 공격 벡터 / D-3 매시간은 Trivy DB 6h 빌드 주기 대비 75% over-polling / D-4 release/* 미커버 구조적 갭 / D-5 0-day는 GHSA T+2h+Trivy DB T+9h+cron T+1h = 최악 24h+ → CISA KEV feed fast-path 필요 / D-6 CI Trivy non-blocking + workflow_run 이미지 스캔 → PR 게이트 전제 부정확. 위협 모델 매트릭스 T1~T5(옵션 A 10/15 vs B 7/15), 운용 리스크 10항목 비교(33/40 vs 20/40 vs 31/40). 최종 권고: 옵션 A 유지 + 4계층 보완(빈도 6h, KEV fast-path, release/* 커버리지, GH Actions cron 이중화). CVSS SLA 표(CISA BOD 22-01 14일, NIST SP 800-40r4 15일, UK SS-033 7일, PCI 30일, OWASP SAMM 24~72h). 메타 교훈: CONTRARIAN 의무화, 환경 사실 선확인, 산업 표준 닻

## [2026-05-13] create | 동시통역 (Simultaneous Interpretation) 서비스 Deep Research
- created: [[simultaneous-interpretation-service]] — deep-research 3-phase 결과. (1) 표준 Cascaded 파이프라인 (ASR→NMT→TTS) 아키텍처 + Silero VAD 16kHz/32ms chunk 사양, (2) TTS가 RTF의 62% 차지 → streaming TTS 적용 시 4200ms→475ms 단축 (Deepgram 검증), (3) 총 latency 목표 500ms(대화)/2-3s(강의), (4) Meta SeamlessM4T v2 + EMMA (Efficient Monotonic Multihead Attention) E2E 아키텍처 + UnitY2 framework (arXiv 2312.05187), (5) Cascaded vs E2E BLEU 비교 (many-to-many 21.6 vs 15.8, into-English 22.0 vs 26.6), (6) 한국어 SOV↔SVO 어순 이슈 + CWMT(Chunk-wise Monotonic Translation) 해결 전략 (arXiv 2404.12299), (7) Samsung Galaxy AI Live Translate 18+ 언어 (Korean 포함, dialer+WhatsApp/KakaoTalk) vs iOS 26 Live Translation (한국어 미지원, ES/PT/DE/FR만), (8) 컴포넌트 벤더 매트릭스 (Deepgram Nova-3 200-300ms / Cartesia Sonic 3 <200ms / ElevenLabs Turbo v3 300-400ms), (9) 한국어 production stack 권고 [Synthesized]: Deepgram/Whisper KR + LLM MT(register prompt) + Cartesia/ElevenLabs streaming TTS. Sources 11 (arXiv 4, 공식 3, 기술 블로그 4). 확신도 분포: ✅Confirmed 13 / 🟡Likely 9 / 🔄Synthesized 3 / ❓Uncertain 1

## [2026-05-08] create | Python + EventBridge + Lambda + AWS Batch 스택 조사
- created: [[aws-eventbridge-lambda-batch-stack]] — deep-research 3-phase 결과. EventBridge Scheduler vs Rules 매트릭스 (IANA TZ/one-time/DLQ/계정당 수백만 한도), Lambda → Batch 트리거 3경로 (boto3.submit_job / Step Functions submitJob.sync / EventBridge → Batch 직접), IaC 5종 비교 (CDK/SAM/Serverless/Terraform/CFN), Fargate(500 launches/min) vs EC2 Spot 권장 매트릭스, Lambda Python 3.13/3.14 런타임 (Deprecation 2029-06-30), Powertools v3.21+ Pydantic 통합, X-Ray maintenance(2026-02-25) → ADOT 권장, EventBridge DLQ 자가치유 패턴, GitHub Actions OIDC, 의사결정 트리(STACK A 미니멀/B 표준/C 워크플로우). Sources 13 (AWS 공식 9, primary 1, blog 3)

## [2026-05-08] create | Git Ref 버전/자연 정렬 가이드
- created: [[git-ref-version-sort-guide]] — 5섹션 정리. (1) 자연 정렬 vs 사전식 정렬 비교 + GNU sort -V/ls -v/git --sort=v:refname/Python natsort/JS localeCompare 도구 매트릭스, (2) `--sort=v:refname` 문법 분해 (v: 접두어 = version 정렬, refname = 정렬 대상) + git sort 키 표 (refname/v:refname/creatordate/committerdate/taggerdate), (3) refname의 컨텍스트별 의미 (refs/tags vs refs/heads vs refs/remotes), (4) er-* 태그 오름/내림차순/최신 추출 실전 예시, (5) macOS BSD sort 한계, SemVer prerelease 정렬 한계, refname:short 별칭, 전체 경로 정렬 주의

## [2026-05-06] create | Bloom Filter Concept Deep Dive
- created: [[bloom-filter]] — concept-explainer 8섹션 리포트. Burton Bloom 1970, m·k·n·p 수식 (k* = (m/n)·ln2, m = -n·ln(p)/(ln2)², 1% FPR ≈ 9.6 bit/원소), Insert/Query ASCII 흐름, Cassandra/RocksDB/Redis/Bitcoin SPV 유즈케이스, Cuckoo/HyperLogLog/Count-Min Sketch 비교 매트릭스, Cloudflare 메모리 무작위 접근 함정, Learned Bloom Filter 트렌드. Sources 12 (Wikipedia, Cloudflare, Redis, AWS, InfoQ, Berkeley CS170 등)

## [2026-05-01] create | Kotlin Coroutine vs Java Thread/Virtual Thread Deep Dive
- created: [[kotlin-coroutine-vs-java-thread-vthread]] — concept-explainer 8섹션 + 면접 Q&A 10선. JEP 444/491/505 반영 (JDK 24 synchronized pinning 해소, JDK 25 Structured Concurrency 5th Preview), CPS 변환·상태머신, mount/unmount, Dispatchers.IO work-stealing, 메모리/컨텍스트 스위치 비용 3-way 매트릭스, 선택 결정 트리, 안티패턴 8개, JFR 모니터링 가이드. Sources 15+ (공식 JEP 3, Oracle/JetBrains 공식, Inside Java, Rock the JVM, Medium 벤치마크)

## [2026-04-28] create | HTTP 프로토콜 시리즈 (1.1/2/3·QUIC)
- created: [[http1-1-concept-explainer]] — HTTP/1.1 8관점 분석 (persistent connection, pipelining, chunked, caching, RFC 9110~9112)
- created: [[http2-concept-explainer]] — HTTP/2 8관점 분석 (binary frame, multiplexing, HPACK, server push deprecated, Rapid Reset CVE-2023-44487)
- created: [[http1-1-problems-and-http2-evolution]] — HTTP/1.1 6대 문제 → HTTP/2 해결 매핑, 도메인 샤딩 안티패턴, 103 Early Hints
- created: [[why-http1-1-still-dominates]] — HTTP/1.1 잔존 8가지 이유 (CDN edge↔origin, L4 LB, 기업망, 디버깅, REST 생태계)
- created: [[http2-perspective-grpc-and-ecosystem]] — HTTP/2 관점 gRPC 매핑표 (Stream/HEADERS/Trailers/Flow control), APNs, Web Push, K8s API, Envoy xDS
- created: [[http3-quic-concept-explainer]] — HTTP/3 + QUIC 8관점 분석 (UDP+TLS1.3, 0-RTT, connection migration, QPACK, Multipath/MASQUE)
- created: [[http-protocol-interview-qa]] — 면접 Q&A 33문항 (기본/함정/성능/시스템디자인/HTTP3 카테고리)

## [2026-04-24] create | Computer-Use MCP Server Deep Dive
- created: [[computer-use-mcp-server]] — Claude Code 빌트인 MCP 서버로 macOS GUI 앱 직접 조작 (스크린샷, 클릭, 타이핑), 동작 원리, 보안 모델, 4가지 도구 비교

## [2026-04-23] create | SSH vs SSM Session Manager Deep Dive
- created: [[ssh-vs-ssm-session-manager]] — SSH vs SSM 프로토콜 차이, TOFU/PKI 신뢰 모델, MITM 공격, 공격 표면, SSM 통신 구조(폴링/WebSocket), 셸 릴레이 메커니즘, SSM Agent 기본 정보

## [2026-04-23] update | AWS IAM Role — Q&A 검증 반영 (Instance Profile, IMDS, SessionToken 등)
- updated: [[04-aws-iam-role-concept-explainer]] — Q&A 9건 병합: Role 생성 방법, Instance Profile/External ID 상세, AKIA/ASIA 공식 미공개 명시, SessionToken opaque 토큰 정정, IMDS 동작 정정 (EC2 서비스가 STS 호출), Execution Role/Task Role 공식 용어 명시, 같은 계정 Default Deny 설명, Role 선택 가이드 해설. Sources 10→16건

## [2026-04-23] update | AWS IAM Role — STS 상세, CLI 인증 방식, FAQ 보충
- updated: [[04-aws-iam-role-concept-explainer]] — STS API 상세, Action vs ARN 접두사 차이, Lambda+SQS 시나리오, 로컬 CLI에서 Role 사용법 (SSO/Profile Chaining), Organizations 불필요 오해 교정

## [2026-04-23] restructure | AWS IAM 시리즈 번호 체계 + 허브 페이지
- created: [[00-aws-iam-study-guide]] — AWS IAM 학습 가이드 (시리즈 허브 페이지)
- restructured: 01~06 번호 접두어 추가, 읽기 순서 및 레벨별 추천 경로 안내

## [2026-04-22] create | AWS IAM 개념 시리즈 (6개 문��)
- created: [[aws-iam-user-concept-explainer]] — AWS IAM User 8관점 분석
- created: [[aws-iam-group-concept-explainer]] — AWS IAM Group 8관점 분석
- created: [[aws-iam-policy-concept-explainer]] — AWS IAM Policy 8관점 분석
- created: [[aws-iam-role-concept-explainer]] — AWS IAM Role 8관점 분석
- created: [[aws-iam-concept-explainer]] — AWS IAM 전체 개념 8관점 분석
- created: [[aws-iam-architecture-and-integration]] — AWS IAM 4요소 유기적 결합 Deep Research

## [2026-04-22] create | Connection Pool Eviction 전략 Deep Research
- created: [[connection-pool-eviction-lazy-idle]] — Lazy vs Idle/Proactive Eviction, 타이머 리셋 동작, 라이브러리별 비교

## [2026-04-22] create | HTTP Connection Pool, Keep-Alive, Long Polling (2개 문서)
- created: [[python-requests-connection-pool-keepalive]] — Python requests Connection Pool, Keep-Alive, Stale Connection, Timeout 설계
- created: [[long-polling-http-realtime-communication]] — Long Polling: HTTP 실시간 통신의 이해 (Short Polling, SSE, WebSocket 비교)

## [2026-04-21] create | gRPC Concept Deep Dive (Go 중심, rl-verify 검증 완료)
- created: [[grpc-concept-deep-dive]] — gRPC 8관점 분석 + Go 코드 예시 + 수렴 검증 반영

## [2026-04-21] create | Git Tag/Plumbing/Reflog + Shell Heredoc (4개 문서 일괄)
- created: [[git-tag-annotated-lightweight]] — Git Tag 완전 가이드 (Annotated vs Lightweight, GPG, push, 삭제)
- created: [[git-cat-file-for-each-ref]] — Git 내부 명령어 가이드 (cat-file, for-each-ref)
- created: [[git-reflog-recovery-guide]] — Git Reflog 개념과 실수 복구 활용법
- created: [[shell-command-substitution-heredoc]] — Shell Command Substitution + Here Document 패턴 가이드

## [2026-04-21] create | 파일 검색 도구 가이드 + develop/cli 카테고리 신설
- created: [[file-search-find-rg-grep]] — 파일 검색 도구 가이드 (find, grep, rg)
- moved: [[glob-pattern-matching-deep-dive]] — develop/ → develop/cli/로 이동

## [2026-04-21] create | JS/TS 학습자료 시리즈 (8개 문서)
- created: [[00-js-ts-study-guide]] — JS/TS 학습 가이드 (시리즈 허브)
- created: [[01-js-ts-philosophy-and-differentiation]] — JS/TS 철학과 차별점
- created: [[02-js-ts-architecture-and-runtime]] — JS/TS 아키텍처와 런타임
- created: [[03-js-ts-basic-syntax]] — JS/TS 기본 문법
- created: [[04-js-ts-advanced-syntax-and-patterns]] — JS/TS 고급 문법과 패턴
- created: [[05-js-ts-developer-essentials-by-seniority]] — JS/TS 개발자 필수 지식 (레벨별)
- created: [[06-js-ts-testing-patterns]] — JS/TS 테스팅 패턴
- created: [[07-js-ts-project-structure-and-tooling]] — JS/TS 프로젝트 구조와 도구

## [2026-04-21] create | Kotlin+Spring 학습자료 시리즈 (8개 문서)
- created: [[00-kotlin-study-guide]] — Kotlin+Spring 학습 가이드 (시리즈 허브)
- created: [[01-kotlin-philosophy-and-differentiation]] — Kotlin 철학과 차별점
- created: [[02-kotlin-architecture-and-runtime]] — Kotlin 아키텍처와 런타임
- created: [[03-kotlin-basic-syntax]] — Kotlin 기본 문법
- created: [[04-kotlin-advanced-syntax-and-patterns]] — Kotlin 고급 문법과 패턴
- created: [[05-kotlin-developer-essentials-by-seniority]] — Kotlin 개발자 필수 지식 (레벨별)
- created: [[06-kotlin-testing-patterns]] — Kotlin 테스팅 패턴
- created: [[07-kotlin-project-structure-and-tooling]] — Kotlin 프로젝트 구조와 도구

## [2026-04-21] create | Python 학습자료 시리즈 (8개 문서)
- created: [[00-python-study-guide]] — Python 학습 가이드 (시리즈 허브)
- created: [[01-python-philosophy-and-differentiation]] — Python 철학과 차별점
- created: [[02-python-architecture-and-runtime]] — Python 아키텍처와 런타임
- created: [[03-python-basic-syntax]] — Python 기본 문법
- created: [[04-python-advanced-syntax-and-patterns]] — Python 고급 문법과 패턴
- created: [[05-python-developer-essentials-by-seniority]] — Python 개발자 필수 지식 (레벨별)
- created: [[06-python-testing-patterns]] — Python 테스팅 패턴
- created: [[07-python-project-structure-and-tooling]] — Python 프로젝트 구조와 도구

## [2026-04-21] create | POSIX 파일 끝 Newline 원칙
- created: [[posix-newline-at-end-of-file]]

## [2026-04-21] create | Go 학습자료 시리즈 (8개 문서)
- created: [[00-go-study-guide]] — Go 학습 가이드 (시리즈 허브)
- created: [[01-go-philosophy-and-differentiation]] — Go 철학과 차별점
- created: [[02-go-architecture-and-runtime]] — Go 아키텍처와 런타임
- created: [[03-go-basic-syntax]] — Go 기본 문법
- created: [[04-go-advanced-syntax-and-patterns]] — Go 고급 문법과 패턴
- created: [[05-go-developer-essentials-by-seniority]] — Go 개발자 필수 지식 (레벨별)
- created: [[06-go-testing-patterns]] — Go 테스팅 패턴
- created: [[07-go-project-structure-and-tooling]] — Go 프로젝트 구조와 도구

## [2026-04-20] create | HTTP Status Code 429 & 303 완전 가이드
- created: [[http-status-code-429-303]]

## [2026-04-20] create | AutoML Deep Research 2025
- created: [[automl-deep-research-2025]]

## [2026-04-15] create | 서버 개발 핵심 기술 6편 (Kotlin, 동시성, IO, Spring 튜닝, GC, 검증)
- created: [[kotlin-vs-go]]
- created: [[coroutine-gmp-vthread]]
- created: [[async-io-epoll-pgbouncer]]
- created: [[spring-tuning-hikaricp]]
- created: [[gc-g1-zgc]]
- created: [[verification-corrections-summary]]

## [2026-04-14] create | 선착순 쿠폰 발급 시스템 설계
- created: [[flash-sale-coupon-system]]

## [2026-04-14] create | 캐시 전략 완전 가이드
- created: [[cache-strategy-guide]]

## [2026-04-14] create | MSA SAGA 패턴 완전 가이드
- created: [[msa-saga-pattern-guide]]

## [2026-04-14] create | AWS SNS vs SQS DLQ 비교
- created: [[aws-sns-sqs-dlq-comparison]]

## [2026-04-14] create | Throttling, Kill Switch, Blameless RCA 기술 피드백
- created: [[throttling-kill-switch-blameless-rca]]

## [2026-04-14] create | Spring AOP 완전 가이드
- created: [[spring-aop-complete-guide]]

## [2026-04-14] create | Spring 핵심 완전 정복 (IoC, DI, Bean, 테스트, TDD)
- created: [[spring-di-bean-test-deep-dive]]

## [2026-04-14] create | SOLID 원칙 완전 정복
- created: [[solid-principles-complete-guide]]

## [2026-04-14] create | SLI, SLO, SLA 서비스 신뢰성 지표 체계
- created: [[sli-slo-sla-guide]]

## [2026-04-13] create | Neovim 버퍼 개념
- created: [[nvim-buffer-concept]]

## [2026-04-13] restructure | LLM Wiki 레이어 제거, old_wiki → wiki rename
- wiki/ (concepts, entities, sources, synthesis, moc, WIKI-SCHEMA.md) 삭제
- old_wiki/ → wiki/ rename (git mv)
- scripts/batch-ingest.sh, wiki-lint.sh 삭제
- .claude/skills/ingest.md, wiki-lint.md 삭제
- save_obsi.md: wiki/ 직접 저장으로 변경
- CLAUDE.md, index.md 재구성

## [2026-04-09] ingest | SSO Concept Explainer
- source: [[raw/sources/2026-04-09-sso-concept-explainer]]
- created: [[sso-concept-explainer-src]], [[sso]], [[oidc]], [[saml]], [[keycloak]], [[auth0]], [[okta]], [[security-auth]]

## [2026-04-09] ingest | Karpathy LLM Wiki Gist
- source: [[raw/articles/karpathy-llm-wiki]]
- created: [[karpathy-llm-wiki]], [[llm-wiki-pattern]], [[rag]], [[obsidian]], [[rag-vs-llm-wiki]], [[knowledge-management]]

## [2026-04-09] create | LLM Wiki 구조 초기화
- created: index.md, log.md
- updated: CLAUDE.md (위키 운영 스키마 추가)
