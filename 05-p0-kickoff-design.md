# 05. P0 착수 설계

> 데이터 척추. 두 갈래 — **B(가볍고 독립)를 먼저, A(메인)는 CareLink 병렬 세션 idle 후.**

## P0-B: RAG baseline 고정 (라이트·먼저 가능)
- **문제**: `services/rag/eval.py`는 recall@k·MRR 계산하나 실 baseline이 게이트에 안 박힘 → P4(시맨틱 승격) 때 개선/회귀 비교 불가.
- **해결방법**: `python -m scripts.eval_rag` 1회 실행 → 현재 recall@1/3/5·MRR 측정 → **회귀가드 테스트로 baseline 핀**(이하로 떨어지면 RED).
- **기대효과**: P4 임베딩 도입 시 개선/회귀를 숫자로 판정(R-58 "측정 우선"). known-item 케이스 재현 가능 → 결정적 테스트.
- **충돌 없음**(billing·models 무관) → 지금 착수 가능.

## P0-A: R-125 검산 flag→정답 캡처 (메인)
설계 = 2테이블(`anomaly_finding` + `anomaly_label`) · R-107 면책 스냅샷 불변 · 추가만.

### 착수 전 확정할 마이크로 결정 5 (추천)
| # | 결정 | 추천 |
|---|---|---|
| 1 | `billing_statement_id` FK 필수? | **nullable** — 감사체인/빈도 finding은 청구서에 안 묶임. 대신 `year_month` 항상 저장 |
| 2 | 부분유니크 키 | **`(org, year_month, code, subject) WHERE is_deleted=false`** (billing_statement_id nullable이라) |
| 3 | 캡처 시점 | **`confirm_month`에서만**·**전 severity 저장**(R-107은 HIGH개수만 유지)·실시간 `/ai/anomalies`는 transient |
| 4 | `metric_json` | detect() finding dict의 `metric`(z값·금액·임계) 그대로 |
| 5 | `verdict` enum | TRUE_POSITIVE/FALSE_POSITIVE/PARTIAL/UNKNOWN + "운영 라벨·법정 아님" 주석(규칙6) |

핵심: `confirm_month`가 이미 detect()를 부르고 `high`만 걸러 R-107에 쓰는데(billing.py:266), 캡처는 **거르기 전 전체 findings**를 저장. R-107 로직은 불변.

### D-D-R-R 시퀀스 (RED 먼저)
1. 레지스트리 R-125 [열림]→진행 표기.
2. **RED 테스트**(`tests/test_anomaly_capture.py`): 멀티테넌트 격리 · 소프트삭제 부분유니크 · 재확정 멱등(finding 중복0) · **R-107 회귀**(`test_billing_anomaly_ack_gate.py` GREEN 유지) · 캡처(전 severity) · 라벨(POST→verdict·직원권한·한국어에러) · 학습셋 추출(finding⨝label).
3. **구현 순서**: 모델 → 마이그(단일head·`verify_migrations` parity) → 캡처훅(billing.py:266 R-107 옆) → 라벨 서비스/엔드포인트 → 스키마 → `migrations/env.py`·`main.py`·`database.py` 등록.
4. check.py ALL GREEN → RED 뒤집기 → 레지스트리 ✅ + 5W1H 커밋 → fetch/rebase/push.

### 파일 지도
- `models/anomaly_finding.py`(신규 · `TenantAuditMixin` 상속)
- `services/ai/anomaly_capture.py`(신규 · 캡처+라벨)
- `billing.py:266`(hook 1곳) · `routers/ai.py`(라벨 POST + 조회 GET)
- `schemas/`(라벨 Pydantic) · `migrations/versions/`(신규 리비전)
- `tests/test_anomaly_capture.py`(신규)

### ⚠️ 실무 주의
CareLink 병렬 세션이 `billing.py`·`models/`·`migrations/`를 커밋 중 → **P0-A는 그 세션이 멈춘 뒤** 착수(같은 파일 충돌 방지). P0-B는 무관.

## 순서
**P0-B(지금) → P0-A(병렬 세션 idle 후).**
