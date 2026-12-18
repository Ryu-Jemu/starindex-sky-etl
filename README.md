# starindex-sky-etl

- **한 줄 요약**: 기상·천문·야간광 공공데이터 무과금 예약 ETL 및 온디바이스 밤하늘 관측 지수 앱
- **수행 시기 / 형태**: `2026.09 – 2026.10` · 개인 프로젝트 (아키텍처·ADR-019 지수 규칙·골든 계약 설계 및 검증 주도)
- **핵심 스택**: `Spring Batch` · `S3` · `SwiftUI`

## 아키텍처
```mermaid
flowchart LR
    API["기상청 · 천문연 · VIIRS 야간광"] --> Batch["GitHub Actions · Spring Batch 6종"]
    Batch --> Neon["Neon PostgreSQL 18 (일일 암호화 백업)"]
    Batch --> S3["S3 불변 버전 팩(packs/v*) → manifest.json"]
    S3 --> iOS["SwiftUI · SkyCore (C 천문 엔진 · 무서버 렌더링)"]
```

## 핵심 기능
- **무과금 예약 배치 및 불변 팩 발행(`backend/`)**: 상시 API 서버 없이 기상청 단기예보(`SKY`/`PTY`)·천문연 출몰/천문현상·VIIRS 야간광을 수집하는 Spring Batch Job 6종 구성, 불변 버전 경로(`packs/{version}`) 선업로드·무결성 검증 완료 후 단일 `manifest.json` 포인터를 최종 교체
- **온디바이스 실시간 천문 스카이뷰(`ios/`)**: 런타임 서버 호출 없이 기기 내 `Astronomy Engine(C)`·`CoreMotion`·`Canvas/Metal`로 별 좌표와 박명 하늘색 변화 직접 연산
- **단일 골든 계약 교차 검증(`contracts/golden/`)**: 동일 골든 지수 팩·매니페스트 스키마를 백엔드(Testcontainers)와 iOS(`SkyCore`) 단위 테스트가 동시 검증

## 핵심 트러블슈팅 및 검증
- **공공데이터 해외 러너 IP 차단 시 무음 성공 방지 및 직전 매니페스트 유지**
  - **원인**: GitHub Actions 해외 러너 IP에서 `data.go.kr` 연결 거부 시 부분 수집 상태로 배치가 종료되어 공개 매니페스트를 오염시킬 위험 확인
  - **해결**: 사전 연결 검증 실패 시 종료 코드 `75`를 반환해 새 러너로 최대 3회 재시도하고, 연속 실패 시 `manifest.json` 포인터 갱신을 중단해 iOS 앱이 직전 유효 공개 팩을 그대로 유지하도록 보호
- **야간 관측 지수 박명 경계·다중 반올림 왜곡 교정 (ADR-019)**
  - **원인**: 박명 걸침 시간대 포함 및 단계별 중간 반올림 누적 시 경계 시각 관측 지수 왜곡 및 백엔드-iOS `SkyCore` 간 점수 불일치 위험 발생
  - **해결**: 박명 걸침 시각을 제외하고 온전한 암야 1시간 구간만 집계, 달 고도 1시간 평균·최종 단일 반올림·시계 주입 테스트로 결정론적 일치 보장
- **암호화 백업 복원 및 운영 버킷 쓰기 격리**
  - **검증 및 설계 경계**: Neon PostgreSQL 18 일일 암호화 백업(`BACKUP_KEY`)·복원 리허설 통과 및 로컬/CI 테스트의 운영 S3 버킷 쓰기 경로 원천 차단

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
└── docs/           # 아키텍처 결정 기록(ADR-019 등) 및 주차별 검증 리포트
```
