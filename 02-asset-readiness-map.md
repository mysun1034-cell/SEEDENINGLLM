# 02. 자산 준비도 지도 — CareLink 스캐폴드가 이미 갖춘 것

> read-only 코드 조사(2026-07-01). CareLink는 "키 없이 동작 골격 + 키 꽂으면 호출부만 LLM 전환" 철학으로 설계돼 있어, **대부분 새로 만드는 게 아니라 교체점에 끼우는 것.**

## 재사용률
| 트랙 | 재사용 | 새로 만들 것 |
|---|---|---|
| 검산 ML | 90% | 판정부 `zscore_outliers`(services/ai/__init__.py:24) → ML 1:1 교체 |
| RAG 참모 | 100% | 임베딩 인터페이스만 |
| 로컬 LLM | 훅 3곳 | `config.LLM_BASE_URL` + base_url 3줄 |

## (A) 검산 anomaly 엔진
- `services/ai/anomaly.py:407` `detect()` — 9개 탐지기(청구이상·페널티율·시간겹침·유령방문·증시간·자격만료·선청구·감사체인·행위빈도), 각각 feature dict → 규칙 판정 → finding dict.
- **교체점**: `zscore_outliers(items, key)`(services/ai/__init__.py:24)를 ML 호출로 교체. 피처 수집은 그대로.
- 엔진 식별자 `rule_zscore_v8`. 임계(z=2.0·min_n=3)는 "법정 아님·운영 휴리스틱" 주석.

## (B) 로컬 LLM 훅
- 실호출 **3곳**: `scribe._llm_answer:65`·`_llm_route:228`, `answerer._llm_answer:73` — 전부 `anthropic.Anthropic()`.
- anthropic 0.111 = OpenAI 호환 base_url 지원 → `config.LLM_BASE_URL` 추가 + 3곳 base_url 주입으로 로컬(Ollama/vLLM `/v1`) 스왑.
- 동시성 게이트 `services/ai/llm_gate.py`(세마포어).
- ⚠️ 현재 훅은 **클라우드(anthropic) 향함** → 로컬 목표엔 base_url을 로컬로 돌리는 한 겹 필요("클라우드 준비 완료, 로컬 한 겹 남음").

## (C) RAG
- BM25 완성(`services/rag/lexical.py`)·색인 존재·한글 bigram 토큰화.
- 답변 키 유무 자동 분기(stub / LLM).
- 평가 하베스 100%(`services/rag/eval.py` recall@k·MRR·자동 known-item 케이스) — 단 baseline 미기록.
- COG(임베딩 미연결)·CAG(프롬프트캐시 미연결)는 골조.

## (D) 데이터·의존성
- ML 라이브러리 **0**(numpy·torch·sklearn·faiss·sentence-transformers 전무). anthropic만.
- 검산 저장: `billing_statement.confirmed_anomaly_high`(R-107 면책 스냅샷·HIGH 개수만).
- **진짜 신규 = 데이터 인프라**: `anomaly_finding`·`anomaly_label`(R-125) 미도입.

## 정직 경계 (지원금·영업 허위방지)
- **실물** = anomaly 검산·scribe·TAG.
- **골격** = photo_assist(욕창판독 0·임상위험 광고 절대금지)·RAG 법령검색(색인 상태 의존)·COG/CAG.
- forecast/scheduling은 돌지만 "AI 예측"은 과장.
