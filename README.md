# starindex-sky-etl

> 기상·천문·야간광 공공데이터 무과금 예약 ETL 및 온디바이스 밤하늘 관측 지수 앱

- **수행 시기 / 형태**: `2026.10` · 개인
- **핵심 스택**: `Spring Boot` · `SwiftUI` · `PostgreSQL`

## 핵심 기능
- **무과금 예약 ETL 파이프라인**: 기상청 단기예보(`SKY`/`PTY`)·한국천문연구원 출몰/천문현상·VIIRS 야간광을 수집하는 Spring Batch Job 6종 및 GitHub Actions → Neon PostgreSQL 18 → S3 호환 공개 버킷 지수 팩 발행
- **온디바이스 실시간 천문 스카이뷰**: 런타임 서버 호출 없이 기기 내 `Astronomy Engine(C)`·`CoreMotion`·`Canvas/Metal`로 별 좌표·박명 하늘색 변화 직접 계산
- **단일 골든 계약 교차 검증**: `contracts/golden/` 지수 팩·매니페스트를 백엔드(Testcontainers)와 iOS(`SkyCore`) 테스트가 동시에 검증

## 핵심 트러블슈팅 및 검증
- **공공데이터포털 해외 러너 IP 차단 및 무음 성공 방지**
  - **원인**: GitHub Actions 해외 러너 IP에서 `data.go.kr` 연결이 거부될 때 부분 수집 상태로 잡이 정상 종료되는 위험 확인
  - **해결**: 사전 연결 검증 실패 시 종료 코드 `75`를 반환해 새 러너로 최대 3회 재시도하고 미해소 시 수집을 조기 중단하도록 수정
- **야간 관측 지수 시간대·반올림 왜곡 교정 (ADR-019)**
  - **원인**: 박명 걸침 시각 포함 및 중간 단계 다중 반올림으로 지수 경계값 흔들림 발생
  - **해결**: 온전한 암야 1시간 구간만 집계하고 달 고도 1시간 평균·단일 반올림·시계 주입 테스트로 결정론적 계산 보장
- **백업 보안 및 운영 버킷 오염 차단**
  - **검증**: 일일 DB 백업 암호화(`BACKUP_KEY`)·복원 스크립트 검증 완료 및 로컬 테스트의 운영 버킷 쓰기 경로 원천 차단

## 빠른 실행
```bash
./scripts/test-skycore.sh
(cd backend && ./gradlew test)
./scripts/etl-local-e2e.sh
```

## 디렉터리 구조
```text
├── backend/        # Spring Boot 4.1 · Spring Batch ETL 6종 · 카탈로그 빌더
├── ios/            # SwiftUI 앱 및 SkyCore(C 천문 엔진)·SkySensors 패키지
├── contracts/      # 앱·서버 공용 골든 지수 팩·매니페스트 스키마
├── ops/neon/       # Neon 부트스트랩·암호화 백업 복원·팩 고정 스크립트
└── docs/           # 아키텍처 결정 기록(ADR) 및 주차별 검증 리포트
```
