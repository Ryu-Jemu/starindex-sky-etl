# starindex-sky-etl

- **한 줄 요약**: 기상·천문·야간광 공공데이터 무과금 예약 ETL 및 온디바이스 밤하늘 관측 지수 앱
- **수행 시기 / 형태**: `2026.09 – 2026.10` · 개인 프로젝트 (아키텍처·ADR-019 지수 규칙·골든 계약 설계 및 검증 주도)
- **핵심 스택**: `Spring Batch` · `S3` · `SwiftUI`

## 서비스 시연 및 실행 화면

| 박명 셰이더 실시간 스카이뷰 | 지역별 야간 관측 지수 상세 시트 | 북극성 · 출몰 천문 시각 상세 | S3 공개 팩 캐시 · 오프라인 상태 칩 |
| :---: | :---: | :---: | :---: |
| <img src="docs/verification/screens/w2-sunset-playback-shader.png" width="175" alt="온디바이스 박명 셰이더 스카이뷰" /> | <img src="docs/verification/screens/w3-index-sheet.png" width="175" alt="야간 관측 지수 상세 시트" /> | <img src="docs/verification/screens/w3-detail-riseset-polaris.png" width="175" alt="천체 출몰 및 북극성 상세 화면" /> | <img src="docs/verification/screens/w3-index-chip-stored.png" width="175" alt="S3 공개 팩 로컬 캐시 상태 화면" /> |

## 내 역할 및 수행 작업
- **역할**: 백엔드 예약 배치 ETL 6종, S3 불변 버전 팩·매니페스트 발행 구조, 백엔드-iOS 공용 골든 계약 및 온디바이스 천문 스카이뷰 앱 전 계층 단독 설계·구현
- **수행 작업**
  - **상시 서버 없는 예약 배치 파이프라인(`backend/`)**: 기상청 단기예보(`SKY`/`PTY`)·천문연 출몰/천문현상·VIIRS 야간광을 수집·집계하는 Spring Boot 4.1 / Spring Batch Job 6종 및 Neon PostgreSQL 18 암호화 백업(`ops/neon/`) 구현
  - **S3 불변 팩 선업로드 · 매니페스트 포인터 원자적 발행기**: 버전별 불변 경로(`packs/{version}`) 업로드 및 검증 완료 후에만 단일 `manifest.json` 포인터를 최종 갱신하도록 구성
  - **온디바이스 C 천문 엔진 스카이뷰 및 골든 계약 검증(`ios/`, `contracts/golden/`)**: `Astronomy Engine(C)`·`CoreMotion`·`Canvas/Metal` 박명 렌더링 결합 및 백엔드(Testcontainers)·iOS(`SkyCore`) 교차 계약 테스트 구축

## 핵심 기능
- **무과금 정적 지수 팩 아키텍처**: 런타임 백엔드 API 서버 비용 `0원`을 유지하기 위해 예약 배치가 정적 지수 팩을 S3 호환 공개 버킷에 발행하고 앱은 CDN/버킷 팩과 로컬 캐시만으로 동작
- **온디바이스 실시간 별자리 · 박명 시뮬레이션**: 네트워크 단절 환경에서도 기기 센서와 내장 C 천문 엔진만으로 실시간 별 좌표·출몰 시각·박명 하늘색 그라데이션 연산

```mermaid
flowchart LR
    API["기상청 · 천문연 · VIIRS 야간광"] --> Batch["GitHub Actions · Spring Batch 6종"]
    Batch --> Neon["Neon PostgreSQL 18 (일일 암호화 백업)"]
    Batch --> S3["S3 불변 버전 팩(packs/v*) → manifest.json"]
    S3 --> iOS["SwiftUI · SkyCore (C 천문 엔진 · 무서버 렌더링)"]
```

## 문제 해결 과정 및 성과
- **공공데이터 해외 러너 IP 차단 시 무음 성공 및 매니페스트 오염 해결**
  - **문제 및 원인**: GitHub Actions 해외 러너 IP에서 `data.go.kr` 연결이 거부될 때 부분 수집 상태로 잡이 종료되어 공개 `manifest.json`을 불완전 팩으로 덮어쓸 위험 확인
  - **해결 과정**: 사전 연결 검증 실패 시 종료 코드 `75`를 반환해 새 러너로 최대 3회 재시도하고, 연속 실패 시 매니페스트 포인터 교체를 차단
  - **검증 및 성과**: 부분 수집 무음 성공 `0건` 보장 및 원천 장애 시에도 iOS 앱이 직전 유효 공개 팩으로 무중단 폴백하는 복원력 확보
- **박명 경계 시간대 포함 및 다중 반올림에 따른 관측 지수 왜곡 해결 (ADR-019)**
  - **문제 및 원인**: 박명 걸침 시각 포함 및 중간 단계 반올림 누적 시 경계 시각 지수가 흔들리고 서버-앱 간 계산 불일치 위험 발생
  - **해결 과정 및 성과**: 온전한 암야 1시간 구간 필터, 달 고도 1시간 평균 및 최종 단일 반올림 규칙을 확립하고 `contracts/golden/` 교차 테스트로 백엔드·iOS 점수 100% 결정론적 일치 달성

## 빠른 실행
```bash
./scripts/test-skycore.sh
(cd backend && ./gradlew test)
./scripts/etl-local-e2e.sh
```

## 디렉터리 구조
```text
├── backend/        # Spring Boot 4.1 · Spring Batch ETL 6종 · S3 불변 팩/매니페스트 빌더
├── ios/            # SwiftUI 앱 및 SkyCore(C 천문 엔진)·SkySensors 패키지
├── contracts/      # 백엔드·iOS 공용 골든 지수 팩·매니페스트 계약 스키마
├── ops/neon/       # Neon 부트스트랩·암호화 백업 복원·팩 고정 스크립트
└── docs/           # 아키텍처 결정 기록(ADR-019) · 주차별 검증 리포트 · iOS 실기 캡처
```
