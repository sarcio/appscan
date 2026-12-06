# appscan

Java 웹 애플리케이션 이식성 분석기 (v0.6.17)

WAR 파일이나 압축을 푼 웹 애플리케이션 디렉터리를 읽어 다른 WAS로 이관할 때 확인할 항목을 PDF와 로그로 정리하는 도구입니다. `web.xml`, `weblogic.xml`, JSP, 클래스, JAR, 프로퍼티 파일을 분석합니다.

이 저장소는 배포 파일(`appscan.jar`)과 사용 문서를 제공합니다.

## 목차

- [주요 기능](#주요-기능)
- [요구사항](#요구사항)
- [사용법](#사용법)
- [실행 옵션](#실행-옵션)
- [결과](#결과)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)
- [관련 문서](#관련-문서)

## 주요 기능

- WAR 파일이나 배포 디렉터리를 읽어 WAS 이관 시 확인할 항목을 정리합니다.
- 클래스 파일을 디컴파일해 소스 코드 없이 분석할 수 있습니다.
- EJB, JMS, JNDI, 세션 복제, 하드코딩된 IP와 경로, JDBC 접속 문자열, WebLogic과 WebSphere 전용 기능을 찾습니다.
- `WEB-INF/classes`와 `WEB-INF/lib`의 jar, 또는 jar끼리 이름이 같고 내용이 다른 클래스를 찾습니다. 클래스 로딩 순서가 바뀌는 이관에서 동작이 달라질 수 있는 곳입니다.
- 라이브러리의 알려진 취약점(오프라인 대조)과 코드, 설정의 보안 취약 패턴을 함께 찾습니다. 별도 보안 도구가 없어도 쓸 수 있고, 취약점 데이터는 jar를 바꾸지 않고 최신 OSV 데이터로 바꿔 대조할 수 있습니다(`--vulndb`).
- WAR에 복사해 둔 JavaScript 라이브러리(`jquery.min.js` 등, jar 안의 WebJar 포함)를 식별해 알려진 취약점과 대조합니다(Retire.js 데이터 내장, `--jsdb`로 교체).
- 배포물에 남은 개인키 파일, 개인키가 든 키 저장소, 형식이 알려진 토큰(AWS, GitHub, Slack 등)을 찾습니다. 값은 어떤 출력에도 쓰지 않습니다.
- 요청값이 한 메서드(한 JSP) 안에서 SQL 실행이나 HTML 출력까지 가는 경로를 "읽은 곳, 조합한 곳, 쓴 곳" 줄 번호로 보여 줍니다.
- 라이브러리 목록을 CycloneDX 형식 SBOM(`bom.cdx.json`)으로 내보냅니다. jar마다 WAR 안의 경로와 SHA-256을 넣어 좌표를 모르는 사내 jar도 다음 납품본과 비교할 수 있습니다.
- 모든 분석은 네트워크 없이 합니다. 폐쇄망에서 그대로 쓸 수 있습니다.
- 이슈마다 규칙 ID, 위치, 권장 조치를 `findings.csv`로 내보내고, `--baseline`으로 이전 결과와 비교해 해소, 잔존, 신규 항목을 보여 줍니다.
- 한글 폰트를 포함한 PDF 보고서와 텍스트 로그를 생성합니다.
- 필요한 라이브러리와 한글 폰트를 포함한 단일 JAR 파일로 실행합니다.

## 요구사항

- Java 7 이상 (Java 8과 Java 17에서 확인)

## 사용법

```sh
java -jar appscan.jar -f <WAR 파일 또는 디렉터리> [옵션]

```

```sh
java -jar appscan.jar -f /u01/apps/shop.war
java -jar appscan.jar -f /u01/apps/shop --skip:classdecompile
java -jar appscan.jar -f /u01/apps/shop --baseline data/1764600000000_shop/findings.csv
java -jar appscan.jar -f /u01/apps/shop.war --vulndb all.zip
java -jar appscan.jar -f /u01/apps/shop.war --jsdb jsrepository.json

```

## 실행 옵션

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 (옵션 없이 실행해도 나옵니다) |
| `-f`, `--filename` | 분석할 WAR 파일이나 디렉터리 |
| `-v`, `--verbose` | 출력 상세도 (0 ~ 3) |
| `-d`, `--debug` | 디버그 출력 |
| `--skip:classdecompile` | 클래스 파일 디컴파일 생략 |
| `--skip:nio` | NIO 대신 `java.io`로 파일 목록 읽기 |
| `--skip:jspworking` | 이름이 `__`로 시작하는 클래스 파일 제외 (디렉터리와 war 모두) |
| `--baseline <findings.csv>` | 이전 실행의 `findings.csv`와 비교해 `baseline.csv`를 만들고 PDF 결론 페이지과 이슈 상세에 해소, 잔존, 신규, 미확인을 표시 ([이전 결과와 비교](#이전-결과와-비교)) |
| `--vulndb <all.zip 또는 폴더>` | 내장 데이터 대신 OSV가 배포하는 취약점 데이터로 라이브러리를 대조 ([취약점 데이터 갱신](#취약점-데이터-갱신---vulndb)) |
| `--jsdb <jsrepository.json>` | 내장 데이터 대신 Retire.js 저장소 파일로 JavaScript 라이브러리를 대조 ([JavaScript 데이터 갱신](#javascript-데이터-갱신---jsdb)) |

`--skip:`은 `--skip:classdecompile,nio`처럼 쉼표로 묶을 수 있습니다. 등록되지 않은 옵션이나 `--skip:` 값은 오타일 수 있으므로 종료 코드 2로 끝납니다.

### 종료 코드

| 코드 | 의미 |
|---|---|
| 0 | 정상 종료 |
| 1 | 입력 파일 없음, WAR 파일 읽기 실패, `--baseline`, `--vulndb`, `--jsdb` 파일 없음 |
| 2 | 옵션 오류 (`-f` 누락, 옵션 값 누락, `-v` 범위 오류, 모르는 옵션이나 `--skip:` 값, `--baseline` 파일이 findings.csv가 아님, `--vulndb` 파일에 OSV 권고가 없음, `--jsdb` 파일이 Retire.js 저장소가 아님) |
| 3 | 보고서 생성 완료, 일부 분석 실패 |
| 4 | 결과 파일(로그, `summary.pdf`) 작성 실패 |

## 결과

실행한 위치의 `data/<밀리초 시각>_<이름>/` 폴더에 만들어집니다. `<이름>`은 입력 경로의 마지막 요소입니다(`shop/`, `./shop`, `/u01/apps/shop` 모두 `shop`).

| 파일 | 내용 |
|---|---|
| `summary.pdf` | 요약 보고서 (한글, 폰트 임베딩). 표지(앱 이름, 보고서 제목, 분석 일시와 데이터 기준일) 다음 [결론 페이지](#pdf-결론-페이지와-이슈-상세)에 결론 한 줄과 근거, 판정 범위, 숫자 네 개(이관 검토, 코드와 설정 보안 검토, 취약한 라이브러리, 분석 실패), 먼저 할 일, 먼저 열어볼 파일(상세 위치로 가는 링크). 다음 장에 판정, 분석 상태, 파일 유형별 분석 범위 표, 이어서 번호 붙은 절(절마다 새 페이지)과 이슈 상세(최대 300건). 이슈 상세는 이관 작업(`Issue Detail: Migration`)과 보안 항목(`Issue Detail: Security`)으로 나누고, 규칙마다 조치를 한 번 적은 뒤 위치(파일:줄)와 근거를 파일 순서로 나열합니다. 보안 상세의 취약한 라이브러리는 jar마다 한 행(라이브러리, 심각도별 CVE, 조치)으로 묶습니다(`findings.csv`에는 행마다 조치까지 있습니다) |
| `summary.log` | 요약 표 (텍스트) |
| `overview.log` | 확장자별 파일 수 등 구성 개요 |
| `webxml.log` | web.xml 요소별 내용 |
| `jsp.log`, `class.log` | JSP와 클래스에서 읽은 지시자, import, IP |
| `issue.log` | 이슈 전체 목록 (종류, 근거, 파일과 줄 번호, 조치 안내) |
| `libraries.csv` | `WEB-INF/lib`의 jar마다 식별한 Maven 좌표(그룹, 이름, 버전), 식별 방법, 심각도별 취약점 수, 권장 버전, 취약점 ID, 실제 공격이 확인된 CVE(`exploited_kev`), 지원 주기(`release_line`, 예: Spring Boot 2.2)와 지원 종료일(`end_of_life`, 끝났으면 `ended`). 다른 보안 도구에 넘길 라이브러리 목록으로도 씁니다. |
| `javascript.csv` | JavaScript 라이브러리가 있는 경우만. 파일마다 식별한 라이브러리와 버전, 식별 방법(`content`, `file name`, `path`, `hash`, 버전을 찾지 못하면 `file name, version unknown`), 심각도별 취약점 수, 권장 버전, 취약점 ID, 파일의 SHA-256 |
| `duplicate_classes.csv` | 같은 이름의 클래스가 두 곳 이상에 있는 경우만. 클래스 이름, 내용이 같은지(`same`, `different`), 있는 곳([클래스 충돌](#클래스-충돌)) |
| `bom.cdx.json` | CycloneDX 1.5 형식 SBOM([SBOM](#sbom)) |
| `access.csv` | 접근 제한과 세션 쿠키. 대상(URL, 컨테이너 인증, 역할 매핑, 세션 쿠키), 선언 내용, 근거 파일, 이관 후 확인할 항목([접근 제한과 세션](#접근-제한과-세션)) |
| `structure.csv` | 애플리케이션 구조. 패키지와 JSP 폴더마다 파일 수, 역할(Controller, Service 등), 이관 이슈 수, 보안 이슈 수, import하는 다른 패키지([애플리케이션 구조](#애플리케이션-구조)) |
| `findings.csv` | 이슈를 파일마다 한 행씩: 규칙 ID, 유형, 신뢰도, 앱 기준 상대 경로, 줄 번호, 줄 번호 기준(원본 또는 디컴파일), 근거, 권장 조치. UTF-8(BOM). 수정 전후 결과를 비교하거나 PDF에서 생략된 행을 볼 때 씁니다. |
| `weblogic.log` | weblogic.xml 분석 결과 (WebLogic인 경우) |
| `baseline.csv` | `--baseline`을 준 경우만. 항목마다 상태(resolved, remaining, new, unverified), 규칙 ID, 유형, 파일, 이번 줄 번호, 이전 줄 번호, 근거, 권장 조치 |

### PDF 결론 페이지와 이슈 상세

표지 다음 장인 결론 페이지("결론과 먼저 할 일")만 읽어도 권장 환경을 알고 먼저 열어볼 파일 하나를 고를 수 있게 구성합니다. 위에서 아래로 다음 순서입니다.

1. 결론 한 줄. 예: "Tomcat 9.0 배포를 막는 요소를 찾지 못했습니다". Tomcat이 아닌 판정은 주황색입니다(예: "WebLogic 전용 API를 써서 지금 코드로는 Tomcat에 배포할 수 없습니다").
2. 권장 서버와 최소 Java 버전, 각각의 근거(web.xml 버전, javax와 jakarta, 클래스와 라이브러리의 컴파일 버전 등), 배포를 막는 기능.
3. 판정 범위. 모두 분석했으면 분석한 클래스, JSP, 설정 파일 수를 적고, 생략하거나 실패한 파일이 있으면 "확인 필요"와 그 수를 주황색으로 적습니다. 판정은 문제를 찾지 못했다는 데 근거하므로, 분석하지 못한 파일이 있으면 그만큼 약해집니다.
4. 숫자 네 개: 이관 검토, 코드와 설정 보안 검토, 취약한 라이브러리(실제 공격 확인 수, 지원 종료 수), 분석 실패. 검토할 것이 있으면 주황 막대와 "검토 필요"를 글로도 적어 흑백 인쇄에서도 뜻이 남습니다.
5. `--baseline`을 준 경우 이전 결과와 비교(해소, 잔존, 신규, 미확인).
6. 먼저 할 일 3개. 같은 규칙은 한 작업으로 묶어 건수와 파일을 적습니다. 예: "자격증명 하드코딩 의심 5 건(파일 4 개), 요청값 출력 3 건(search.jsp)".
7. 먼저 열어볼 파일. 이관과 보안에서 검토 항목이 많이 모인 파일 3개씩(`--baseline`이면 2개씩)과 건수, 규칙별 내역, 상세 쪽 번호. 행을 누르면 이슈 상세에서 그 파일이 처음 나오는 곳으로 이동합니다.
8. 맨 아래에 분석 일시, appscan 버전, 취약점, KEV, 지원 종료 데이터의 기준일.

이슈 상세는 규칙마다 제목(예: "요청값 출력 3 건")과 조치를 한 번 적고, 그 아래 표에 위치(파일:줄)와 근거를 파일과 줄 순서로 나열합니다. 같은 파일의 두 번째 위치부터는 줄 번호(`:19`)만 적고, 표가 다음 페이지로 넘어가면 파일 경로를 다시 적습니다. http와 https처럼 유형이 나뉘어도 규칙이 같으면 한 묶음입니다. 보안 규칙은 근거(CWE, OWASP)를 조치 위에 따로 적습니다.

### 이전 결과와 비교

이관 작업을 하면서 앱을 다시 분석할 때 `--baseline`에 이전 실행의 `findings.csv`를 주면, 남은 작업이 어떻게 바뀌었는지 보여 줍니다.

```sh
java -jar appscan.jar -f shop.war --baseline data/1764600000000_shop/findings.csv
```

```text
Baseline : data/1764600000000_shop/findings.csv
  resolved 3, remaining 2, new 1, unverified 0
```

- 같은 항목은 규칙 ID, 앱 기준 상대 경로, 근거(공백을 하나로 정리)가 같은 것입니다. 줄 번호는 다른 코드를 고치기만 해도 바뀌므로 비교에 쓰지 않고, 이번과 이전의 위치를 보여 주는 데만 씁니다. 같은 파일에 같은 근거가 두 번 나오면 두 건으로 셉니다.
- `resolved`(해소): 이전에 있었고, 이번에 분석한 파일에서 사라진 항목입니다. 파일을 지운 경우도 해소입니다.
- `remaining`(잔존): 이전에도 이번에도 있는 항목입니다.
- `new`(신규): 이번에 새로 생긴 항목입니다.
- `unverified`(미확인): 이전에 있었지만 이번 실행이 그 파일을 분석하지 못해 해소 여부를 알 수 없는 항목입니다. `--skip:classdecompile`로 클래스를 건너뛰었거나 디컴파일에 실패한 클래스가 있으면 클래스 항목이, 읽지 못한 JSP나 설정 파일, 분석하지 못한 web.xml이나 weblogic.xml, `--skip:jspworking`으로 뺀 파일의 항목이 여기에 들어갑니다. 분석을 생략한 것이 해소로 보이지 않게 하기 위해서입니다.
- PDF 결론 페이지에 해소, 잔존, 신규, 미확인 수가 나오고, 신규가 있으면 "먼저 할 일" 맨 앞(실제 공격 확인 취약점 다음)에 규칙별로 들어갑니다. 미확인이 있으면 줄어든 건수를 해소로 읽지 말라는 안내가 붙습니다.
- 이슈 상세의 규칙 제목에 그 규칙의 이전 대비 수가, 표의 "이전 대비" 열에 행마다 신규나 잔존이 나옵니다(신규와 미확인은 주황색). 이번에 하나도 남지 않은 규칙은 절 끝 "이번 실행에서 사라진 규칙"에 나옵니다. 판정 페이지에는 규칙별 표가 있습니다.
- 비교는 종료 코드에 영향을 주지 않습니다.
- 근거 문장은 버전마다 달라질 수 있으므로 같은 버전의 appscan으로 만든 `findings.csv`와 비교하는 것이 정확합니다.

### 분석 상태

요약 표 마지막 줄의 `Analysis`는 `Complete`, `Partial (classes skipped)`, `Incomplete (n)` 중 하나입니다. `Incomplete`면 일부를 분석하지 못한 것이고, 그 이유가 표 아래 `[Incomplete]`로 나옵니다. PDF 결론 페이지에도 같은 내용이 들어갑니다. 요약 표의 `Java Class : Analyzed`, `Failed`, `Skipped`로 클래스 중 몇 개를 실제로 분석했는지 볼 수 있습니다.

- JSP나 설정 파일(`.properties`, `.xml`)을 읽지 못하면(권한 없음 등) 그 파일만 건너뛰고 나머지는 분석합니다. 경로와 사유를 `[Incomplete]`에 남기고 종료 코드 3으로 끝납니다. 요약 표의 `JSP : Failed`, `Configuration : Failed`에 개수가 나옵니다.
- PDF 결론 페이지 다음 장의 분석 범위 표에 JSP, 클래스, 설정 파일, jar별로(JavaScript 파일과 키 파일이 있으면 그 행도) 찾은 수, 분석한 수, 생략한 수, 실패한 수와 무엇을 보는지(jar는 이름, MANIFEST, pom.properties와 클래스 몇 개의 Java 버전까지)를 적습니다. 이슈가 0건일 때 실제로 몇 개 파일을 검사했는지 여기서 확인합니다.
- web.xml이나 weblogic.xml이 올바른 XML이 아니면 그 파일을 건너뛰고, 권장 서버를 `Undetermined`로 둡니다. weblogic.xml이면 Session Cluster도 `Unknown`입니다.
- 클래스 파일을 디컴파일하지 못하면 그 개수를 표시합니다. 그 클래스의 import와 IP는 집계에서 빠집니다.
- web.xml이 없는 경우(Servlet 3.0 이상에서는 정상일 수 있음)와 `--skip:classdecompile`로 디컴파일을 건너뛴 경우는 실패가 아니라 `[Note]`로 표시합니다. 건너뛴 경우 `Analysis`는 `Partial`입니다.
- 클래스를 건너뛰었거나 디컴파일하지 못한 클래스가 있으면, 보고서 문장은 "없다" 대신 "분석한 범위에서 발견되지 않았다"고 쓰고 빠진 클래스 수를 함께 적습니다.
- 하드코딩된 IP는 IP가 나온 파일 수(프로퍼티, JSP, 클래스별), 서로 다른 IP 수, 전체 출현 횟수를 따로 셉니다. 한 줄에 IP가 여러 개 있으면 모두 셉니다.

### 분석 항목

- **파일 구성**: 확장자별 파일 수, JSP와 클래스 수, 심볼릭 링크 수
- **현재 서버(AS-IS)**: 서버 전용 설정 파일로 정합니다. `WEB-INF/weblogic.xml`이 있으면 WebLogic, `ibm-web-bnd`나 `ibm-web-ext`(`.xmi`, `.xml`)가 있으면 WebSphere, 둘 다 없으면 `Unknown`. 권장 서버(TO-BE)는 이와 별개로 코드가 무엇에 기대는지로 정합니다([Tomcat 배포 가능 여부](#tomcat-배포-가능-여부))
- **web.xml**: Servlet 스펙 버전, 그리고 context-param, listener, taglib, servlet, servlet-mapping, filter, filter-mapping, ejb-local-ref, mime-mapping, persistence-context-ref, resource-env-ref, resource-ref의 개수와 내용
- **weblogic.xml**: session-descriptor, servlet-descriptor, jsp-descriptor, charset-params, context-root. 세션 저장소(`PersistentStoreType` 또는 `persistent-store-type`)가 `replicated_if_clustered`면 클러스터 세션 복제를 쓰는 것으로 봅니다. `<wls:context-root>`처럼 네임스페이스 접두사가 붙은 요소도 읽습니다.
- **JSP**: `<%@ page %>`의 `import`, `contentType`, `pageEncoding` 값, 하드코딩된 IP
- **클래스**: procyon으로 디컴파일한 뒤 import한 클래스와 IP를 JSP와 같은 방식으로 찾고, 이슈 규칙을 적용. 디렉터리와 war는 같은 설정으로 디컴파일하므로 같은 앱이면 같은 결과가 나옵니다. 내부 클래스는 바깥 클래스의 소스에 포함되므로 따로 세지 않습니다.
- **WebLogic이 미리 컴파일한 JSP**: `WEB-INF/classes/jsp_servlet` 아래 클래스는 JSP에서 생성된 WebLogic 전용 코드라서 Java Class 수에 넣지 않고 디컴파일하지도 않습니다. 요약 표의 `File Count : WebLogic precompiled JSP`에 개수가 나오고, 이슈 하나로 정리합니다. JSP 원본이 함께 있으면 지우면 되고, 원본 없이 이 클래스만 있으면 Tomcat에서 실행할 수 없으므로 권장 서버를 WebLogic으로 둡니다.
- **JavaScript**: 모든 `.js` 파일과 jar의 `META-INF/resources/` 아래 `.js`에서 라이브러리와 버전을 식별합니다([보안 점검](#보안-점검))
- **키 파일**: `.pem`, `.key`, `.jks`, `.p12` 같은 키 파일과 키 저장소에 개인키가 들었는지 봅니다([보안 점검](#보안-점검))
- **jar**: `WEB-INF/lib`의 jar마다 `MANIFEST.MF`의 `Specification-Title`, `Implementation-Title`, `Extension-Name` 순서로 설명을 읽습니다. Gauce, OZ Report, MiPlatform, ActiveMQ와 모니터링 에이전트 Scouter, Jennifer는 따로 표시합니다.
- **설정 파일**: 애플리케이션 안의 모든 `.properties`, `.xml`, `.yml`, `.yaml`, `.ini` 파일에서 IP와 이슈 규칙을 찾습니다. YAML은 들여쓰기로 된 키를 이어 붙여(`app:` 아래 `partner:` 아래 `url:`은 `app.partner.url`) 그 키를 읽는 코드를 찾는 데 씁니다.

#### 접근 제한과 세션

누가 어떤 URL을 부를 수 있는지와 세션 쿠키 보호 설정을 PDF의 `Access Control and Session` 절과 `access.csv`에 정리합니다. 행마다 설정 파일에서 읽은 사실과, 이관 후 확인할 검수 항목(예: "일반 사용자로 POST 요청 시 거부되는지 확인")을 함께 적습니다.

- **web.xml**: `security-constraint`(URL 패턴, HTTP 메서드, 필요 역할, HTTPS 요구), `login-config`(로그인 방식), `security-role`, `session-config`(세션 만료, `cookie-config`의 HttpOnly와 Secure, 추적 방식)
- **weblogic.xml**: `security-role-assignment`(역할과 사용자, 그룹 매핑), `session-descriptor`의 `cookie-http-only`, `cookie-secure`. Tomcat에서는 쓰이지 않으므로 옮길 곳을 안내합니다.
- **Spring Boot 설정**: `server.servlet.session.cookie.http-only`, `secure`(`application*.properties`, `.yml`). 내장 서버 설정이라 외부 Tomcat에 WAR로 배포하면 쓰이지 않는다고 안내합니다.
- **Spring Security XML**: `<intercept-url pattern access method>`, `<http pattern security="none">`(보안 필터를 거치지 않는 URL)
- **Spring Security Java 설정**: 디컴파일한 클래스의 `antMatchers`, `mvcMatchers`, `requestMatchers`, `regexMatchers`, `anyRequest()` 뒤의 `permitAll`, `authenticated`, `hasRole` 등. 코드에서 읽은 그대로이며 클래스와 줄을 근거로 적습니다.
- **메소드 보안**: `@PreAuthorize`, `@PostAuthorize`, `@Secured`, `@RolesAllowed`의 개수와 예시
- **Shiro INI**(`.ini`): `[urls]`의 규칙(`anon`, `authc`, `roles[...]`, `perms[...]`, `ssl`, `logout` 등)을 줄마다 한 행으로 적습니다. `[users]`에 비밀번호가 적힌 계정은 `SEC-CREDENTIAL`로, `rememberMeManager.cipherKey` 같은 암호화 키도 하드코딩된 비밀로 잡습니다.

Shiro와 Spring Security는 위에서부터 처음 맞는 규칙 하나만 적용하므로, 표는 파일과 줄 순서를 지키고 "순서도 그대로인지 확인"을 검수 항목에 넣습니다.

이슈로 올리는 것:

| 규칙 ID | 조건 | 조치 |
|---|---|---|
| `CONTAINER-AUTH` | `login-config`가 있거나 weblogic.xml에 역할 매핑이 있음 | Tomcat Realm(tomcat-users.xml, DataSourceRealm, JNDIRealm 등)에 같은 사용자와 역할을 구성하고 역할별 계정으로 로그인 확인 |
| `SEC-METHOD-GAP` | 역할이 필요한 제약이 `http-method`로 일부 메서드만 막음(예: GET만) | 나머지 메서드(POST, PUT, DELETE 등)가 제약 밖이므로 메서드 지정을 없애거나 막는 제약을 더하고, 일반 사용자로 그 메서드를 요청해 거부되는지 확인. 근거 CWE-650 |
| `SEC-SESSION-COOKIE` | 세션 쿠키의 HttpOnly나 Secure를 `false`로 끔 | 켜고 Set-Cookie로 확인. 근거 CWE-1004, CWE-614 |

- 로그인 방식 없이 역할만 있는 제약(Struts의 `*.jsp`에 아무도 갖지 않는 역할을 걸어 직접 접근을 막는 경우 등)은 이슈로 올리지 않고 용도를 확인하라고 적습니다.
- 위 어디에서도 접근 제한을 찾지 못하면 "찾지 못함"으로 적고, 공개된다는 뜻이 아니라 다른 보안 라이브러리, 필터, 앱 코드, 앞단 프록시에서 막는지 확인하라고 적습니다.
- HttpOnly, Secure 선언이 없으면 Tomcat 기본값(HttpOnly 켜짐, Secure는 HTTPS로 받은 요청일 때만)과, TLS를 프록시에서 끝낼 때 필요한 설정을 적습니다.
- XML은 DTD나 외부 엔티티를 받지 않고 읽습니다.

#### 애플리케이션 구조

디컴파일한 클래스와 JSP로 애플리케이션 자체의 구조를 정리해 PDF의 `Application Structure` 절과 `structure.csv`에 넣습니다. 이관 작업과 보안 이슈가 어느 패키지에 몰려 있는지 보는 용도입니다.

- IDE의 패키지 탐색기처럼 패키지(▣)와 클래스(○), JSP 폴더(▣)와 JSP 파일(◇)을 계층 트리로 보여 줍니다. 모든 패키지가 같은 접두사(`io.sarc.tour` 등)로 시작하면 그 접두사를 맨 위 노드로 둡니다.
- 패키지와 폴더 행에는 그 아래 전체의 파일 수, 이관 이슈 수, 보안 이슈 수(코드 규칙만, 라이브러리 제외)를, 클래스 행에는 역할과 그 클래스의 이슈 수를 적습니다. 이슈가 어느 클래스에 몰려 있는지 바로 보입니다.
- 클래스와 JSP가 300개를 넘으면 PDF에는 패키지와 폴더까지만 싣고, 전체는 `structure.csv`에 둡니다. `structure.csv`의 `uses` 열에 패키지마다 import하는 애플리케이션의 다른 패키지가 있습니다.
- 역할은 어노테이션과 클래스 이름으로 나눕니다. Controller(`@Controller`, `@RestController`, Struts Action), Servlet, Filter(필터, 리스너, 인터셉터), Service(`@Service`, `*Service`), Repository(`@Repository`, `@Mapper`, `*Dao`, `*Mapper`), Entity(`@Entity`), DTO(`*Dto`, `*VO`), Config(`@Configuration`, `@SpringBootApplication`), Component(`@Component`), 그 밖은 Other입니다.

#### 이슈 규칙

JSP, 클래스, 프로퍼티와 XML의 각 줄에서 아래 문자열을 찾고, 걸리면 파일과 줄 번호와 함께 `issue.log`에 남깁니다. 규칙은 서로 따로 검사하므로 한 줄이 여러 이슈에 걸릴 수 있습니다(예: JDBC 접속 문자열과 JNDI lookup이 같은 줄에 있는 경우). 클래스의 줄 번호는 디컴파일한 소스 기준입니다.

| 이슈 | 찾는 문자열 |
|---|---|
| Oracle JDBC, Oracle JDBC XA, Apache Derby 패키지 | `oracle.jdbc.driver`, `oracle.jdbc.xa.`, `org.apache.derby.jdbc.`을 값으로 쓰는 경우(드라이버 클래스 이름 등). import 줄은 import 집계에서 따로 셉니다. |
| JDBC 접속 문자열 (Oracle, SQL Server, DB2, MySQL, HSQLDB) | `jdbc:oracle:thin:`, `jdbc:sqlserver://`, `jdbc:db2://`, `jdbc:mysql://`, `jdbc:hsqldb:hsql://`. Java 문자열, 따옴표 없는 프로퍼티 값(`db.url=jdbc:mysql://...`), XML 속성 어디에 있든 찾습니다. |
| JNDI | `.lookup(`, `com.ibm.websphere.naming.`, 이름에 context, ctx, naming, jndi가 든 객체(또는 `new InitialContext()`)의 `.bind(`, `.rebind(`. jQuery의 `$(x).bind(`나 웹 프레임워크 세션의 `bind()`는 JNDI가 아니므로 제외 |
| JNI | `System.loadLibrary(`, `System.load(` |
| 외부 프로토콜 (http, https, ldap, 기타) | `http://host`처럼 네트워크 프로토콜(http, https, ldap, ftp, rmi, t3, iiop, amqp, mqtt, redis 등) 이름과 호스트가 함께 있는 주소. 제외: `"://"`만 있는 문자열, `file://`과 앱 내부 스킴(`classpath:`, `engine://` 등), 주석 줄, XML 네임스페이스(`xmlns`, `xmlns:x`), `schemaLocation`, DTD와 XSD 주소(`<!DOCTYPE` 다음 줄에 있어도), `www.` 주소 같은 흔한 경우, `META-INF/maven/`의 pom.xml. JSP와 HTML에서는 브라우저가 여는 주소(`href`, `src`, `action`, `onclick` 같은 이벤트 속성, taglib `uri`, `&lt;...&gt;`로 쓴 예시 마크업)도 서버가 부르는 것이 아니므로 제외합니다. JDBC 접속 문자열은 그 URL만 빼고 보므로, 같은 줄에 다른 URL이 있으면 그 URL은 따로 잡습니다. 설정 파일의 주소는 그 키를 읽는 코드(`@Value("${키}")`, `getProperty("키")`, `@ConfigurationProperties`)의 클래스, 줄, 메소드를 찾아 권장 조치에 적습니다. |
| 하드코딩된 파일 경로 | `"C:\`나 `"D:/` 같은 드라이브 경로, `/home`, `/usr`, `/var`, `/opt`, `/tmp`, `/data`, `/etc`, `/mnt`, `/export`, `/app`, `/apps`, `/nas`, `/log`, `/logs`, `/backup`, `/u01` 같은 서버 디렉터리로 시작하는 문자열. 그리고 `.`과 `:`이 없는 줄에서 `"/`로 시작하고 `/`가 둘 이상인 문자열. URL 매핑 어노테이션(`@GetMapping`, `@RequestMapping`, `@Path`, `@WebServlet` 등)의 줄과 `"/v1/..."`, `"/api/..."` 같은 API 경로는 파일 경로가 아니므로 제외 |
| EJB 문자열 (클래스만) | `EJB`가 들어간 줄 |
| WebLogic 전용 어노테이션 (클래스만) | `@WLServlet`, `@WLFilter`, `@WLInitParam` (각각 `@WebServlet`, `@WebFilter`, `@WebInitParam`으로 변경하도록 안내) |

파일 이름으로도 찾습니다.

| 파일 | 이슈 |
|---|---|
| `ejb-jar.xml` | EJB 사용 |
| `weblogic-ejb-jar.xml`, `weblogic-cmp-jar.xml`, `persistence-configuration.xml` | EJB 사용 (WebLogic) |
| `weblogic-webservices.xml` | 웹 서비스 사용 (WebLogic) |
| `ibm-web-bnd`, `ibm-web-ext` (`.xmi`, `.xml`) | WebSphere 사용 |
| `ibm-ejb-jar-bnd`, `ibm-ejb-jar-ext` | EJB 사용 (WebSphere) |
| `ibm-webservices-bnd`, `ibm-webservices-ext` | 웹 서비스 사용 (WebSphere) |
| `struts-config.xml` | Apache Struts 사용 |
| `weblogic.xml` | WebLogic 사용 |

JSP와 클래스가 서버 전용 패키지의 타입을 import하면 그 서버의 전용 타입 참조로 남깁니다. WebLogic은 `weblogic.`, JBoss는 `jboss.`(Weld, JBoss Logging, RESTEasy, Netty 3, Jandex처럼 `WEB-INF/lib`에 넣어 어느 서버에서나 쓰는 `org.jboss` 라이브러리는 제외), WebSphere는 `com.ibm.websphere.`, `com.ibm.ws.`, `com.ibm.wsspi.`, `com.ibm.ejs.`, `com.ibm.isclite.`입니다(IBM JDK의 `com.ibm.jvm`이나 DB2 드라이버의 `com.ibm.db2`는 해당하지 않습니다). web.xml의 `servlet-class`, `filter-class`, `listener-class`가 이 패키지의 클래스를 가리키는 경우도 같습니다. 앱은 import하지 않고 서버가 클래스를 제공하는 경우(WebLogic의 `HttpClusterServlet`, WebSphere의 서블릿과 필터)라서 import 규칙으로는 보이지 않기 때문입니다.

import한 클래스는 JMS, EJB, JSF, JTA, JPA, StAX, JAX-WS, JAX-RS, Apache CXF, WebSocket, JCE별로 개수를 세고, 폐기된 Oracle JDBC 패키지도 표시합니다.

실행 가능한 Spring Boot WAR의 맨 위에 있는 `org/springframework/boot/loader/` 클래스는 앱 코드가 아니라 Spring Boot가 넣은 실행 로더라서 이슈 규칙을 적용하지 않습니다.

이슈의 권장 조치는 유형마다 정해 둔 문장으로, 끝나면 무엇을 확인하면 되는지(예: JNDI lookup이면 "대상 WAS에 같은 이름으로 리소스를 등록하고 배포 후 조회 성공 확인")를 적습니다. `findings.csv`의 신뢰도는 실제 이관 작업일 가능성입니다. 문자열 `EJB`만 일치한 경우는 `low`로, 실제 lookup 호출이나 EJB 사용과 구분됩니다.

#### 클래스 충돌

어느 클래스가 로드되는지는 서버의 클래스 로더가 정합니다. Tomcat은 `WEB-INF/classes`를 `WEB-INF/lib`의 jar보다 먼저 읽고, jar끼리는 읽는 순서를 정해 두지 않습니다. WebLogic(`prefer-web-inf-classes`)이나 WebSphere(클래스 로더 순서 PARENT_LAST)에서 설정으로 맞춰 두었던 순서가 Tomcat에서는 달라질 수 있어서, 같은 이름의 클래스가 여러 곳에 있으면 이관 후 다른 클래스가 쓰일 수 있습니다.

- 입력(WAR나 디렉터리) 루트의 `WEB-INF/classes`와 `WEB-INF/lib`에 바로 들어 있는 jar의 클래스 이름을 모읍니다. `examples/WEB-INF/lib`처럼 다른 앱의 폴더는 이 앱의 클래스 경로가 아니므로 보지 않습니다. jar 안의 항목은 CRC와 크기로 비교하므로 jar를 다시 풀지 않습니다. `module-info`, `package-info`, `META-INF/versions/`의 클래스, `WEB-INF/lib` 밖의 jar(애플릿, 클라이언트 jar, `WEB-INF/eclipse/plugins` 같은 OSGi 번들)는 웹 앱이 로드하지 않으므로 뺍니다.
- 내용까지 같으면 어디서 로드되든 같으므로 `duplicate_classes.csv`에만 남깁니다.
- 내용이 다르면 놓인 곳의 조합마다 한 건으로 `CLASS-CONFLICT`(이관 항목)에 올립니다. 근거에 두 경로, 식별한 Maven 좌표, 클래스 수와 예시 이름을 적고, 같은 라이브러리의 두 버전이면 그렇다고 적습니다(예: `commons-logging` 1.2와 1.3.4).
- `commons-logging`과 그것을 대신하는 `jcl-over-slf4j`나 `spring-jcl`, `aopalliance`와 그 클래스를 담은 `spring-aop`, 같은 표준 API의 다른 배포판(`geronimo-*_spec`와 `jakarta.*-api`)처럼 알려진 조합은 어느 쪽을 빼면 되는지 권장 조치에 적습니다.

#### 접속 정보 마스킹

검출은 원문으로 하지만, `issue.log`, `findings.csv`, PDF, 디버그 출력에 쓰는 근거에서는 접속 정보를 `****`로 바꿉니다.

- 이름이 password, passwd, pass, pwd, pw, secret, token, api key, access key, private key, credential로 끝나는 설정의 값 (`db.password=...`, `password: ...`, `password="..."`, URL 쿼리와 JDBC 옵션의 `password=...`)
- `<password>...</password>`, `<property name="password" value="..."/>`
- URL의 사용자 정보 (`http://user:****@host`), Oracle thin URL의 비밀번호 (`jdbc:oracle:thin:scott/****@db`)
- `DriverManager.getConnection(url, "user", "...")`의 비밀번호 인자
- 형식이 알려진 토큰(AWS 액세스 키 ID, GitHub, GitLab, Slack, Google API, Stripe, npm, PyPI 토큰, Slack 웹훅 주소)은 앞 4자만 남기고 `****`로 바꿉니다(`AKIA****`). 어느 규칙의 근거에 들어가든 같습니다.

정해진 형태만 바꾸므로, 다른 이름의 변수에 든 비밀번호는 그대로 남을 수 있습니다. 보고서를 밖으로 보내기 전에 확인하십시오.

#### 보안 점검

보안 도구가 없는 환경에서도 이관하면서 같이 고칠 보안 문제를 찾도록, 라이브러리 취약점(jar와 JavaScript), 코드와 설정의 취약 패턴, 요청값의 흐름, 배포물에 남은 키를 봅니다. 결과는 PDF의 `Security` 절과 결론 페이지 요약, `findings.csv`의 `SEC-` 규칙, `libraries.csv`, `javascript.csv`에 나옵니다. `--baseline`으로 해소 여부도 다른 이슈처럼 추적됩니다. 보안 항목은 권장 서버 판정에는 영향을 주지 않습니다.

**라이브러리 취약점.** 공개 취약점 데이터(GitHub Advisory Database의 Maven 권고, OSV 형식)와 오프라인으로 대조합니다. 기본은 jar에 넣어 둔 데이터(이 버전은 2026-12-02 기준 7,151건)이고, `--vulndb`로 더 최신 데이터를 지정할 수 있습니다([취약점 데이터 갱신](#취약점-데이터-갱신---vulndb)). 네트워크에 접속하지 않으므로 폐쇄망에서도 됩니다.

- jar의 `META-INF/maven/.../pom.properties`에서 정확한 좌표를 읽습니다. 여러 라이브러리를 합친(shaded) jar는 들어 있는 것을 모두 봅니다.
- `pom.properties`가 없으면 파일 이름(`commons-collections-3.2.1.jar`, `name_1.2.3.jar`)으로, 이름에 버전이 없으면 MANIFEST의 버전으로 식별합니다. OSGi 번들 이름(`org.springframework.web-3.0.5.RELEASE.jar`는 `org.springframework:spring-web`)과 WebLogic이 다시 묶은 jar(`com.bea.core.apache.log4j_1.2.13.jar`는 `log4j:log4j`)도 알아봅니다. 이름만으로는 틀릴 수 있어서 데이터에 있는 이름으로만 정하고, 권장 조치에 "실제 라이브러리와 버전이 맞는지 먼저 확인"을 붙입니다. `libraries.csv`의 `note`에 식별하지 못한 이유(이름에 버전 없음, 이 이름의 권고 없음, 여러 그룹에 같은 이름)가 나옵니다. 취약점 데이터에 이름이 없어도, 이름이 정해진 계열(Spring 핵심 모듈, Spring Boot, Security, Data, Batch, Cloud 등, iBATIS, MyBatis-Spring, `tomcat-embed-*`)은 좌표를 정합니다.
- CRITICAL과 HIGH는 취약점마다 한 행, MODERATE와 LOW는 jar마다 한 행으로 묶습니다.
- 권장 버전은 수정 버전을 따라 올라가며 데이터 기준 알려진 취약점이 더 없는 가장 낮은 버전입니다. 수정 버전이 없는 취약점이 남으면 그렇다고 적습니다.
- 권장 조치에는 라이브러리 이름, 현재 버전, 권장 버전, 데이터 기준일을 함께 적습니다(예: "logback-core: 현재 1.2.3. 1.5.34 이상으로 올리고(취약점 데이터 2026-12-02 기준 알려진 취약점이 없는 가장 낮은 버전), ..."). 앞자리 버전이 바뀌면 API와 설정 변경을 확인하라고 덧붙입니다. 근거는 행마다 CVE 번호(없으면 GHSA ID)입니다.
- `Security` 절의 jar 수는 실제 jar 파일 수이고, 식별한 라이브러리 수는 따로 적습니다. 여러 라이브러리를 합친 jar는 하나의 jar에서 라이브러리가 여럿 나옵니다.
- Spring Boot를 쓰는 앱이면, 권장 버전은 그 라이브러리 하나만 본 최소 수정 버전이므로 jar를 하나씩 올리기보다 Spring Boot 버전을 올려 Boot가 관리하는 의존 버전을 함께 맞추는 방법을 먼저 검토하라고 안내합니다(PDF는 보안 상세 머리에 한 번, `findings.csv`는 행마다).
- PDF 결론 페이지, `Security` 절, 보안 이슈 상세에 데이터 출처(jar 내장 또는 `--vulndb` 경로)와 기준일을 적습니다. 기준일이 90일을 넘으면 `--vulndb`로 갱신하라는 안내가 붙습니다.
- **실제 공격 확인(KEV).** 미국 CISA가 실제 공격에 쓰인 것으로 확인한 취약점 목록(Known Exploited Vulnerabilities, 이 버전은 2026-11-30 기준 1,810건)에 있는 CVE는 권장 조치 앞에 "실제 공격에 쓰인 것이 확인된 취약점입니다(CISA KEV, 등록일). 가장 먼저 처리."를 붙이고, PDF 결론 페이지과 `Security` 표의 `KEV` 열에 표시합니다. 표는 KEV가 있는 라이브러리부터 보여 줍니다. 랜섬웨어에 쓰인 것으로 알려진 경우도 적습니다.
- **지원 종료(`SEC-EOL-LIB`).** Spring Boot, Spring Framework, Spring Security, Log4j, Hibernate ORM, Struts, Tomcat, Jetty, Camel, Quarkus는 [endoflife.date](https://endoflife.date)의 지원 주기와 대조해(이 버전은 2026-12-03 기준), 지원이 끝난 주기(예: Spring Boot 2.2, 2020-10-16 종료)를 제품과 주기마다 한 건으로 알립니다. 지금 알려진 취약점이 없어도 새 취약점의 수정 버전이 나오지 않기 때문입니다. 권장 조치에 지원 중인 가장 낮은 주기와 그 최신 버전을 적습니다. endoflife.date 목록의 가장 오래된 주기보다 오래된 버전(예: Spring 2.5)도 지원 종료로 봅니다. endoflife.date에 없지만 공식적으로 끝난 프로젝트(Apache iBATIS, Commons HttpClient 3, Codehaus XFire)는 appscan이 따로 근거와 대체 제품을 적어 알립니다.

##### 취약점 데이터 갱신 (`--vulndb`)

jar에 넣은 데이터는 그 버전을 만든 날 기준이라, 그 뒤에 공개된 취약점은 들어 있지 않습니다. 새 jar를 기다리지 않고 최신 데이터로 대조하려면 아래 두 파일을 받아 `--vulndb`로 지정합니다. 로그인이나 API 키는 필요 없습니다.

| 파일 | 받는 곳 | 내용 | 갱신 |
|---|---|---|---|
| `all.zip` (필수) | https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip | Java 라이브러리(Maven)의 공개 취약점 전체. [OSV](https://osv.dev)(OpenSSF)가 [GitHub Advisory Database](https://github.com/advisories)를 [OSV 형식](https://ossf.github.io/osv-schema/)으로 배포. 압축 약 10MB | 매일 |
| `known_exploited_vulnerabilities.json` (선택) | https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json | 미국 CISA가 실제 공격에 쓰인 것으로 확인한 취약점 목록(KEV). 약 2MB | 수시(주 몇 회) |

KEV 목록은 어떤 취약점을 먼저 고칠지 정하는 데 중요합니다. 실제 공격에 쓰인 취약점(예: Spring4Shell, Log4Shell)은 PDF 결론 페이지과 `Security` 표 맨 위에 "실제 공격 확인"으로 따로 나오기 때문에, `all.zip`을 갱신할 때 KEV 목록도 같이 받는 것을 권장합니다.

**1. 인터넷이 되는 PC에서 두 파일을 한 폴더에 받습니다.** KEV 파일은 이름을 바꾸지 않습니다. appscan은 `all.zip`과 같은 폴더에서 이 이름의 파일을 찾습니다.

```sh
mkdir vulndb
cd vulndb
curl -O https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip
curl -O https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
```

Windows PowerShell에서는 다음과 같이 받습니다. 브라우저로 두 주소를 열어 저장해도 됩니다.

```powershell
mkdir vulndb; cd vulndb
Invoke-WebRequest https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip -OutFile all.zip
Invoke-WebRequest https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json -OutFile known_exploited_vulnerabilities.json
```

**2. 폴더째 분석할 서버로 옮깁니다.** 압축을 풀 필요는 없습니다.

```text
/u01/appscan/
  appscan.jar
  vulndb/
    all.zip                                  <- --vulndb로 지정
    known_exploited_vulnerabilities.json     <- 같은 폴더에 있으면 자동으로 함께 읽음
```

**3. `--vulndb`에 `all.zip`을 지정해 실행합니다.**

```sh
cd /u01/appscan
java -jar appscan.jar -f /u01/apps/shop.war --vulndb vulndb/all.zip
```

**4. 어떤 데이터를 썼는지 확인합니다.** 실행 로그 앞부분에 두 줄이 나옵니다.

```text
[...] vulnerability data : OSV Maven advisories (GitHub Advisory Database, CC-BY 4.0) snapshot 2026-12-02, 7151 advisories, 13241 rows, from vulndb/all.zip
[...] exploited (KEV)    : CISA Known Exploited Vulnerabilities catalog 2026.11.30 (released 2026-11-30), 1810 CVEs, from vulndb/known_exploited_vulnerabilities.json
```

- `exploited (KEV)` 줄 끝이 `from appscan.jar 내장`이면 KEV 파일을 찾지 못한 것입니다. 파일 이름과 위치(`all.zip`과 같은 폴더)를 확인합니다.
- PDF의 `Security` 절에도 두 데이터의 기준일과 경로가 나옵니다. `libraries.csv`의 `exploited_kev` 열에 실제 공격이 확인된 CVE가 나옵니다.

**참고**

- 압축을 푼 `.json` 파일들이 든 폴더를 줘도 됩니다(`--vulndb vulndb/osv-maven/`). 하위 폴더까지 읽고, KEV 파일은 그 폴더에서 찾습니다.
- `all.zip`의 기준일은 권고들의 최종 수정일(`modified`) 중 가장 최근 날짜, KEV의 기준일은 CISA가 목록을 낸 날짜(`dateReleased`)입니다.
- OSV 형식의 범위 표현(ECOSYSTEM과 SEMVER 범위, `fixed`, `last_affected`, 범위 없이 버전 목록만 있는 권고)을 모두 읽고, 철회된 권고(`withdrawn`)와 Maven이 아닌 패키지는 뺍니다. GitHub의 심각도(`database_specific.severity`)가 없는 권고(전체의 0.1% 미만)는 내장 데이터와 같이 뺍니다.
- 같은 `all.zip`이면 내장 데이터와 같은 결과가 나옵니다. JSON을 읽는 시간만큼(약 10초) 실행이 길어집니다.
- `--vulndb` 파일이 없으면 종료 코드 1, OSV 권고가 하나도 없는 파일이면 종료 코드 2로 끝납니다. KEV 파일을 읽지 못하면 실행은 계속하고 jar에 넣은 KEV 목록을 쓰며, 그 사실을 분석 상태의 `[Note]`에 남깁니다.
- 지원 종료 정보(endoflife.date)는 jar에 넣은 것을 씁니다.
- 데이터의 라이선스는 OSV(GitHub Advisory Database)가 CC-BY 4.0, KEV가 CC0 1.0입니다. 보고서에 출처를 적습니다.

**JavaScript 라이브러리 취약점(`SEC-VULN-JS`).** 서버의 jar와 따로, 브라우저에서 실행되는 JavaScript 라이브러리도 봅니다. `package.json`이 없는 레거시 웹 앱처럼 파일을 복사해 둔 경우가 대상입니다.

- WAR 안의 `.js` 파일과, jar가 브라우저에 내주는 `META-INF/resources/` 아래의 `.js`(WebJars)를 읽습니다.
- [Retire.js](https://github.com/RetireJS/retire.js)의 저장소 데이터(78개 라이브러리, 이 버전은 2026-12-04 기준)로 식별하고 대조합니다. 식별은 데이터에 적힌 방법대로 파일 해시(SHA-1), 파일 내용(머리 주석이나 코드의 버전 문자열), 파일 이름, 경로 순서로 합니다. 이름을 바꾼 파일(`lib.js`)도 내용으로 찾고, 여러 라이브러리를 합친 번들에서도 버전 문자열이 남아 있으면 찾습니다. 근거에 어떤 방법으로 식별했는지 적고, 파일 이름이나 경로로만 식별했으면 실제 버전을 먼저 확인하라고 덧붙입니다.
- 라이브러리 이름의 파일(`bootstrap.min.js`)인데 버전을 찾지 못하면 `javascript.csv`에 `file name, version unknown`으로만 남기고 대조하지 않습니다.
- 파일과 라이브러리마다 한 건으로, 심각도별 수와 CVE(없으면 GHSA ID나 요약), 알려진 취약점이 없는 가장 낮은 버전을 권장 조치에 적습니다. 지원이 끝난 버전(jQuery 1.x, 2.x, Bootstrap 3 이하 등)은 Retire.js가 권고로 올려 두었으므로 함께 나옵니다.
- 패턴 하나가 파일 하나에 0.5초 넘게 걸리면 그 방법만 건너뛰어 큰 번들 파일 때문에 실행이 멈추지 않게 합니다.
- 8MB를 넘는 파일은 읽지 않고 분석 범위 표의 JavaScript 행에 "생략"으로 셉니다. 분석 상태의 `[Note]`에 경로를 남기고, `--baseline`으로 비교하면 그 파일에 있던 이전 항목은 해소가 아니라 미확인으로 나옵니다. 읽지 못한 파일은 실패로 세고 종료 코드 3입니다.

**배포물에 남은 개인키와 토큰(`SEC-PRIVATE-KEY`).** 근거: CWE-321, CWE-798, A02, A07.

- 키 파일(`.pem`, `.key`, `.p8`, `.ppk`, `.asc`, `id_rsa` 등)은 개인키(`-----BEGIN ... PRIVATE KEY-----`, PuTTY 키)가 들었을 때만 알립니다. 인증서만 든 파일은 공개 정보라서 알리지 않습니다.
- Java 키 저장소(JKS, JCEKS)는 암호 없이 읽을 수 있는 구조(항목 종류와 별칭)만 읽어, 개인키나 비밀 키가 있을 때만 알립니다. 신뢰 인증서만 든 트러스트 스토어는 알리지 않습니다. PKCS#12(`.p12`, `.pfx`)는 내용이 암호화되어 있어 개인키를 담을 수 있는 형식이라는 것만 알립니다.
- 코드와 설정 파일의 줄에서 개인키 블록과 형식이 알려진 토큰(위 마스킹 목록)을 찾습니다. 주석 줄도 봅니다. 근거에는 종류와 설정 이름(`aws.access.key`)만 적고 값은 적지 않습니다. 같은 줄은 `SEC-CREDENTIAL`로 다시 알리지 않습니다.
- 토큰이 지금도 유효한지는 네트워크 없이 확인할 수 없으므로 확인하지 않습니다. 권장 조치는 운영에서 쓰는지 확인하고, 쓰면 새로 발급하고 기존 것은 폐기한 뒤 WAR에서 빼는 순서입니다.

**요청값의 흐름(`SEC-SQL-FLOW`, `SEC-XSS-FLOW`).** 요청값이 한 메서드(JSP는 파일 하나) 안에서 SQL 실행이나 응답 출력까지 가는지 따라갑니다. 근거에 읽은 곳, 조합한 곳, 쓴 곳을 줄 번호와 함께 적습니다(예: "16행 [String id = req.getParameter("id");] → 17행 [String sql = "SELECT ... '" + id + "'";] → 19행 [st.executeQuery(sql);]"). 클래스는 디컴파일한 소스의 줄 번호이고 근거에 그렇다고 적습니다.

- 읽는 곳: `getParameter`, `getParameterValues`, `getHeader`, `getQueryString`, `getCookies`, `getPathInfo`, `getRequestURI`, `getRequestURL`
- 따라가는 것: 대입, 문자열 이어 붙이기, `StringBuilder.append`, `+=`, 배열의 for-each, 값을 그대로 돌려주는 문자열 메서드(`trim`, `substring`, `toLowerCase` 등). 다른 메서드에 인자로 넘긴 값(`map.get(id)`, `equals(...)`)은 그 메서드의 결과가 요청값이 아니므로 거기서 멈춥니다.
- 끊는 것: 숫자 변환(`Integer.parseInt`, `Integer.valueOf`, `new BigDecimal` 등)의 인자는 둘 다, HTML 인코딩(`escapeHtml`, `escapeXml`, `Encode.forHtml` 등)의 인자는 출력만. 그 호출의 인자에만 해당하므로 `q + Integer.parseInt(p)`에서 `q`는 그대로 따라갑니다.
- SQL 실행: `executeQuery`, `executeUpdate`, `prepareStatement`, `addBatch`, `createQuery`, `createNativeQuery`, `queryForList` 같은 메서드의 첫 인자(SQL 문장)에 요청값이 들어간 경우. `?` 매개변수로 넘기고 `setString`으로 값을 준 경우는 해당하지 않습니다. 다른 용도로도 쓰는 이름(`execute`, `query`, `update`)은 그 값이 SQL 문장 문자열을 거쳤을 때만 봅니다.
- 응답 출력: `out.print`, `response.getWriter()`(와 그것을 담은 변수)의 `print`, `write`, JSP의 `<%= 변수 %>`. 커스텀 태그 속성 안의 `<%= %>`, `System.out`은 출력이 아닙니다. 요청값을 변수 없이 바로 출력하는 줄은 `SEC-XSS`가 이미 잡으므로 다시 알리지 않습니다.
- 메서드 사이(다른 메서드로 넘긴 값, 필드에 담은 값)는 따라가지 않습니다. 나오지 않았다고 안전하다는 뜻은 아닙니다.

**코드와 설정의 취약 패턴.** 한 줄만 보고 판단할 수 있는 것으로 좁혀 오탐을 줄였습니다. 요청 값이 그 줄까지 실제로 오는지는 추적하지 않으므로 확정된 취약점이 아니라 검토할 위치입니다. CVE는 특정 제품의 취약점에 붙는 번호라서 이런 코드 패턴에는 없고, 대신 권장 조치 앞에 근거로 CWE(취약점 유형 분류)와 OWASP Top 10 항목을 적습니다.

| 규칙 ID | 근거 | 찾는 것 |
|---|---|---|
| `SEC-CREDENTIAL` | CWE-798, A07 | 하드코딩된 비밀번호, 토큰, 키(마스킹과 같은 기준). 코드에서는 문자열 값만 봅니다(`password = request.getParameter(...)`는 제외). `${...}`, `ENC(...)` 같은 자리표시자, 공백이나 `\u` 이스케이프가 든 화면 문구, 다국어 메시지 파일(`_ko`, `_ja` 같은 로캘 접미사나 이름에 resources, messages, labels가 든 `.properties`, Eclipse `plugin.properties`), 따옴표 없는 값 뒤에 단어가 이어지는 화면 문구(`confirmPassword=Confirm password`), `:`로 이은 설정 이름(`x.passwordVal:passwordVal:no`)은 제외. `이름: 값` 형식은 이름이 줄 맨 앞에 오는 YAML 줄이거나 값이 따옴표로 묶였을 때만 봅니다 |
| `SEC-SQL-CONCAT` | CWE-89, A03 | SQL 문자열에 변수를 이어 붙인 줄 (`"SELECT ... WHERE id = '" + id`). `?`를 쓰는 SQL은 해당하지 않습니다 |
| `SEC-XSS` | CWE-79, A03 | JSP가 요청 값을 이스케이프 없이 출력하는 줄 (`<%= request.getParameter(...) %>`, `out.print(request.getParameter(...))`, 템플릿과 HTML 속성의 `${param.x}`). `<c:out>`, `<c:if test="${param.x}">`처럼 커스텀 태그 속성에 쓴 EL, `fn:escapeXml`, `${param.x == 'a' ? 'checked' : ''}`처럼 요청 값을 비교만 하고 출력하지 않는 EL은 제외 |
| `SEC-DESERIALIZATION` | CWE-502, A08 | `new ObjectInputStream(`, `new XMLDecoder(`, XStream `fromXML(` |
| `SEC-COMMAND` | CWE-78, A03 | `Runtime.getRuntime().exec(`, `new ProcessBuilder(` |
| `SEC-WEAK-CRYPTO` | CWE-327, CWE-328, A02 | MD5, SHA-1 해시, DES, 3DES, RC2, RC4, Blowfish, ECB 모드, 모드 없는 `"AES"` |
| `SEC-TLS-VERIFY` | CWE-295, A07 | `ALLOW_ALL_HOSTNAME_VERIFIER`, `NoopHostnameVerifier`, `TrustAllStrategy`, `TrustSelfSignedStrategy` |
| `SEC-DIR-LISTING` | CWE-548, A05 | weblogic.xml `index-directory-enabled` true, WebSphere `enable-directory-browsing`, `directoryBrowsingEnabled` true |

주석 줄은 보지 않습니다(개인키와 토큰은 주석에서도 찾습니다). 메서드를 넘나드는 데이터 흐름, 인증과 권한 설정 점검, 서버 설정 점검은 하지 않습니다.

##### JavaScript 데이터 갱신 (`--jsdb`)

jar에 넣은 Retire.js 데이터도 그 버전을 만든 날 기준입니다. 최신 데이터로 대조하려면 인터넷이 되는 PC에서 Retire.js 저장소 파일 하나를 받아 옮긴 뒤 `--jsdb`로 지정합니다.

```sh
curl -O https://raw.githubusercontent.com/RetireJS/retire.js/master/repository/jsrepository.json
java -jar appscan.jar -f /u01/apps/shop.war --jsdb jsrepository.json
```

- 실행 로그 앞부분의 `javascript data` 줄과 PDF 분석 범위 표의 JavaScript 행에 데이터와 기준일이 나옵니다. 받은 파일의 기준일은 파일의 수정 시각입니다.
- 파일이 없으면 종료 코드 1, Retire.js 저장소 형식이 아니면 종료 코드 2로 끝납니다. 취약점 목록(`vulnerabilities`)과 Java로 쓸 수 있는 식별 규칙(`extractors`)을 가진 라이브러리 항목이 하나도 없으면 형식이 아닌 것으로 봅니다.
- 데이터의 라이선스는 Apache License 2.0입니다.

#### SBOM

`bom.cdx.json`은 이 앱의 라이브러리 목록을 [CycloneDX](https://cyclonedx.org) 1.5 JSON으로 적은 것입니다. 로컬 파일만으로 만들고 취약점 데이터를 갱신하는 일과는 따로입니다.

- `WEB-INF/lib`의 jar마다 하나씩 넣습니다. Maven 좌표를 식별했으면 group, name, version과 패키지 URL(`pkg:maven/...`)을, 식별하지 못한 사내 jar는 파일 이름을 넣습니다. 모든 jar에 SHA-1과 SHA-256, WAR 안의 경로(`appscan:path`), 식별 방법, 컴파일 Java 버전, 지원 주기를 넣습니다. 같은 이름의 jar가 다음 납품본에서 바뀌었는지 해시로 확인할 수 있습니다.
- 구성요소는 파일마다 하나이고 해시는 그 파일의 것입니다. 여러 라이브러리를 합친 jar(`pom.properties`가 여럿인 shaded jar)는 jar 자체를 구성요소로 넣어 해시를 한 번 적고, 안에서 식별한 Maven 좌표는 해시 없이 그 아래 구성요소(`components`)로 넣습니다. jar의 해시는 그 안의 어느 라이브러리의 공개 체크섬과도 다르기 때문입니다. `dependencies`에 jar와 안의 라이브러리 관계를 적습니다.
- JavaScript 라이브러리도 파일마다 넣습니다(`appscan:language`가 `JavaScript`). 여러 라이브러리가 든 번들 파일도 jar와 같은 방식입니다.
- jar에서 찾은 취약점은 `vulnerabilities`에 CVE(없으면 GHSA ID), 심각도, 수정 버전, 실제 공격 확인 여부, 데이터 기준일과 함께 넣습니다.

#### Tomcat 배포 가능 여부

보고서는 권장 서버를 "Apache Tomcat", "Java EE Compliant", "WebLogic", "WebSphere", "JBoss" 중 하나로 정합니다. 현재 서버(AS-IS)는 설정 파일로 정하지만, 권장 서버는 코드가 실제로 쓰는 서버 전용 API와 Java EE 기능으로 정합니다. 그래서 weblogic.xml만 있고 WebLogic API를 쓰지 않는 앱은 현재 서버가 WebLogic이어도 권장 서버가 Tomcat일 수 있고, 이때 weblogic.xml의 설정은 이슈로 남아 옮길 작업이 됩니다. web.xml이나 weblogic.xml을 분석하지 못했으면 판정하지 않고 "Undetermined"로 둡니다. Tomcat으로 판정될 상황인데 클래스를 건너뛰었거나 디컴파일하지 못한 클래스가 있으면 "Review Needed"로 둡니다. Tomcat 판정은 Java EE 사용 흔적이 없다는 데 근거하므로, 클래스가 빠지면 그 근거가 성립하지 않기 때문입니다.

1. WebLogic 전용 타입을 import하거나 WebLogic 전용 어노테이션을 쓰거나, JSP가 원본 없이 WebLogic이 컴파일한 클래스로만 있으면 "WebLogic". 코드를 고치기 전에는 다른 서버에서 실행되지 않기 때문입니다. WebSphere 전용 타입이면 "WebSphere", JBoss 전용 타입이면 "JBoss"
2. WebLogic이고 세션 저장소가 `replicated_if_clustered`면 Tomcat 불가(세션 클러스터 필요)
3. web.xml에 `ejb-local-ref`가 있거나 EJB API를 import하면 Tomcat 불가(Tomcat에는 EJB 컨테이너가 없음)
4. JPA, JAX-RS, JAX-WS, JTA, JMS API를 import하면, 그 구현체가 `WEB-INF/lib`에 없을 때만 Tomcat 불가. 구현체를 앱에 넣어 두었으면 Tomcat에서도 동작하므로 막지 않습니다. 보는 구현체: JPA는 Hibernate, EclipseLink, OpenJPA, DataNucleus, JAX-RS는 Jersey, RESTEasy, CXF, Wink, JAX-WS는 CXF, Metro, Axis2, JTA는 Atomikos, Narayana, Bitronix, JOTM, Spring 트랜잭션(`spring-tx`), JMS는 ActiveMQ, Artemis, IBM MQ, TIBCO, Qpid 클라이언트
5. 그 외에는 Tomcat 가능. "분석한 범위에서 배포를 막는 요소를 찾지 못했다"고 적고, 코드 수정이 필요하거나 식별하지 못한 요소 때문에 안 될 수도 있다는 문구가 붙습니다.

Java EE API는 `javax.*`와 `jakarta.*`(Jakarta EE 9 이후)를 같은 기능으로 봅니다. 어느 쪽을 쓰는지로 대상 Tomcat 버전도 정합니다.

- `javax.*`를 쓰면 Tomcat 9.0, `jakarta.*`를 쓰면 Tomcat 10.1 이상, web.xml이 Servlet 6.1이면 Tomcat 11.0입니다. 둘을 함께 쓰면 "혼용"으로 표시하고 한쪽으로 통일하라고 안내합니다. import가 없으면 web.xml 버전과 Spring Boot(2는 javax, 3은 jakarta), Spring Framework(5는 javax, 6은 jakarta) 버전을 봅니다. `javax`에서 10.1 이상으로 가려면 코드를 `jakarta`로 바꾸거나 Apache Tomcat Migration Tool for Jakarta EE로 변환해야 합니다.
- 최소 Java 버전은 앱 클래스 파일과 `WEB-INF/lib`의 jar(jar마다 클래스 몇 개를 읽음. `module-info.class`와 `META-INF/versions/`는 제외) 중 가장 높은 버전으로 정하고, 프레임워크(Spring Boot 3, Spring 6은 Java 17, Spring 4는 6, Spring 3은 5)나 Tomcat(9.0은 Java 8, 10.1은 11, 11.0은 17)의 요구가 더 높으면 그쪽을 따릅니다. 근거에 어느 클래스나 jar 때문인지 적습니다.
- PDF 결론 페이지의 결론 아래에 대상 Tomcat 버전, 최소 Java 버전, 각각의 근거, 배포를 막는 기능(주황색), 구현체 때문에 괜찮은 기능을 적습니다. `summary.log`에는 `TO-BE Tomcat Version`과 `Minimum Java`가 나옵니다.

참고용이며, 이슈 목록은 사람이 직접 확인해야 합니다.

## 제한 사항

- 코드를 파싱하지 않고 줄 단위 문자열로 찾기 때문에 오탐과 미탐이 있을 수 있습니다. 이슈 목록은 검토할 위치를 찾는 용도로 사용합니다.
- 현재 서버(AS-IS)는 설정 파일로 WebLogic과 WebSphere만 구분합니다. JEUS, JBoss 등은 `Unknown`입니다(JBoss는 전용 타입을 쓰면 권장 서버에서는 구분합니다). WebSphere는 weblogic.xml처럼 설정 내용까지 분석하지 않고, 파일이 있다는 것만 이슈로 남깁니다.
- `WEB-INF/lib`의 jar 안에 든 클래스는 디컴파일하지 않고 jar 목록, MANIFEST, `pom.properties`, 클래스 이름(충돌 확인용)만 봅니다. 라이브러리 취약점은 버전으로만 판단하므로 그 취약한 기능을 실제로 쓰는지는 알 수 없습니다.
- 보안 점검은 정해진 패턴과 공개된 취약점만 찾습니다. 아무것도 나오지 않았다고 안전하다는 뜻은 아닙니다. 사내 라이브러리처럼 식별하지 못한 jar는 대조하지 않습니다.
- SIP Servlet(`javax.servlet.sip`, `sip.xml`)은 따로 보지 않습니다. SIP 애플리케이션은 Tomcat에서 실행되지 않지만 판정에 반영되지 않습니다.
- 확인은 직접 만든 테스트 입력, GitHub에 공개된 WebLogic 예제 앱(oracle/weblogic-kubernetes-operator, oracle/docker-images, jeffreyawest/WInS_Demos, atricore/josso1의 예제), WebLogic 8.1, 9.2, 10.3.6 설치본에 들어 있는 예제(MedRec, examples, SIP 예제 등 웹 앱 123개), WebSphere 8.5.5, 9.0.5 설치본의 시스템 앱과 설치용 앱(관리 콘솔, DefaultApplication, UDDI 등 웹 모듈 78개)으로 했습니다. 실제 운영 중인 애플리케이션으로는 확인하지 않았습니다.

## 변경 이력

버전별 변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다.

## 관련 문서

- [배포 파일](https://github.com/sarcio/appscan): `appscan.jar`
- [소스 저장소](https://github.com/sarcio/appscan-src)
- [릴리스 노트](RELEASE_NOTES.md)
- [Apache License 2.0](LICENSE)
- [라이브러리와 폰트 라이선스](THIRD_PARTY_NOTICES.md)
