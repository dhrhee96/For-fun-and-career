# For-fun-and-career

금융공학과 퀀트 리스크 관리를 실험하는 포트폴리오용 저장소입니다. 현재 활성 프로젝트는 `파생상품/` 폴더의 KOSPI 200 옵션 프라이싱, 델타 헤징, 채권 가격 산정 시뮬레이터입니다.

## Active Project

- [파생상품/README.md](파생상품/README.md): 실행 방법, API 설정, 옵션/채권 계산 예시
- [파생상품/main.py](파생상품/main.py): 옵션산정/채권산정 통합 CLI
- [파생상품/pricing_engine.py](파생상품/pricing_engine.py): BSM, Greeks, IV, FDM 엔진
- [파생상품/bond_pricing.py](파생상품/bond_pricing.py): 채권 YTM, Duration, Convexity, DV01, Clean/Dirty Price, Accrued Interest
- [Python vs Java 비교](파생상품/README.md#python-vs-java-채권-계산기): 동일한 채권의 가격·YTM·듀레이션 계산 결과 검증
- [Java 채권 계산기](파생상품/java-version/README.md): Java 17 구현과 JUnit 테스트

## Python vs Java 채권 계산 결과

> **채권 가격·YTM·듀레이션 계산, 예외 처리, JUnit 테스트, Python 결과 비교**

| 계산 항목 | Python | Java | 절대 차이 |
|---|---:|---:|---:|
| 채권 가격 | 9,915.69424751 | 9,915.69424800 | 0.0000004862 |
| 역산 YTM (%) | 3.80000000 | 3.80000000 | 0.0000000013 |
| Macaulay Duration | 2.87328670 | 2.87328670 | 0.0000000010 |
| Modified Duration | 2.81971217 | 2.81971217 | 0.0000000002 |
| Convexity | 9.54438131 | 9.54438131 | 0.0000000009 |
| DV01 | 2.79594037 | 2.79594037 | 0.0000000042 |

**검증 결과: `MATCH`** — 모든 계산값이 허용 오차 `1e-6` 이내에서 일치합니다.

## Repository Layout

```text
.
├── README.md
└── 파생상품/
    ├── api_config.example.json
    ├── bond_pricing.py
    ├── compare_bond_results.py
    ├── data_0020_20260414.csv
    ├── data_scraper.py
    ├── hedging_simulator.py
    ├── java-version/
    ├── main.py
    ├── pricing_engine.py
    ├── README.md
    ├── requirements.txt
    ├── run-tests.ps1
    ├── tests/
    └── visualizer.py
```

## Quick Start

```bash
cd 파생상품
pip install -r requirements.txt
python main.py --mode bond
```

또는 옵션 모드는 다음처럼 실행합니다.

```bash
python main.py --mode option
```

Python과 Java의 채권 계산 결과를 비교하거나 전체 테스트를 실행하려면:

```powershell
python compare_bond_results.py
.\run-tests.ps1
```

## Notes

- `api_config.json`, `.env`, Python cache, 로그 파일은 커밋하지 않습니다.
- GitHub 기본 브랜치는 `main`이며 모든 활성 코드는 `파생상품/`에서 확인할 수 있습니다.
- 계산 결과는 연구/포트폴리오용이며 실제 투자 판단용이 아닙니다.
