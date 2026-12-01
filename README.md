# appscan

Java 웹 애플리케이션 이식성 분석기 (v0.6.0)

## 받아서 쓰기

이 저장소에서 `appscan.jar`와 `lib/` 폴더를 같은 위치로 받으면 됩니다. `appscan.jar`가 `lib/`의 jar를 함께 읽으므로 두 개를 따로 옮기면 실행되지 않습니다.

```
appscan.jar
lib/
```

최신 버전은 v0.6.0이며, 버전별 파일은 같은 이름의 태그에서 받을 수 있습니다.

## 라이선스

appscan은 [Apache License 2.0](LICENSE)입니다. 사용하는 라이브러리와 폰트의 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.

## 무엇을 하는 도구인가

운영 중인 Java 웹 애플리케이션을 다른 WAS로 옮기기 전에, 옮길 수 있는지와 무엇을 고쳐야 하는지를 미리 파악하는 도구입니다. 주 용도는 WebLogic 같은 상용 WAS에서 Apache Tomcat으로 옮기는 사전 점검입니다.

war 파일(또는 압축을 푼 디렉터리)을 주면 안에 있는 web.xml, weblogic.xml, JSP, 클래스, jar, 프로퍼티 파일을 읽어서 다음 질문에 답하는 보고서를 만듭니다.

- 지금 어떤 WAS용으로 만들어진 애플리케이션인가
- Tomcat에 그대로 올릴 수 있는가, 아니면 Java EE 호환 서버(EJB, JMS 등을 제공하는 서버)가 필요한가
- 코드나 설정에 IP 주소, 서버 경로, DB 접속 문자열, JNDI 호출처럼 서버가 바뀌면 깨지는 값이 박혀 있는가
- 세션 클러스터를 쓰고 있는가
- 어떤 서드파티 라이브러리와 모니터링 에이전트가 들어 있는가

소스를 열어보지 않고 파일 내용을 문자열 패턴으로 검사하므로 빠르지만, 아래 "한계"를 꼭 읽어야 합니다.

## 분석 항목

### 1. 파일 구성
확장자별 파일 수(Java, 이미지, XML, jar 등), JSP와 클래스 파일 수, 심볼릭 링크 파일 수를 셉니다.

### 2. 애플리케이션 서버 종류
`WEB-INF/weblogic.xml`이 있으면 WebLogic으로 판단하고, 없으면 `Unknown`입니다. 이외 서버 종류는 구분하지 않습니다.

### 3. web.xml
Servlet 스펙 버전(`version="2.5"`나 DTD 이름에서 읽음)과 아래 요소의 개수와 내용을 읽습니다.

context-param, listener, taglib, servlet(`servlet-class`, `load-on-startup`, init-param), servlet-mapping, filter, filter-mapping, ejb-local-ref, mime-mapping, persistence-context-ref, resource-env-ref, resource-ref

### 4. weblogic.xml (WebLogic인 경우)
session-descriptor, servlet-descriptor, jsp-descriptor, charset-params의 파라미터와 `context-root`를 읽고, 세션 저장소 종류(`PersistentStoreType`)가 `replicated_if_clustered`이면 WebLogic 클러스터(세션 복제)를 쓰는 것으로 판단합니다.

### 5. JSP
`<%@ page %>` 지시자의 `import`, `contentType`, `pageEncoding` 값을 모아 종류별 개수로 보여 주고, 소스에 박힌 IP 주소를 찾습니다.

### 6. 클래스 파일
`.class`를 procyon으로 디컴파일해서 Java 소스 형태로 만든 뒤, JSP와 같은 방식으로 `import`한 클래스와 IP 주소를 찾고 아래 이슈 규칙을 적용합니다. 디컴파일은 `--skip:classdecompile`로 끌 수 있고, 끄면 클래스 쪽 결과는 비어 있습니다.

### 7. jar 라이브러리
`WEB-INF/lib`의 jar마다 `MANIFEST.MF`에서 `Specification-Title`, `Implementation-Title`, `Extension-Name` 순서로 설명을 읽습니다. 이름으로 알아볼 수 있는 제품은 따로 표시합니다.

| 구분 | 인식하는 것 |
|---|---|
| 서드파티 | Gauce, OZ Report, MiPlatform, ActiveMQ |
| 모니터링 에이전트 | Scouter, Jennifer |

### 8. 프로퍼티와 XML 설정 파일
애플리케이션 안의 모든 `.properties`와 `.xml` 파일을 줄 단위로 읽어 IP 주소와 아래 이슈 규칙을 적용합니다.

## 이슈 규칙

JSP, 클래스, 프로퍼티 파일의 각 줄에 아래 규칙을 적용하고, 걸린 줄은 `issue.log`에 이슈 종류, 내용, 파일, 조치 안내로 남습니다.

| 이슈 | 찾는 문자열 |
|---|---|
| Database: Oracle JDBC, Oracle JDBC XA, Apache Derby 패키지 | `"oracle.jdbc.driver`, `"oracle.jdbc.xa.`, `"org.apache.derby.jdbc.` |
| JDBC 접속 문자열 (Oracle, SQL Server, DB2, MySQL, HSQLDB) | `jdbc:oracle:thin:@`, `jdbc:sqlserver://`, `jdbc:db2://`, `jdbc:mysql://`, `jdbc:hsqldb:hsql://` |
| JNDI | `.lookup(`, `.bind(`, `.rebind(`, WebSphere 네이밍 패키지 `com.ibm.websphere.naming.` |
| JNI | `System.loadLibrary(`, `System.load(` |
| 외부 프로토콜 사용 (http, https, ldap, 기타) | `://` (XML 네임스페이스, 스키마 주소, `www.` 주소 같은 흔한 경우는 제외) |
| 하드코딩된 파일 경로 | `"C:`, `"D:`로 시작하는 문자열, 또는 `"/`로 시작하고 `/`가 둘 이상인 문자열 |
| 클래스 파일만: EJB 문자열 | `EJB`가 들어간 줄 |
| 클래스 파일만: WebLogic 전용 어노테이션 | `@WLServlet`, `@WLFilter`, `@WLInitParam` (각각 `@WebServlet`, `@WebFilter`, `@WebInitParam`으로 바꾸라고 안내) |

파일 이름으로도 이슈를 찾습니다.

| 파일 | 이슈 |
|---|---|
| `ejb-jar.xml` | Java EE, EJB 사용 |
| `weblogic-ejb-jar.xml`, `weblogic-cmp-jar.xml`, `persistence-configuration.xml` | Java EE, EJB 사용 (WebLogic) |
| `weblogic-webservices.xml` | Java EE, 웹 서비스 사용 (WebLogic) |
| `struts-config.xml` | Apache Struts 사용 |
| `weblogic.xml` | WebLogic 사용 |

`import`한 클래스는 Tomcat이 기본 제공하지 않는 Java EE 기능별로 개수를 셉니다: JMS, EJB, JSF, JTA, JPA, StAX, JAX-WS(웹 서비스), JAX-RS(RESTful), Apache CXF, WebSocket, JCE, 그리고 폐기된 Oracle JDBC 패키지.

## Tomcat 배포 가능 여부 판정

보고서는 다음 순서로 "Apache Tomcat" 또는 "Java EE Compliant" 중 하나를 권장 서버로 정합니다.

1. WebLogic이고 세션 저장소가 `replicated_if_clustered`(클러스터 세션 복제)이면 Tomcat 불가, 세션 클러스터 필요로 판정합니다.
2. web.xml에 `ejb-local-ref`가 있거나, `javax.ejb`, JMS, JPA, JTA, JWS, JAX-RS를 import하는 코드가 하나라도 있으면 Tomcat 불가입니다.
3. 둘 다 아니면 Tomcat에 배포할 수 있다고 판정합니다. 다만 "일부 코드 수정이 필요할 수 있고, 식별하지 못한 요소 때문에 불가능할 수도 있다"는 문구가 붙습니다.

이 판정은 점검의 출발점일 뿐이며, 최종 판단은 이슈 목록을 사람이 검토해서 해야 합니다.

## 요구사항
- **Java 7 이상** (Java 8에서 실행을 확인했습니다. Java 5와 6에서는 실행되지 않습니다.)
- JDK 9 이상에서는 클래스 파일 디컴파일이 실패하므로 `--skip:classdecompile`을 줘야 합니다(아래 "한계").

## 실행
```
java -jar appscan.jar -f <war 파일 또는 웹 애플리케이션 디렉터리> [옵션]
```

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 (옵션 없이 실행해도 출력) |
| `-f`, `--filename` | 분석할 war 파일이나 디렉터리 |
| `-v`, `--verbose` | 출력 상세도 (0 ~ 3) |
| `-d`, `--debug` | 디버그 출력 |
| `--skip:classdecompile` | 클래스 파일 디컴파일 생략 |
| `--skip:nio` | NIO 대신 `java.io`로 파일 목록 읽기 |
| `--skip:jspworking` | 이름이 `__`로 시작하는 JSP 작업 파일 제외 |

`--skip:`은 `--skip:classdecompile,nio`처럼 쉼표로 묶습니다.

```
java -jar appscan.jar -f /u01/apps/shop.war
java -jar appscan.jar -f /u01/apps/shop --skip:classdecompile
```

## 결과

실행한 위치의 `data/<밀리초 시각>_<이름>/` 폴더에 만들어집니다. 터미널에는 진행 로그와 요약 표가 출력됩니다.

| 파일 | 내용 |
|---|---|
| `summary.pdf` | 요약 보고서 (한글 폰트 임베딩, 어느 PC에서나 같게 보임): 현재 서버, 권장 서버, 세션 클러스터, 파일 수, 하드코딩된 IP, Java EE import, Servlet 버전, WebLogic 설정 |
| `summary.log` | 요약을 텍스트 표로 만든 것 |
| `overview.log` | 확장자별 파일 수 등 구성 개요 |
| `webxml.log` | web.xml 요소별 상세 |
| `jsp.log`, `class.log` | JSP와 클래스에서 읽은 지시자, import, IP |
| `issue.log` | 이슈 목록 (종류, 내용, 파일, 조치 안내) |
| `weblogic.log` 등 | WebLogic 분석 결과 (WebLogic인 경우) |

실행 예 (web.xml과 클래스와 jar가 하나씩 든 작은 war):
```
[2026-12-01 10:21:15] Total JSP file count is 1
[2026-12-01 10:21:15] Total Java Class count is 1
| Library (*.jar) under WEB-INF                                          | 1                    |
| web.xml : Count - Servlet/Mapping                                      | 1                    |
| TO-BE Application Server                                               | Apache Tomcat        |
```

## 한계

- **패턴 검사입니다.** 코드를 파싱하지 않고 줄 단위 문자열을 찾기 때문에 오탐(주석이나 문자열 안의 `.lookup(`)과 미탐(문자열을 쪼개 만든 경로)이 모두 있을 수 있습니다. 보고서의 이슈는 "확인할 곳 목록"으로 쓰세요.
- **JDK 9 이상에서는 클래스 디컴파일이 실패합니다.** 사용하는 procyon 0.5.30이 JDK 9에서 없어진 `sun.misc.URLClassPath`를 씁니다. 클래스 파일이 있는 애플리케이션은 Java 8로 실행하거나 `--skip:classdecompile`을 주세요. 후자는 클래스 쪽 import와 IP 검사를 하지 못합니다.
- **서버 종류 판별이 WebLogic 한 가지입니다.** weblogic.xml이 없으면 `Unknown`으로 나옵니다.
- **검증 범위가 좁습니다.** web.xml, JSP, 클래스, jar, 프로퍼티가 하나씩 든 작은 war로 Java 8 전체 실행과 PDF 생성을 확인했고, Java 17은 디렉터리 분석과 `--skip:classdecompile` 사용 war 분석을 확인했습니다. 실제 WebLogic 애플리케이션과 weblogic.xml 분석은 확인하지 않았습니다.
