# 릴리스 노트

버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

appscan은 Java 웹 애플리케이션(war 또는 디렉터리)을 분석해 다른 WAS, 특히 Apache Tomcat으로 옮길 때 확인할 항목을 보고서로 만드는 도구입니다.

## v0.6.2 (2026-12-01)

코드 검토에서 나온 문제를 고친 버전입니다. 분석 규칙은 그대로입니다.

### Security
- XML 외부 엔티티로 로컬 파일을 읽을 수 있던 문제. web.xml이나 weblogic.xml에서 외부 엔티티를 참조하면 그 파일 내용이 분석 결과에 들어갔습니다. 외부 엔티티와 외부 DTD를 읽지 않도록 막았습니다. 오래된 web.xml의 DOCTYPE은 그대로 읽히지만 DTD는 가져오지 않습니다.

### Fixed
- war 파일 분석에서 weblogic.xml 내용을 읽지 않아 `No file [null]`이 나오고, 세션 복제 설정이 있어도 Session Cluster가 `false`로 나오던 문제. 디렉터리와 war가 같은 결과를 냅니다.
- 존재하지 않는 파일이나 war로 읽을 수 없는 파일을 주면 오류만 출력하고 종료 코드 0으로 끝나며 "Apache Tomcat"을 권장하던 문제. 이제 오류를 출력하고 종료 코드 1로 끝나며 보고서를 만들지 않습니다.
- PDF의 "Imported Java EE Class" 표가 항상 0으로 나오던 문제. 콘솔과 같은 값이 나옵니다.
- `--skip:nio`로 실행하면 JSP, 프로퍼티, jar를 읽다가 NullPointerException으로 멈추던 문제.
- `-f`나 `-v`에 값을 주지 않으면 ArrayIndexOutOfBoundsException이 나던 문제. 이제 사용법 오류를 출력하고 종료 코드 2로 끝납니다.

### Changed
- `-f`가 없으면(다른 옵션만 준 경우) 경로를 묻지 않고 오류로 종료합니다(종료 코드 2).
- `-v`에 0~3이 아닌 값을 주면 조용히 0으로 처리하던 것을 오류로 바꿨습니다.

### Tested
- 이전 버전(v0.6.1)으로 위 6가지를 재현한 뒤 같은 입력으로 수정 후 결과를 확인했습니다. XML 외부 엔티티로 읽게 한 테스트 파일 내용이 결과에 더 이상 나오지 않고, 같은 앱의 디렉터리와 war가 같은 Session Cluster 값을 냅니다.
- Java 8에서 war 분석 전체(디컴파일 포함)와 PDF 7페이지 생성, 한글 이름 입력, `--skip:nio`를 다시 확인했고 Java 17은 `--skip:classdecompile`일 때 확인했습니다.
- 디렉터리와 war의 `summary.log`는 war의 `META-INF/MANIFEST.MF` 한 개로 생기는 파일 수 차이를 빼고 같습니다.

## v0.6.1 (2026-12-01)

`appscan.jar` 하나만으로 실행되도록 라이브러리를 한 jar에 합친 버전입니다. 기능은 v0.6.0과 같습니다.

### Changed
- 빌드 결과가 `appscan.jar` 하나입니다. PDFBox, FontBox, Commons Logging, Procyon, SLF4J와 한글 폰트가 jar 안에 들어 있어 `lib/` 폴더가 필요 없습니다. 크기는 약 8MB입니다.
- 라이선스 문서(`LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`, `licenses/`)를 jar 안의 `META-INF`에도 넣었습니다.

### Tested
- 이 jar 하나만 빈 폴더에 두고 확인했습니다. Java 8에서 클래스 디컴파일을 포함한 war 분석과 7페이지 PDF 생성이 됩니다. Java 17에서는 `--skip:classdecompile`을 줄 때 정상 동작합니다.

## v0.6.0 (2026-12-01)

PDF 라이브러리를 iText 7(AGPL)에서 Apache PDFBox(Apache 2.0)로 바꿔 라이선스 제한 없이 배포할 수 있게 한 버전입니다. 분석 기능과 로그 출력은 그대로입니다.

### Changed
- PDF 생성을 iText 7에서 Apache PDFBox 2.0.31로 교체했습니다. 여백, 줄 간격, 표 모양, 열 비율은 이전 보고서에 맞췄습니다.
- 한글 폰트를 PDF에 임베딩합니다(Noto Sans KR, SIL OFL 1.1). 이전에는 폰트를 임베딩하지 않아 한글 폰트가 없는 PC에서 글자가 깨질 수 있었습니다. 폰트는 한글 음절 전체, KS X 1001 한자와 기호, 라틴 문자만 남긴 수정본이라 용량은 약 4MB입니다.
- appscan 자체를 Apache License 2.0으로 정했습니다. `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`, `licenses/`를 추가했고, 빌드할 때 `dist/`와 jar 안에도 넣습니다.
- 폰트에 없는 글자(이모지 등)는 `?`로 바꿔서 출력합니다.

### Fixed
- WebLogic 애플리케이션에서 PDF를 만들다가 `IllegalArgumentException`으로 멈추고 `4. WebLogic`과 `4. Issue` 페이지가 빠지던 문제. WebLogic 표가 값을 엉뚱한 맵(`ISSUE_SUMMARY_MAP`)에서 꺼내던 것을 고쳤습니다.
- `4. WebLogic` 페이지에서 표가 제목보다 위에 나오던 순서를 제목, 설명, 표 순으로 바로잡았습니다.

### Added
- PDF 모든 페이지 아래에 `Page n of m`을 표시합니다. 이전 코드에도 있었지만 실제로는 출력되지 않았습니다.

### Removed
- iText 7 라이브러리 4개(`itext7-*.jar`). 이로써 AGPL 의무가 사라졌습니다.

### Tested
- 같은 입력(web.xml, weblogic.xml, JSP, 클래스, jar, 프로퍼티가 든 war)으로 이전 버전과 새 버전의 PDF 텍스트를 비교했습니다. 줄바꿈 위치만 다르고 내용은 같습니다. 이전 버전에서 빠지던 6, 7페이지가 추가로 나옵니다.
- Java 8에서 war 분석 전체와 PDF 생성을 확인했습니다. 한글 앱 이름, 드문 한글 음절, 한자, 이모지, 300개 프로퍼티 파일, 여러 페이지에 걸치는 긴 본문과 표도 확인했습니다.
- 속도: 같은 입력으로 번갈아 6번씩 잰 CPU 시간 중앙값이 이전 버전 3.60초, 새 버전 3.13초입니다. 실행 환경의 부하 때문에 벽시계 시간은 편차가 컸습니다.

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
