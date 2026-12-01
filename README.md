# appscan

Java 웹 애플리케이션 이식성 분석기 (v0.6.3)

war 파일이나 압축을 푼 웹 애플리케이션 디렉터리를 읽어서, 다른 WAS로 옮길 때 확인할 항목을 PDF와 로그로 정리해 주는 도구입니다. WebLogic 같은 상용 WAS에서 Apache Tomcat으로 옮기기 전에 옮길 수 있는지, 어디를 고쳐야 하는지 파악하는 용도입니다. web.xml, weblogic.xml, JSP, 클래스, jar, 프로퍼티 파일을 읽습니다.

## 특징
- jar 파일 하나로 실행됩니다. 설치나 빌드가 필요 없고, 필요한 라이브러리와 한글 폰트가 jar 안에 들어 있습니다.
- 소스 코드 없이 배포된 war나 운영 서버의 배포 디렉터리만으로 분석합니다. 클래스 파일은 디컴파일해서 봅니다.
- 한글 PDF 보고서를 만듭니다. 폰트가 PDF에 들어 있어 어느 PC에서나 같게 보입니다.
- Java 7 이상이면 실행되므로 오래된 운영 서버에서도 쓸 수 있습니다.
- WAS를 옮길 때 실제로 걸리는 항목을 봅니다: EJB, JMS, JNDI, 세션 복제, 하드코딩된 IP와 경로, JDBC 접속 문자열, WebLogic 전용 기능.
- 테스트한 예제 앱은 앱 하나에 수 초 안에 끝났습니다.
- Apache License 2.0이라 상업적 용도로도 쓸 수 있습니다.

## 요구사항
- Java 7 이상 (Java 8과 Java 17에서 확인)

## 실행
```
java -jar appscan.jar -f <war 파일 또는 디렉터리> [옵션]
```

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 (옵션 없이 실행해도 나옵니다) |
| `-f`, `--filename` | 분석할 war 파일이나 디렉터리 |
| `-v`, `--verbose` | 출력 상세도 (0 ~ 3) |
| `-d`, `--debug` | 디버그 출력 |
| `--skip:classdecompile` | 클래스 파일 디컴파일 생략 |
| `--skip:nio` | NIO 대신 `java.io`로 파일 목록 읽기 |
| `--skip:jspworking` | 이름이 `__`로 시작하는 JSP 작업 파일 제외 |

`--skip:`은 `--skip:classdecompile,nio`처럼 쉼표로 묶을 수 있습니다.

종료 코드: 정상 종료는 0, 입력 파일이 없거나 war로 읽을 수 없으면 1, 옵션 오류(`-f` 누락, 값 없음, `-v`가 0~3이 아님)는 2, 보고서는 만들었지만 분석에 실패한 부분이 있으면 3입니다.

```
java -jar appscan.jar -f /u01/apps/shop.war
java -jar appscan.jar -f /u01/apps/shop --skip:classdecompile
```

## 결과
실행한 위치의 `data/<밀리초 시각>_<이름>/` 폴더에 만들어집니다.

| 파일 | 내용 |
|---|---|
| `summary.pdf` | 요약 보고서 (한글, 폰트 임베딩) |
| `summary.log` | 요약 표 (텍스트) |
| `overview.log` | 확장자별 파일 수 등 구성 개요 |
| `webxml.log` | web.xml 요소별 내용 |
| `jsp.log`, `class.log` | JSP와 클래스에서 읽은 지시자, import, IP |
| `issue.log` | 이슈 목록 (종류, 내용, 파일, 조치 안내) |
| `weblogic.log` | weblogic.xml 분석 결과 (WebLogic인 경우) |

### 분석 상태
요약 표 마지막 줄의 `Analysis`가 `Complete`가 아니면 일부를 분석하지 못한 것이고, 그 이유가 표 아래 `[Incomplete]`로 나옵니다. PDF 첫 장에도 같은 내용이 들어갑니다.

- web.xml이나 weblogic.xml이 올바른 XML이 아니면 그 파일을 건너뛰고, 권장 서버를 `Undetermined`로 둡니다. weblogic.xml이면 Session Cluster도 `Unknown`입니다.
- 클래스 파일을 디컴파일하지 못하면 그 개수를 표시합니다. 그 클래스의 import와 IP는 집계에서 빠집니다.
- web.xml이 없는 경우(Servlet 3.0 이상에서는 정상일 수 있음)와 `--skip:classdecompile`로 디컴파일을 건너뛴 경우는 실패가 아니라 `[Note]`로 표시합니다.

## 분석 항목

- **파일 구성**: 확장자별 파일 수, JSP와 클래스 수, 심볼릭 링크 수
- **서버 종류**: `WEB-INF/weblogic.xml`이 있으면 WebLogic, 없으면 `Unknown`
- **web.xml**: Servlet 스펙 버전, 그리고 context-param, listener, taglib, servlet, servlet-mapping, filter, filter-mapping, ejb-local-ref, mime-mapping, persistence-context-ref, resource-env-ref, resource-ref의 개수와 내용
- **weblogic.xml**: session-descriptor, servlet-descriptor, jsp-descriptor, charset-params, context-root. 세션 저장소(`PersistentStoreType` 또는 `persistent-store-type`)가 `replicated_if_clustered`면 클러스터 세션 복제를 쓰는 것으로 봅니다. `<wls:context-root>`처럼 네임스페이스 접두사가 붙은 요소도 읽습니다.
- **JSP**: `<%@ page %>`의 `import`, `contentType`, `pageEncoding` 값, 하드코딩된 IP
- **클래스**: procyon으로 디컴파일한 뒤 import한 클래스와 IP를 JSP와 같은 방식으로 찾고, 이슈 규칙을 적용
- **jar**: `WEB-INF/lib`의 jar마다 `MANIFEST.MF`의 `Specification-Title`, `Implementation-Title`, `Extension-Name` 순서로 설명을 읽습니다. Gauce, OZ Report, MiPlatform, ActiveMQ와 모니터링 에이전트 Scouter, Jennifer는 따로 표시합니다.
- **프로퍼티와 XML 설정**: 애플리케이션 안의 모든 `.properties`, `.xml` 파일에서 IP와 이슈 규칙을 찾습니다.

### 이슈 규칙
JSP, 클래스, 프로퍼티와 XML의 각 줄에서 아래 문자열을 찾고, 걸리면 `issue.log`에 남깁니다.

| 이슈 | 찾는 문자열 |
|---|---|
| Oracle JDBC, Oracle JDBC XA, Apache Derby 패키지 | `"oracle.jdbc.driver`, `"oracle.jdbc.xa.`, `"org.apache.derby.jdbc.` |
| JDBC 접속 문자열 (Oracle, SQL Server, DB2, MySQL, HSQLDB) | `jdbc:oracle:thin:@`, `jdbc:sqlserver://`, `jdbc:db2://`, `jdbc:mysql://`, `jdbc:hsqldb:hsql://` |
| JNDI | `.lookup(`, `.bind(`, `.rebind(`, `com.ibm.websphere.naming.` |
| JNI | `System.loadLibrary(`, `System.load(` |
| 외부 프로토콜 (http, https, ldap, 기타) | `://` (XML 네임스페이스, 스키마 주소, `www.` 주소 같은 흔한 경우는 제외) |
| 하드코딩된 파일 경로 | `"C:`, `"D:`로 시작하거나, `"/`로 시작하고 `/`가 둘 이상인 문자열 |
| EJB 문자열 (클래스만) | `EJB`가 들어간 줄 |
| WebLogic 전용 어노테이션 (클래스만) | `@WLServlet`, `@WLFilter`, `@WLInitParam` (각각 `@WebServlet`, `@WebFilter`, `@WebInitParam`으로 바꾸라고 안내) |

파일 이름으로도 찾습니다.

| 파일 | 이슈 |
|---|---|
| `ejb-jar.xml` | EJB 사용 |
| `weblogic-ejb-jar.xml`, `weblogic-cmp-jar.xml`, `persistence-configuration.xml` | EJB 사용 (WebLogic) |
| `weblogic-webservices.xml` | 웹 서비스 사용 (WebLogic) |
| `struts-config.xml` | Apache Struts 사용 |
| `weblogic.xml` | WebLogic 사용 |

import한 클래스는 JMS, EJB, JSF, JTA, JPA, StAX, JAX-WS, JAX-RS, Apache CXF, WebSocket, JCE별로 개수를 세고, 폐기된 Oracle JDBC 패키지도 표시합니다.

### Tomcat 배포 가능 여부
보고서는 권장 서버를 "Apache Tomcat" 또는 "Java EE Compliant" 중 하나로 정합니다. web.xml이나 weblogic.xml을 분석하지 못했으면 판정하지 않고 "Undetermined"로 둡니다.

1. WebLogic이고 세션 저장소가 `replicated_if_clustered`면 Tomcat 불가(세션 클러스터 필요)
2. web.xml에 `ejb-local-ref`가 있거나, `javax.ejb`, JMS, JPA, JTA, JWS, JAX-RS를 import하는 코드가 하나라도 있으면 Tomcat 불가
3. 그 외에는 Tomcat 가능. 다만 코드 수정이 필요하거나 식별하지 못한 요소 때문에 안 될 수도 있다는 문구가 붙습니다.

참고용이며, 이슈 목록은 사람이 직접 확인해야 합니다.

## 알려진 제한
- 코드를 파싱하지 않고 줄 단위 문자열로 찾기 때문에 오탐과 미탐이 있을 수 있습니다. 이슈 목록은 확인할 곳 목록으로 쓰세요.
- 서버 종류는 WebLogic 여부만 구분합니다.
- `WEB-INF/lib`의 jar 안에 든 클래스는 디컴파일하지 않고 jar 목록과 MANIFEST만 봅니다.
- 확인은 직접 만든 테스트 입력과 GitHub에 공개된 WebLogic 예제 앱(oracle/weblogic-kubernetes-operator, oracle/docker-images, jeffreyawest/WInS_Demos, atricore/josso1의 예제)으로 했습니다. 실제 운영 중인 애플리케이션으로는 확인하지 않았습니다.

## 받기
`appscan.jar` 하나만 받으면 됩니다. 필요한 라이브러리와 한글 폰트가 모두 안에 들어 있습니다. 버전별 파일은 같은 이름의 태그에서 받을 수 있습니다.

## 라이선스
[Apache License 2.0](LICENSE)입니다. 사용하는 라이브러리와 한글 폰트의 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.
