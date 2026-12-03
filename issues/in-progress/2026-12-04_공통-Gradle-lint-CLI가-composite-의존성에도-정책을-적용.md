# 공통 Gradle lint CLI가 composite 의존성에도 정책을 적용

- 상태: in-progress
- 발견: 2026-12-04, license 저장소에서 공통 Java lint 진입점 검증
- 영역: Gradle CLI 초기화 스크립트

## 재현

1. Gradle 프로젝트의 settings에 별도 Java 저장소를 `includeBuild`로 포함한다.
2. 포함한 빌드의 Java 소스에 해당 저장소의 일반 빌드는 허용하지만 현재 공통 Spotless가 거부하는 포맷을 둔다.
3. 루트에서 `./gradlew --init-script docs/lint/config/gradle/lint.init.gradle :dependency:build`를 실행한다.

`config/kotlin/lint.init.gradle` 호환 진입점에서도 포함한 빌드에 `spotlessJavaCheck`가 추가된다.

## 원인 및 영향

Gradle이 init script를 루트와 포함 빌드에 각각 평가한다. 두 초기화 스크립트가 모든 빌드에서 공통 settings 어댑터를
연결해 의존성의 컴파일에 소비 저장소 정책이 추가된다. license 저장소의 Java 검사에서는 고정된 sena-auth 및
sena-notification SDK가 각자 정상 빌드되지만 이 진입점에서는 SDK 포맷 오류로 컴파일이 중단됐다.

## 수정 및 검증

CLI 초기화 스크립트는 대상 루트에만 settings 어댑터를 연결한다. 각 빌드가 직접 선택한 settings 정책은 해당 빌드에서
계속 적용한다. `tests/kotlin.sh`에서 두 초기화 진입점으로 composite 의존성의 빌드가 성공하는지 확인한다.
