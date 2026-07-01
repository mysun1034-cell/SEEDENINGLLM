# 04. 조사 — 모델·하드웨어·스택 (P2)

> deep-research(2026-07-01 · 105 에이전트 · 23 출처 · 25 주장 검증 → 23 확인/2 기각).
> ⚠️ 가격·속도·모델 버전은 2025.10~2026.7 기준 · 시간 경과로 드리프트 주의.

## 결론
**지금 큰 장비 사지 마라.** 큰 GPU(DGX Spark/RTX PRO 6000)의 가치는 **파인튜닝 용량**인데, 파인튜닝은 라벨 데이터(R-125)가 있어야 함 = 데이터-게이트. 데이터 없으면 놀리는 용량. → **소형 시작.**

## (A) 모델 — ⚠️ 제약: 중국산 거부 (Qwen 아웃)
| 모델 | 출신 | 라이선스 | 평가 |
|---|---|---|---|
| **Mistral** | 🇫🇷 | Apache-2.0 | **기본값** — 청정·EU 중립 |
| Nemotron | 🇺🇸 NVIDIA | royalty-free | 대안 (가드레일 우회/소송 시 자동종료 조항) |
| **EXAONE** | 🇰🇷 LG | ⚠️ 비상업 가능성 | 한국어·옵틱스 최강이나 라이선스 확인 필요 |
| Llama | 🇺🇸 Meta | 비OSI·700M MAU캡 | 마찰 |
| Gemma | 🇺🇸 Google | 원격 제한권 | PHI 거버넌스 위험 |
| ~~Qwen~~ | 🇨🇳 Alibaba | Apache(7/14/32B) | **중국산 → 제외** |

- 한국어: 8B급 중하위(Llama-3.1-8B KMMLU 38.5%·CLIcK 47.8% 0-shot) → **14~32B + RAG > 못 돌리는 로컬 70B**.
- 트레이드오프: Qwen 강점이 아시아언어(한국어)였음 → 비중국은 한국어 약할 수 있어 **bake-off(우리 데이터 실측) 필수**.

## (B) 하드웨어 — 예산 티어
| 티어 | 장비 | 무엇 | 지금 |
|---|---|---|---|
| 최소 실험 | Mac mini M4/M4 Pro or 단일 소비자 GPU + llama.cpp | 7-14B·1~소수·자비스/개발 겸용 | ✅ 시작 |
| 권장 서빙 | RTX 5090(32GB)류 | 14-32B 빠른 서빙 | 필요 시 |
| 본격 FT | DGX Spark(128GB·70B QLoRA) / RTX PRO 6000(96GB·~$13,250) | 파인튜닝 | ⏳ 데이터 |

- DGX Spark(273 GB/s): 70B QLoRA 파인튜닝 가능하나 dense 70B 추론 **2.7 tps**(대화 불가) = 실험/FT 박스. 서빙은 RTX 5090/PRO 6000이 ~4배(20B 205/215 tps).
- Mac mini M4 via Metal: 7-8B 60-120 tps(7B 4bit ≈ 5GB).

## (C) 추론 스택
- **llama.cpp / Ollama** — 1~소수 사용자. (vLLM은 동시 8~16+ 전엔 과투자·VRAM ~90% 선점.)
- 셋 다 OpenAI 호환 → **base_url 스왑 = 하이브리드 스위치**.
- ⚠️ Ollama compat = experimental · 툴/함수콜 불안정(에이전트·툴유즈 붙이면 재검토 · chat/RAG엔 무관).

## 미해결 (다음 조사)
1. 한국어 요양도메인 모델 **bake-off**(우리 데이터 실측) — 라이선스만으로 못 정함.
2. 14-32B 실제 양자화 footprint·tok/s (Mac M4 MLX vs RTX 5090 32GB).
3. FT가 RAG-only 이길 라벨데이터 임계 (지금 FT장비 불요 근거).
4. **개인정보보호법/CSAP: 온프레 로컬로 충분한가 · PHI 상관가능 '공개 법령' 프롬프트도 클라우드 금지인가 = 변호사 확인(추측 금지).**

## 주요 출처
- Korean bench: Open Ko-LLM Leaderboard2(NAACL 2025), KMMLU/CLIcK, daekeun-ml 벤치
- 하드웨어: LMSYS DGX Spark 리뷰, NVIDIA developer 블로그, VideoCardz(RTX PRO 6000 $13,250)
- 스택: Red Hat(llama.cpp vs vLLM), Ollama docs
- 라이선스: OSI(Llama 비오픈소스), Gemma Terms §3.2, NVIDIA Nemotron Open Model License
