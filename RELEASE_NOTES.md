# 릴리스 노트

버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

appscan은 Java 웹 애플리케이션(war 또는 디렉터리)을 분석해 다른 WAS, 특히 Apache Tomcat으로 옮길 때 확인할 항목을 보고서로 만드는 도구입니다.

## v0.5.1 (2026-12-01)

JDK 9 이상에서 시작하자마자 죽던 문제를 고친 버전입니다.

### Fixed
- JDK 9 이상에서 시작 시 NullPointerException이 나던 문제. Java 버전을 `Runtime.class.getPackage().getSpecificationVersion()`으로 읽었는데 JDK 9부터 null이 돌아옵니다. `System.getProperty("java.specification.version")`으로 바꿨고, Java 7과 8에서는 이전과 같은 값이 나옵니다.

### Changed
- 배너 버전과 빌드 날짜를 0.5.1, 20261201로 올렸습니다.

### Known issues
- JDK 9 이상에서 클래스 파일이 있는 애플리케이션은 디컴파일 단계에서 `NoClassDefFoundError: sun/misc/URLClassPath`로 실패합니다(procyon 0.5.30). `--skip:classdecompile`을 주면 됩니다.

### Tested
- Java 8: war 분석 전체(web.xml, JSP, 클래스 디컴파일, jar, 프로퍼티)와 `summary.pdf` 생성
- Java 17: 디렉터리 분석, 그리고 war 분석에서 `--skip:classdecompile` 사용 시
- 테스트용으로 만든 작은 war 하나로 확인했습니다. 실제 WebLogic 애플리케이션과 `weblogic.xml` 분석은 확인하지 않았습니다.

## v0.5.0 (2026-12-01)

2017-03-26 작업 폴더(버전 0.5.0, 빌드 20170322)를 처음 GitHub에 올린 버전입니다. 소스는 바꾸지 않았습니다.

### Added
- `src/main/java` 구조, `build.sh`(Java 7 클래스 버전), `VERSION`, README
- 패키지는 `io.sarc.appscan`, `io.sarc.sarcutil`로 통일된 상태 그대로입니다.
- Java 8에서 `-h` 실행 확인
