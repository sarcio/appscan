# appscan

Java 웹 애플리케이션 이식성 분석기와 WAS 설정 분석기 (v0.6.38)

`appscan.jar` 하나로 두 가지를 합니다. 실행에는 이 파일 하나만 있으면 됩니다.

- **애플리케이션 분석**: WAR 파일이나 압축을 푼 웹 애플리케이션 디렉터리를 읽어 다른 WAS로 이관할 때 확인할 항목과 보안 항목을 PDF와 로그로 정리합니다. `web.xml`, `weblogic.xml`, JSP, 클래스, JAR, 프로퍼티 파일을 분석합니다. Java 7 이상.
- **서버 설정 분석 (wcs)**: WAS와 웹 서버의 설정 파일을 읽어 호스트, JVM 옵션, 포트, 스레드, 데이터소스, 애플리케이션 구성을 표로 보여 줍니다. 오래된 서버에서도 돌도록 Java 5 이상에서 동작합니다. 따로 배포하던 wcs(v0.7.18이 마지막)를 v0.6.18부터 넣었습니다.

| | 애플리케이션 분석 | 서버 설정 분석 (wcs) |
|---|---|---|
| 실행 | `java -jar appscan.jar -f <WAR 또는 디렉터리>` | `java -jar appscan.jar wcs -t <제품> ...` |
| **필요한 Java** | **Java 7 이상** | **Java 5 이상** |
| 주로 실행하는 곳 | 분석용 PC나 서버 (WAR를 복사해 와도 됨) | 설정 파일이 있는 WAS, 웹 서버 |
| 결과 | `data/` 폴더에 PDF, 로그, CSV | 표준 출력에 표. 저장한 출력은 PDF로 만들거나 애플리케이션 보고서에 넣을 수 있음 ([PDF로 보기](#서버-설정-결과를-pdf로)) |

> **Java 버전이 다릅니다.** 서버 설정 분석은 Java 5, 6만 있는 오래된 서버에서도 실행되지만, 애플리케이션 분석은 Java 7 이상이 있어야 합니다. 서버의 Java가 5나 6이면 `wcs`로 서버 설정만 보고, 애플리케이션 분석은 WAR를 Java 7 이상이 있는 PC로 옮겨 실행합니다. Java 5나 6에서 `wcs` 없이 실행하면 Java 7 이상이 필요하다는 안내를 내고 종료 코드 `1`로 끝납니다. 실행 중인 Java는 `java -version`으로 확인합니다.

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

각 장은 애플리케이션 분석, 서버 설정 분석 순서로 나눠 적습니다.

## 주요 기능

### 애플리케이션 분석

- WAR 파일이나 배포 디렉터리를 읽어 WAS 이관 시 확인할 항목을 정리합니다.
- 클래스 파일을 디컴파일해 소스 코드 없이 분석할 수 있습니다.
- EJB, JMS, JNDI, 세션 복제, 하드코딩된 IP와 경로, JDBC 접속 문자열, WebLogic과 WebSphere 전용 기능을 찾습니다.
- `WEB-INF/classes`와 `WEB-INF/lib`의 jar, 또는 jar끼리 이름이 같고 내용이 다른 클래스를 찾습니다. 클래스 로딩 순서가 바뀌는 이관에서 동작이 달라질 수 있는 곳입니다.
- 라이브러리의 알려진 취약점(오프라인 대조)과 코드, 설정의 보안 취약 패턴을 함께 찾습니다. 별도 보안 도구가 없어도 쓸 수 있고, 취약점 데이터는 jar를 바꾸지 않고 최신 OSV 데이터로 바꿔 대조할 수 있습니다(`--vulndb`).
- WAR에 복사해 둔 JavaScript 라이브러리(`jquery.min.js` 등, jar 안의 WebJar 포함)를 식별해 알려진 취약점과 대조합니다(Retire.js 데이터 내장, `--jsdb`로 교체).
- 배포물에 남은 개인키 파일, 개인키가 든 키 저장소, 형식이 알려진 토큰(AWS, GitHub, Slack 등)을 찾습니다. 값은 어떤 출력에도 쓰지 않습니다.
- 요청값이 한 메서드(한 JSP) 안에서 SQL 실행이나 HTML 출력까지 가는 경로를 "읽은 곳, 조합한 곳, 쓴 곳" 줄 번호로 보여 줍니다.
- 라이브러리 목록을 CycloneDX 형식 SBOM(`bom.cdx.json`)으로 내보내고, 두 납품본의 SBOM을 `bom-diff`로 견주어 라이브러리 추가, 제거, 버전 변경, 같은 이름의 jar 내용 변경을 찾습니다. jar마다 WAR 안의 경로와 SHA-256을 넣어 좌표를 모르는 사내 jar도 다음 납품본과 비교할 수 있습니다.
- 모든 분석은 네트워크 없이 합니다. 폐쇄망에서 그대로 쓸 수 있습니다.
- 이미 정한 대상 환경(`--target tomcat:10.1 --java 17`)을 기준으로 배포를 막는 항목과 바꿀 것을 점검하고, 분석 결과를 `summary.json`의 고정 필드로도 냅니다.
- 이슈마다 규칙 ID, 위치, 권장 조치를 `findings.csv`로 내보내고, `--baseline`으로 이전 결과와 비교해 해소, 잔존, 신규 항목을 보여 줍니다.
- 한글 폰트를 포함한 PDF 보고서와 텍스트 로그를 생성합니다.
- 필요한 라이브러리와 한글 폰트를 포함한 단일 JAR 파일로 실행합니다.

### 서버 설정 분석 (wcs)

- Apache HTTP Server, nginx, Tomcat, JEUS, WebtoB, WebLogic, WebSphere, iPlanet의 설정을 분석합니다.
- 포트, 스레드 풀, 데이터소스, 애플리케이션 구성을 콘솔 표로 출력합니다.
- 콘솔 창에 출력할 때 표는 창 너비(120자)에 맞춥니다. 표가 넓으면 가장 넓은 열부터 좁히고 긴 값과 제목은 같은 행의 다음 줄로 이어 쓰며, 포트나 on/off 같은 짧은 열은 그대로 둡니다. 열은 12자 밑으로 좁히지 않습니다. 파일로 저장하거나(`> tomcat.txt`) 파이프로 넘기는 출력은 값마다 한 줄로 둡니다. `wcs-pdf`와 `--wcs`가 저장된 출력을 한 줄에 한 행으로 읽기 때문입니다. `-Dwcs.table.width=N`으로 너비를 직접 정할 수 있고 `0`은 좁히지 않습니다(`java -Dwcs.table.width=0 -jar appscan.jar wcs ...`). Java 5는 콘솔과 파일을 구별하지 못해 좁히지 않습니다.
- httpd의 mod_jk 로드밸런서는 분배 비율, 세션 고정, 장애 전환, 재시도, 복구 규칙을 설정값과 함께 문장으로 풀어 보여줍니다.
- nginx는 `-url`로 요청 URL이 가는 server와 location, 결과를 보여주고, `-diff`로 설정을 바꾸기 전후에 결과가 달라지는 URL을 찾습니다.
- `-p`로 지정한 프로세스의 JVM 옵션과 APM 도구 정보를 읽습니다.
- 일부 제품은 기본값을 `(default)`로 구분하고, 확인이 필요한 설정을 Check 표에 표시합니다.
- 비밀번호, 시크릿, 암호화된 값은 값 대신 설정 여부를 표시합니다. JVM 옵션이나 URL 안에 적힌 비밀값도 가립니다. AWS 액세스 키, GitHub 토큰처럼 형식이 알려진 토큰은 어디에 있든 앞 4자만 남깁니다(애플리케이션 분석과 같은 규칙).
- 저장한 출력을 PDF 보고서로 만들고(`wcs-pdf`), 애플리케이션 분석 보고서에 함께 실어 앱이 쓰는 JNDI 이름이 서버 설정에 있는지 대조합니다(`--wcs`).

이럴 때 씁니다.

- 처음 맡은 서버의 구성을 빠르게 파악할 때: 설정 파일을 하나씩 열지 않고 포트, 스레드, 데이터소스, 애플리케이션을 한 번에 봅니다.
- APM 도입이나 성능 점검 전에 사전 조사를 할 때: JVM 옵션, 메모리, 사용 중인 APM 도구를 함께 확인합니다.
- 점검 보고서나 인수인계 문서를 쓸 때: 표 형태 출력을 그대로 옮겨 쓸 수 있습니다.
- 여러 서버의 설정을 비교할 때: 같은 형식으로 출력하므로 차이를 찾기 쉽습니다.
- 장애 대응 중 설정을 확인할 때: 설치 없이 jar 하나로 바로 실행하고, 설정 파일은 바꾸지 않습니다.

## 요구사항

두 기능의 Java 요구사항이 다릅니다.

| 기능 | 필요한 Java | 확인한 Java | Java 5, 6에서 실행하면 |
|---|---|---|---|
| 애플리케이션 분석 (`-f`) | **Java 7 이상** | Java 8, 17 | 실행하지 않고 "appscan needs Java 7 or later" 안내, 종료 코드 `1` |
| 서버 설정 분석 (`wcs`) | **Java 5 이상** | 실제 Java 5(1.5.0_14), Java 6, 7, 17 | 정상 실행 |
| 서버 설정 결과 PDF (`wcs-pdf`, `--wcs`) | **Java 7 이상** | Java 8, 17 | 실행하지 않고 "appscan needs Java 7 or later" 안내, 종료 코드 `1` |

서버 설정 분석은 외부 라이브러리가 필요 없습니다. 서버에 여러 Java가 있으면 경로를 지정해 실행할 수 있습니다(`/usr/java/jdk1.8/bin/java -jar appscan.jar -f ...`).

### 서버 설정 분석 지원 제품

`-t`로 제품을 고르고(기본 `httpd`), 제품마다 설정 파일 하나(`-f`)나 설치 디렉터리(`-sd`)를 줍니다.

| `-t` | 제품 | 입력 | 읽는 파일 |
|---|---|---|---|
| `httpd` | Apache HTTP Server 2.2, 2.4 | `-f httpd.conf 경로` | `httpd.conf`와 `Include`, `IncludeOptional` 파일 |
| `tomcat` | Apache Tomcat 7 ~ 10.1 | `-sd CATALINA_BASE` 또는 `-f server.xml 경로`, 설치본이 따로 있으면 `-home CATALINA_HOME` | `conf/server.xml`, `bin/setenv.sh`, `lib/catalina.jar`(버전) |
| `jus7`, `jus8` (`jeus7`, `jeus8`) | TmaxSoft JEUS 7, 8 | `-sd` 도메인 디렉터리 또는 `-f domain.xml` | `config/domain.xml` |
| `jus6` (`jeus6`) | TmaxSoft JEUS 5, 6 | `-sd` 노드 디렉터리(`JEUS_HOME/config/노드 이름`) | `JEUSMain.xml`, servlet 엔진마다 `노드_servlet_엔진/WEBMain.xml` |
| `webtob5` (`webtob`) | TmaxSoft WebtoB 5 | `-f http.m 경로` 또는 `-sd WEBTOB_HOME` | `config/http.m` |
| `nginx` | nginx | `-f nginx.conf 경로`, `-f nginx -T 출력 파일` 또는 `-sd` 설정 디렉터리(`/etc/nginx`, nginx 설치 디렉터리) | `nginx.conf`와 `include`한 파일 |
| `wls12`, `wls14` (`weblogic12`, `weblogic14`) | Oracle WebLogic 12c, 14c | `-sd` 도메인 디렉터리 또는 `-f config.xml` | `config/config.xml`, `config/jdbc/*-jdbc.xml`, `bin/setDomainEnv.sh` |
| `wls9` (`weblogic9`) | Oracle WebLogic 9 이상 | `-sd` 도메인 디렉터리 | `config/config.xml`과 JDBC 설정 |
| `wls8` (`weblogic8`) | Oracle WebLogic 8 | `-sd` 도메인 디렉터리 | `config.xml` |
| `wsp85` (`websphere85`, `wsp8`) | IBM WebSphere 8.0, 8.5 | `-sd` 프로파일 디렉터리(또는 `config`, 셀 디렉터리) | `cells/*/` 아래 `cell.xml`, `security.xml`, `variables.xml`, `resources.xml`, `nodes/*/serverindex.xml`, `servers/*/server.xml`, `clusters`, `applications` |
| `wsp6` (`websphere6`) | IBM WebSphere 6 | `-sd` 서버 디렉터리 | `server.xml`, `serverindex.xml`, `resources.xml` |
| `ipl6` (`iplanet6`) | iPlanet (Sun Web Server) 6 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, `config/magnus.conf`, obj 파일 |
| `ipl7` (`iplanet7`) | iPlanet (Sun Web Server) 7 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, obj 파일 |
| `java_process` | 실행 중인 Java 프로세스 | 없음(모든 Java 프로세스) 또는 `-p PID` | `ps`로 읽은 명령줄: 제품, Java 경로와 버전, 힙, GC 옵션, CLASSPATH, 시스템 속성 |
| `host` | wcs를 실행한 서버의 사양 | 없음 | 호스트 이름, OS, CPU 모델, 물리 코어, 논리 CPU, 메모리 |
| `process` | 실행 중인 프로세스의 상태 | `-p PID` | PID, 부모 PID, 계정, 상태, 경과 시간, CPU 사용률, RSS, 명령 |

## 사용법

### 애플리케이션 분석

Java 7 이상이 필요합니다.

```sh
java -jar appscan.jar -f <WAR 파일 또는 디렉터리> [옵션]

```

옵션 없이 실행하면(`-h`와 같음) 옵션 목록 앞에 용도별 시작 명령이 나옵니다: 앱 이관 점검(`guide`), WAR나 디렉터리 바로 분석(`-f app.war`), 저장된 결과 보기(`view`), WAS와 웹 서버 설정 확인(`wcs -h`), 두 납품본의 라이브러리 비교(`bom-diff`).

앱 이관 점검을 처음 하거나 어떤 옵션을 줄지 모르겠으면 `guide`로 시작합니다. 옵션을 하나씩 묻지 않고 "이번 분석으로 무엇을 확인하려는지"를 묻습니다.

```sh
java -jar appscan.jar guide
```

```text
분석할 WAR 파일 또는 디렉터리: ./shop.war

무엇을 확인할까요?
  1. 앱을 분석하고 이관할 서버 추천받기 [기본값]
  2. 정해 둔 Tomcat, Java 환경으로 이관할 수 있는지 확인하기
선택 (1-2) [1]: 2
대상 Tomcat:
  1. 9.0
  2. 10.1
  3. 11.0
선택 (1-3): 2
대상 Java 버전 (8, 11, 17, 21) [모르면 Enter]: 17
이전 분석과 비교하려면 그때의 findings.csv 경로 [안 하면 Enter]:

같은 분석을 다시 실행할 명령:
  java -jar appscan.jar -f ./shop.war --target tomcat:10.1 --java 17

분석을 시작할까요? [Y/n]:
```

- 어느 질문에서나 `q`(또는 `quit`)를 입력하면 분석하지 않고 종료 코드 0으로 끝나고, `h`(또는 `help`)를 입력하면 그 질문에 무엇을 답하는지와 선택지를 다시 보여 줍니다. 번호 질문은 범위를 `(1-2)`로, 기본값을 `[1]`로 보여 주며 Enter가 기본값입니다.
- 경로를 넣고 Enter만 계속 누르면 기본 분석(추천)을 합니다. `--encoding`, `--vulndb`, `--jsdb`, `--skip`은 묻지 않으니 필요하면 아래 명령에 붙여 직접 실행합니다.
- 이전 결과와 비교(`--baseline`)는 어느 쪽을 골라도 물어봅니다.
- 답은 평소의 명령줄 인자로 바뀌어 같은 검증을 거치므로, 마지막에 보여 주는 명령을 그대로 다음 분석이나 CI에 쓸 수 있습니다. 경로에 공백이 있으면 따옴표로 묶어 보여 줍니다.
- 분석이 끝나면 마지막에 결론을 네 줄로 보여 주고(`Analysis` 분석 상태, `Target` 지정한 환경의 판정 또는 `--target`을 주지 않았을 때의 권장 서버와 차단 수, `Review` 검토할 항목 수와 `--baseline`을 줬다면 이전 분석과의 비교), `summary.pdf`, `summary.log`, `summary.json`, `findings.csv`의 경로를 알려 줍니다. 숫자는 `summary.json`과 같습니다.
- 애플리케이션 분석에서 답을 기다리는 것은 `guide`와 저장된 결과를 보는 `view`뿐입니다. 그 밖의 방법으로 실행하면 입력을 기다리지 않으므로 CI와 스크립트는 그대로입니다(서버 설정 분석 `wcs`는 `-f`나 `-sd`를 생략한 일부 제품에서 경로를 묻습니다. 아래 wcs 절 참고). 마지막 질문 `[Y/n]`은 Enter나 분명한 예, 아니오(`y`, `yes`, `n`, `no`)만 받고, 다른 입력은 다시 묻습니다. 입력이 중간에 끝나면(파이프, Ctrl+D) 종료 코드 1로, `guide`에 옵션을 붙이면 2로 끝납니다. 콘솔이 한글을 표시하지 못하면 질문이 영어로 나옵니다.

#### 저장된 결과를 콘솔에서 보기 (view)

PDF를 열 수 없는 서버에서 분석 결과 폴더를 다시 분석하지 않고 읽습니다. 원할 때 `view`를 입력해야만 열리고, 아무 파일도 쓰지 않습니다.

```sh
java -jar appscan.jar view data/1764600000000_shop          # 번호를 골라 가며 보기
java -jar appscan.jar view data/1764600000000_shop --print  # 첫 화면만 출력하고 끝
```

```
shop  (appscan 0.6.38, 2026-12-15 17:20)
Analysis: Complete
Target  : Tomcat 10.1, Java 17 - Blocked (2)
Review  : 25 finding(s)   new 3, remaining 22, resolved 0, unverified 0

  1. 이전 분석 뒤 새로 생긴 항목 (3)
  2. 대상 환경의 차단 항목 (2)
  3. 규칙별 항목 (7개 규칙, 25건)
  4. 취약 라이브러리 (13개 중 5개)
  5. 해결된 항목 (0)
번호 (q: 종료, h: 도움말):
```

- 첫 화면은 분석 끝에 나온 결론 줄과 같은 내용입니다. 번호를 고르면 목록이 나오고, 목록에서 번호를 고르면 그 항목의 파일과 줄, 근거, 권장 조치를 보여 줍니다. `b`는 뒤로, `q`는 종료, 20건이 넘는 목록은 `n`, `p`로 쪽을 넘깁니다.
- `summary.json`, `findings.csv`, `baseline.csv`, `libraries.csv`를 읽습니다. `--baseline`을 주지 않은 결과에는 새로 생긴 항목과 해결된 항목이 없고, `--target`을 주지 않은 결과에는 대상 환경 대신 Tomcat 이관을 막는 항목이 나옵니다.
- 결과 폴더 대신 그 안의 `findings.csv`나 `summary.json` 경로를 줘도 됩니다. 폴더가 없거나 `q` 전에 입력이 끝나면 종료 코드 1, 결과 폴더가 아니거나(`summary.json` 없음) 모르는 옵션이면 2입니다. 콘솔이 한글을 표시하지 못하면 메뉴가 영어로 나옵니다.

```sh
java -jar appscan.jar -f /u01/apps/shop.war
java -jar appscan.jar -f /u01/apps/shop --skip:classdecompile
java -jar appscan.jar -f /u01/apps/shop --baseline data/1764600000000_shop/findings.csv
java -jar appscan.jar -f /u01/apps/shop.war --vulndb all.zip
java -jar appscan.jar -f /u01/apps/shop.war --jsdb jsrepository.json
java -jar appscan.jar -f /u01/apps/shop.war --wcs tomcat.txt --wcs httpd.txt
java -jar appscan.jar -f /u01/apps/shop.war --target tomcat:10.1 --java 17
java -jar appscan.jar -f /u01/apps/legacy.war --encoding MS949

```

### 서버 설정 분석 (wcs)

Java 5 이상에서 실행됩니다. 첫 인자로 `wcs`를 주고 그 뒤에 옵션을 적습니다. 예전 `wcs.jar`와 옵션, 결과가 같으므로 `java -jar wcs.jar ...`를 `java -jar appscan.jar wcs ...`로 바꾸면 됩니다.

Apache httpd:

```sh
java -jar appscan.jar wcs -t httpd -f /etc/httpd/conf/httpd.conf

```

WebLogic 9 (도메인 디렉터리를 주면 `config/config.xml`을 읽습니다):

```sh
java -jar appscan.jar wcs -t wls9 -sd /u01/domains/mydomain

```

결과는 표준 출력으로 나오므로 파일로 저장할 수 있습니다.

```sh
java -jar appscan.jar wcs -t wls9 -sd /u01/domains/mydomain > result.txt

```

#### 제품별 실행 예

```sh
java -jar appscan.jar wcs -t httpd   -f /etc/httpd/conf/httpd.conf                       # Apache 2.2, 2.4
java -jar appscan.jar wcs -t httpd   -f /opt/lena/servers/web01/conf/httpd.conf          # LENA (env.sh 자동, Windows는 env.bat, -env 로 지정 가능)
java -jar appscan.jar wcs -t tomcat  -sd /opt/tomcat                                      # Tomcat 7 ~ 10.1 (-f server.xml 도 가능)
java -jar appscan.jar wcs -t tomcat  -sd /srv/tomcat/inst1 -home /opt/tomcat              # 설치본(CATALINA_HOME)을 여러 인스턴스가 공유
java -jar appscan.jar wcs -t jus8    -sd /opt/tmax/jeus8/domains/jeus_domain              # JEUS 7, 8 (jus7도 같음)
java -jar appscan.jar wcs -t webtob5 -f /opt/tmax/webtob/config/http.m                    # WebtoB 5
java -jar appscan.jar wcs -t nginx   -f /etc/nginx/nginx.conf                              # nginx
sudo nginx -T > nginx-T.txt 2>&1; java -jar appscan.jar wcs -t nginx -f nginx-T.txt       # nginx -T 출력
java -jar appscan.jar wcs -t nginx   -f /etc/nginx/nginx.conf -url https://example.com/pay # 이 URL이 가는 location
java -jar appscan.jar wcs -t nginx   -f old/nginx.conf -diff new/                        # 변경 전후로 결과가 달라지는 URL
java -jar appscan.jar wcs -t wls14   -sd /u01/domains/mydomain                            # WebLogic 12, 14 (wls12도 같음)
java -jar appscan.jar wcs -t wsp85   -sd /opt/IBM/WebSphere/AppServer/profiles/AppSrv01   # WebSphere 8.0, 8.5
java -jar appscan.jar wcs -t host                                                         # 이 서버의 사양(OS, CPU, 메모리)
java -jar appscan.jar wcs -t process -p 12345                                             # 프로세스 상태만
java -jar appscan.jar wcs -t tomcat  -sd /opt/tomcat --host-info -p 12345                 # 설정, 서버 사양, 프로세스 상태를 함께

```

위 경로는 예시입니다. 실행할 때 서버의 실제 경로를 지정합니다. `-sd`는 해당 제품의 설치 또는 도메인 디렉터리입니다.

`-f`나 `-sd`를 생략하면 경로를 물어봅니다. 스크립트에서는 경로를 명시해야 합니다.

실행 중인 WAS의 JVM 옵션, 메모리, 인코딩, APM 도구 사용 여부까지 같이 보려면 프로세스 ID를 줍니다.

```sh
java -jar appscan.jar wcs -t wls9 -sd /u01/domains/mydomain -p 12345

```

(`-p` 없이 실행하면 JVM과 APM 표는 비어 있고 `N/A`로 나옵니다.)

#### 제품별 처리 방식

- **Apache 2.4**: `Include`, `IncludeOptional`은 와일드카드와 디렉터리를 펼치고, 상대 경로는 `ServerRoot`를 기준으로 찾습니다. `httpd.conf`가 `ServerRoot` 밖에 있으면(다른 서버에서 복사한 파일) `httpd.conf`가 있는 폴더와 그 상위 폴더에서 먼저 찾습니다. 이때 절대 경로라도 그 경로에 파일이 없고 원래 `ServerRoot`로 시작하면(`Include /etc/httpd/conf.d/*.conf`) 복사본 폴더에서 찾습니다. 지시자와 값은 공백이나 탭으로 구분하고, 섹션은 깊이에 상관없이 읽어 3단계보다 깊은 섹션은 두 번째 부모 열에 이어 붙입니다. 분석하지 못한 줄이 있으면 나머지를 읽은 뒤 종료 코드 `1`로 끝납니다. `${NAME}`은 파일의 `Define`, 시작 스크립트의 변수, 실행한 셸의 환경 변수 순서로 찾아 치환하고, 어디에도 없으면 그대로 두고 경고합니다. `Include`는 Apache처럼 그 자리에서 읽으므로, include된 파일의 `Define`은 그 아래 줄부터 적용됩니다. 서로를 include하는 경우는 한 번만 읽습니다. `<If>`, `<IfDefine>` 같은 조건 구역은 평가하지 않고 안의 지시자를 그대로 보여줍니다.
- **Apache 시작 스크립트 변수**: LENA처럼 `Include ${INSTALL_PATH}/conf/extra/httpd-ssl.conf`, `Listen ${SERVICE_PORT}`의 값을 시작 스크립트가 정하는 경우, `httpd.conf` 폴더의 상위 폴더에 있는 `env.sh`(LENA, 이어서 `bin/customenv.sh`), 같은 폴더의 `env.sh`나 `envvars`(Debian, Ubuntu), 상위 폴더의 `bin/envvars`(Apache 빌드), Windows용 LENA의 `env.bat`(상위 폴더, 같은 폴더, 상위 폴더의 `bin/`) 중 처음 찾은 파일을 읽습니다. 다른 파일이면 `-env`로 지정합니다. `.bat`과 `.cmd` 파일은 `set NAME=값`, `set "NAME=값"`, `set /a NAME=식`(숫자, 변수, `+ - * / %`, 괄호), `%VAR%`, `%~dp0`(파일이 있는 폴더)을 처리하고, `if`와 `for` 블록, `set /p`, `!VAR!`, 모르는 변수를 쓰는 값은 짐작하지 않고 `value not known`으로 알려줍니다. `export NAME=값`, `${X}`, `${X:-기본값}`, 따옴표, `` `expr ${A} + N` ``을 처리하고, `cd ...; pwd`, `` `hostname` `` 같은 명령이나 `if` 블록 안의 값은 실행하거나 짐작하지 않고 그대로 두며, 대입한 파일과 줄을 `value not known` 경고로 알려줍니다. 어디에도 대입이 없는 변수는 `not defined`로 알려줍니다. 다른 서버에서 복사한 설정이면 이 PC에 없는 절대 경로(`/engn/servers/WEB_8080/conf/extra/*.conf`)를 경로 뒷부분(`extra/*.conf`)으로 복사본 폴더에서 찾습니다.
- **Apache 요약 표**: 지시자 목록 뒤에 Listen(어느 `IfModule` 안인지 포함), VirtualHost(ServerName, ServerAlias, DocumentRoot, SSL 인증서, 적용되는 SSLProtocol), Log, WAS connection 표를 보여줍니다. WAS connection 표는 `ProxyPass`(`<Location>` 안의 형식 포함), `BalancerMember`, `JkMount`, `RewriteRule [P]`와 `JkMountFile`(uriworkermap.properties)의 매핑을 모으고, `JkWorkersFile`(기본 `conf/workers.properties`)을 읽어 JK worker 표(type, host:port, balance_workers)를 만듭니다. 여러 줄로 나눠 쓴 `balance_workers`, `worker.list`는 mod_jk처럼 이어 붙이고, `reference`로 물려받은 값도 반영합니다. `worker.list`의 lb worker마다 JK load balancing 표(멤버, route, 분배 비율, 상태)와 JK behavior 표(분배 방식, 세션 고정, 세션의 서버가 죽었을 때, 재시도 횟수, 복구 시점, 서버가 내려갔을 때 기다리는 시간, CPing, 응답 지연, 유휴 연결)를 보여줍니다. 기본값은 mod_jk 1.2.44 이후 기준이며, 실제 mod_jk 1.2.49의 status worker와 Tomcat 두 대로 장애 전환, 복구를 확인했습니다. Check 표는 workers 파일에 없는 worker를 쓰는 `JkMount`, `BalancerMember`가 없는 `balancer://`, 그리고 `sticky_session_force=true`, `socket_connect_timeout` 없음(서버가 내려간 직후 요청이 약 75초 기다림), 활성 멤버 하나뿐, `max_reply_timeouts` 없는 `reply_timeout`, 같은 route, 멤버가 아닌 redirect를 알려줍니다.
- **Tomcat**: `server.xml`의 Connector(스레드, acceptCount, TLS, AJP), Executor, Resource(데이터소스), Host, Valve, Context를 보여주고, 기본값을 쓰는 항목은 `(default)`로 표시합니다. `-sd`를 주면 `conf/context.xml`과 `server.xml`에 선언된 Engine과 Host의 `conf/ENGINE/HOST/*.xml`(Host에 `xmlBase`가 있으면 그 폴더)의 Resource, `bin/setenv.sh`의 `JAVA_OPTS`, `lib/catalina.jar`의 버전도 읽습니다. Tomcat이 읽지 않는 폴더(예: 백업으로 둔 `conf/unused/`)는 읽지 않습니다. 버전이 들어 있는 `lib/catalina.jar`는 `CATALINA_HOME`에서 읽습니다. `CATALINA_HOME`은 `-home`, `CATALINA_BASE` 자체(jar가 있으면), `CATALINA_BASE/bin`의 스크립트에 적힌 `CATALINA_HOME=`, 실행한 셸의 환경 변수 순서로 찾고, 어디서 찾았는지 함께 표시합니다. 찾지 못하면 Version 행에 이유를 표시합니다. `setenv.sh`는 Tomcat처럼 `CATALINA_BASE/bin`에 없으면 `CATALINA_HOME/bin`에서 읽습니다. Resource 표의 `defined in` 열이 정의된 파일을 알려줍니다. Connector는 두 표로 나옵니다. 첫 표는 스레드와 연결 한도(port, protocol, address, maxThreads / executor, acceptCount, maxConnections, timeout)이고, 이어지는 `Connector TLS and extra` 표가 port별 TLS와 그 밖의 속성입니다. TLS 열은 `SSLEnabled="true"`일 때만 `on`이고, `scheme`과 `secure`는 extra 열에 적힌 값 그대로(`scheme=https secure=true`) 보여줍니다. Server의 `shutdown` 명령은 종료 포트의 비밀번호 역할을 하므로 기본값(`SHUTDOWN`)인지만 표시하고, 직접 정한 값은 `(custom, hidden)`으로 가립니다. 요약 표 외에 파일에 명시한 값만 모은 Connector settings(포트별 `keepAliveTimeout`, `maxPostSize`, `maxHttpHeaderSize`, `maxHeaderCount`, `proxyName`, `proxyPort` 등 13개), Executor settings(이름별 `maxQueueSize`, `maxIdleTime`, `threadPriority` 등 6개), Host settings(이름별 `deployOnStartup`, `deployIgnore`, `xmlBase` 등 7개) 표를 보여줍니다. 지정하지 않은 항목은 나오지 않습니다.
- **WebLogic 12, 14**: `config.xml`에는 기본값이 적혀 있지 않아 값이 없으면 `(default)`로 표시합니다. 동적 클러스터의 서버는 `config.xml`에 개별로 나오지 않아 클러스터 줄에 크기와 최대 개수, 템플릿, 접두어로 보여줍니다. 서버의 네트워크 채널과 공유 라이브러리도 표로 보여줍니다. SSL은 `<ssl>`에 `<enabled>true</enabled>`가 있을 때만 켜진 것으로 표시합니다. JVM 옵션은 `server-start`의 인자와 `bin/setDomainEnv.sh`의 해당 줄을 텍스트로 보여주며 실행 시점의 최종 값은 아닙니다.
- **WebSphere 8.5**: `variables.xml`의 `${변수}`를 서버, 노드, 셀 순서로 치환합니다. 데이터소스 사용자는 `security.xml`의 별칭에서 찾습니다. 데이터소스는 셀, 클러스터, 노드, 서버 범위의 `resources.xml`을 모두 읽고, 노드의 호스트 이름은 `serverindex.xml`에서 읽습니다.
- **nginx -T 출력**: `nginx -T`는 nginx가 실제로 읽은 모든 설정 파일을 한 파일로 내보냅니다. 이 출력을 `-f`로 주면 자동으로 알아보고, `include`를 디스크 대신 출력 안의 파일에서 찾습니다. 복사, 심볼릭 링크, 권한 문제가 없어 운영 서버에서 가장 정확한 방법입니다. `nginx -T`는 인증서 파일까지 열어 검사하므로 root로 실행해야 합니다(`sudo nginx -T`). 실패한 출력을 주면 원인과 실행 방법을 알려주고 종료합니다.
- **nginx**: `include`는 그 자리에서 읽고 와일드카드를 펼치며, 상대 경로는 `nginx.conf`가 있는 폴더를 기준으로 찾습니다. 다른 서버에서 복사한 설정이면 `include /etc/nginx/conf.d/*.conf` 같은 절대 경로를 복사본 폴더에서 찾고, 복사본 밖을 가리키는 심볼릭 링크(예: `sites-enabled/default`)는 경고하고 건너뜁니다. 결과는 Main, HTTP, Server, Location, Security header, Upstream, Stream server 표로 보여주고, 파일에 없는 값은 nginx 문서의 기본값을 `(default)`로 표시합니다. Server 표에는 `server_name`을 여러 줄로 나눠 적어도 모든 이름을 적힌 순서대로 보여주고, 다른 표에서는 서버를 첫 이름과 포트(예: `example.com:443`)로 구분합니다. `ssl_protocols`와 `add_header`는 서버마다 실제로 적용되는 값(server에 없으면 http 값)으로 판단합니다. Location 표는 `deny`, `internal`, server 안의 `if` 블록에 있는 `return`(certbot의 80 포트 리다이렉트)도 보여줍니다. 여러 서버가 include한 스니펫은 서버마다 읽지만 `files read`에는 한 번만 셉니다. Check 표는 `server_tokens`가 꺼져 있지 않은 경우, `autoindex on`, SSL 서버가 받는 TLSv1과 TLSv1.1, 인증서 없는 `ssl` 리스너, upstream이 아닌 이름으로 보내는 `proxy_pass`, HSTS 헤더가 없는 SSL 서버(리다이렉트만 하는 서버 제외), 자체 `add_header`가 있어 서버의 보안 헤더를 물려받지 못하는 location을 알려줍니다. `if`, `map` 같은 조건과 변수는 평가하지 않습니다.
- **nginx 요청 경로(`-url`, `-diff`)**: `-url`은 URL이 가는 server 블록, location, 결과(`proxy_pass`와 upstream 서버, `return`, 정적 파일, 301 리다이렉트)와 그렇게 정한 설정 줄을 Request routing 표로 보여줍니다. server는 포트, 정확한 이름, 가장 긴 앞 와일드카드, 가장 긴 뒤 와일드카드, 첫 정규식, `default_server` 순서로, location은 `=`, 가장 긴 접두사와 중첩 location, `^~`, 첫 정규식 순서로 nginx와 같이 고릅니다. `proxy_pass`가 있는 `location /pay/`는 `/pay` 요청을 `/pay/`로 301 리다이렉트한다는 것도 반영합니다. `-diff`는 `-f`나 `-sd`의 설정을 변경 전, `-diff`의 파일이나 폴더를 변경 후로 보고, 두 설정의 location과 server_name에서 만든 URL(`/pay/`에서 `/pay`, `/pay/`, `/pay/x` 등)과 `-url`로 준 URL 중 결과가 달라지는 것을 Routing changes 표로 보여줍니다. 같은 이유로 바뀐 URL은 하나로 묶고 개수를 표시하며, `-d`를 붙이면 비교한 모든 URL을 보여줍니다. 실제 nginx 1.27과 결과를 비교해 확인했습니다. `rewrite`, `if`, `try_files`, `error_page`는 따라가지 않고 "not followed"로 표시하며, `listen`의 IP 주소는 비교하지 않습니다.
- **WebtoB 5**: `*NODE`, `*SVRGROUP`, `*SERVER`, `*URI`, `*ALIAS`, `*LOGGING` 등을 읽고 알 수 없는 구역은 그대로 보여줍니다. 속성 이름의 대소문자는 구분하지 않습니다.
- **비밀값**: 비밀번호, 시크릿, 암호화된 값은 출력하지 않고 설정 여부만 `(set, hidden)`으로 표시합니다. JVM 옵션, URL, 속성 목록처럼 긴 값 안에 적힌 `...password=값`, `secret=값`, `://사용자:비밀번호@`, `jdbc:oracle:드라이버:사용자/비밀번호@`는 값만 `(hidden)`으로 가립니다. 이름에 password, secret, pwd가 들어가면 비밀값이 아니어도 가려질 수 있습니다. `secretRequired`, `PassPhraseDialog`처럼 설정 이름일 뿐인 값은 그대로 보입니다. AWS, GitHub, GitLab, Slack, Google API, Stripe, npm, PyPI 토큰은 키 이름과 상관없이 앞 4자만 남기고 `AKIA****`처럼 가립니다(v0.6.19부터). 모든 콘솔 줄이 출력되기 전에 이 규칙을 거칩니다.
- **문자셋**: 설정 파일은 UTF-8로 읽을 수 있으면 UTF-8로, 아니면 실행 환경의 기본 문자셋이나 MS949로 읽습니다.
- **줄 끝**: 출력의 줄 끝은 실행한 OS의 방식을 따릅니다. Windows는 `\r\n`, Linux와 Unix는 `\n`입니다(v0.6.20부터, 이전에는 Linux와 Unix에서도 표의 줄이 `\r\n`으로 끝났습니다).

### 서버 설정 결과를 PDF로

wcs는 서버(Java 5 이상)에서 실행하고, 저장한 출력을 Java 7 이상이 있는 PC로 가져와 PDF로 만듭니다. 서버의 Java가 7 이상이면 서버에서 바로 해도 됩니다.

```sh
# 1. 서버: 결과를 파일로 저장
java -jar appscan.jar wcs -t tomcat -sd /app/tomcat > tomcat.txt
java -jar appscan.jar wcs -t httpd -f /etc/httpd/conf/httpd.conf > httpd.txt

# 2-1. PC: wcs 결과만 PDF로 (하나면 tomcat.pdf, 여러 개면 wcs-report.pdf나 -o로 준 이름)
java -jar appscan.jar wcs-pdf tomcat.txt
java -jar appscan.jar wcs-pdf tomcat.txt httpd.txt -o server-config.pdf

# 2-2. PC: 애플리케이션 분석 보고서(summary.pdf)에 함께 싣기
java -jar appscan.jar -f shop.war --wcs tomcat.txt --wcs httpd.txt

```

- **PDF 내용**: 출력의 `*** 제목 ***`과 표를 PDF 표로 옮깁니다. 값을 바꾸거나 빼지 않습니다.
  - `wcs-pdf`는 표지, 목차(파일이 여러 개일 때), PDF 책갈피를 붙입니다.
  - 칸이 많아 한 줄에 들어가지 않는 표는 두 가지로 처리합니다. 행이 5개 이하면 행과 열을 바꿔 그리고(예: Tomcat Connector는 `port | 8080 | 8443 | 8009`), 행이 많으면 글자를 최소 7pt까지 줄입니다.
  - httpd 지시자 목록은 파일, 범위(`IfModule ...`, `VirtualHost ...`), 지시자, 값의 4칸 표로 정리합니다.
- **애플리케이션 보고서에 실을 때 (`--wcs`)**: `summary.pdf`의 이슈 상세 앞에 `Server Configuration` 절이 생깁니다.
  - 절 첫머리에 애플리케이션이 쓰는 JNDI 이름(`web.xml`의 `resource-ref`, 코드의 `lookup("...")` 문자열)을 서버에 등록된 리소스의 JNDI 이름과 대조한 결과가 나옵니다. 대조하는 칸은 Tomcat `Resource`의 name, WebLogic 8.1 `DataSource`의 JNDI Name, WebLogic 12와 14, WebSphere 8.5 `DataSource`의 jndi, JEUS 7과 8 `DataSource`의 export-name, JEUS 6 `Database`의 Name, WebSphere 6 JNDI 표입니다. 배포 경로처럼 다른 칸에 같은 글자가 있는 것은 등록으로 보지 않습니다.
  - `weblogic.xml`이 앱의 이름을 서버의 이름에 연결해 둔 경우(`resource-description`, `resource-env-description`, `ejb-reference-description`의 `res-ref-name`과 `jndi-name`)에는 표에 `jdbc/Orders -> jdbc/OrdersProd`처럼 앱 이름과 서버 이름을 한 행에 적습니다. WebLogic 설정(`Domain` 절이 있거나 WebLogic 8의 `JNDI Name` 열이 있는 출력)에서는 연결된 이름을 찾고, 다른 서버 설정에서는 앱의 이름을 그대로 찾습니다. 다른 서버는 `weblogic.xml`을 읽지 않기 때문입니다.
  - 찾지 못한 이름은 `찾지 못함`으로 표시되므로, 대상 WAS에 같은 이름으로 등록하거나 애플리케이션의 이름을 바꿉니다. 리소스 표가 없는 설정(웹 서버, JNDI 이름을 출력하지 않는 WebLogic 8과 9 등)만 주면 `확인할 수 없음`으로 표시합니다.
  - `--wcs`를 여러 번 주면 표가 서버별 대조표로 바뀝니다. 행은 JNDI 이름, 열은 서버 설정 파일이고 칸마다 `등록됨`, `없음`, `확인 불가`(그 파일에 리소스 표가 없음)를 적습니다. 운영 노드 여러 대 가운데 한 곳에만 빠진 리소스가 그 행의 `없음`으로 드러나고, 결론 페이지에 "N개는 일부 서버 설정에만 있습니다"가 붙습니다.
  - `lookup("java:comp/env")`처럼 환경 컨텍스트만 찾는 호출과 `lookup("jdbc/" + name)`처럼 실행 중에 이름이 정해지는 호출은 리소스 이름이 아니므로 대조하지 않습니다.
  - 결론 페이지에도 함께 실은 서버 설정과 찾지 못한 이름의 수가 나옵니다.
  - `--wcs`가 없으면 결과는 이전과 같습니다.
- **입력 파일**: UTF-8, 서버의 기본 문자셋, MS949, UTF-16(Windows PowerShell에서 `>`로 저장한 파일)을 읽습니다. 표 앞의 배너와 진행 메시지는 그대로 두어도 됩니다. 손으로 고친 파일에 비밀값이 들어 있어도 PDF에 싣기 전에 다시 가립니다.

## 실행 옵션

### 애플리케이션 분석

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 (옵션 없이 실행해도 나옵니다) |
| `guide` | 옵션 대신 질문에 답해 분석 명령을 만들고 실행. `java -jar appscan.jar guide` ([사용법](#사용법)) |
| `view` | 저장된 결과 폴더를 콘솔에서 읽기 (분석하지 않고 아무것도 쓰지 않음). `java -jar appscan.jar view <결과 폴더> [--print]` ([사용법](#저장된-결과를-콘솔에서-보기-view)) |
| `-f`, `--filename` | 분석할 WAR 파일이나 디렉터리 |
| `-v`, `--verbose` | 출력 상세도 (0 ~ 3) |
| `-d`, `--debug` | 디버그 출력 |
| `--skip:classdecompile` | 클래스 파일 디컴파일 생략 |
| `--skip:nio` | NIO 대신 `java.io`로 파일 목록 읽기 |
| `--skip:jspworking` | 이름이 `__`로 시작하는 클래스 파일 제외 (디렉터리와 war 모두) |
| `--baseline <findings.csv>` | 이전 실행의 `findings.csv`와 비교해 `baseline.csv`를 만들고 PDF 결론 페이지과 이슈 상세에 해소, 잔존, 신규, 미확인을 표시 ([이전 결과와 비교](#이전-결과와-비교)) |
| `--vulndb <all.zip 또는 폴더>` | 내장 데이터 대신 OSV가 배포하는 취약점 데이터로 라이브러리를 대조 ([취약점 데이터 갱신](#취약점-데이터-갱신---vulndb)) |
| `--jsdb <jsrepository.json>` | 내장 데이터 대신 Retire.js 저장소 파일로 JavaScript 라이브러리를 대조 ([JavaScript 데이터 갱신](#javascript-데이터-갱신---jsdb)) |
| `--target tomcat:<버전>` | 이미 정한 대상 서버를 기준으로 점검. `tomcat:9.0`, `tomcat:10.1`, `tomcat:11.0` ([목표 환경 점검](#목표-환경-점검)) |
| `--java <버전>` | 이미 정한 Java 버전(8, 11, 17, 21 등)을 기준으로 점검. `--target` 없이도 쓸 수 있습니다 |
| `--lint naming` | 앱 자체 Java 코드의 이름 규칙(패키지, 클래스, 메소드, 필드, 상수, 변수와 매개변수)도 검사합니다. 기본은 꺼져 있고, 이관 판정(`--target`)과 종료 코드에는 영향이 없습니다 ([이름 규칙 검사](#이름-규칙-검사)) |
| `--fail-on <기준>` | 보고서를 다 쓴 뒤 목표 점검 결과가 기준에 걸리면 종료 코드 5로 끝냅니다. `target-blocker`는 배포 차단이 있을 때, `target-change`는 차단이나 변경 필요(확인하지 못한 항목 포함)가 있을 때, 곧 `Ready`가 아닐 때입니다. `--target`이나 `--java`가 있어야 합니다 ([목표 환경 점검](#목표-환경-점검)) |
| `--wcs <파일>` | 저장한 wcs 출력을 `summary.pdf`에 싣고 앱의 JNDI 이름을 대조. 서버마다 한 번씩 여러 번 줄 수 있습니다 ([PDF로 보기](#서버-설정-결과를-pdf로)) |
| `--encoding <문자셋>` | JSP와 설정 파일(`web.xml`, `.properties`, `.xml` 등)을 읽을 문자셋. 기본은 UTF-8이고, EUC-KR이나 MS949로 저장한 앱이면 `MS949`처럼 Java가 지원하는 이름을 줍니다. 지원하지 않는 이름은 종료 코드 2 |

`--skip:`은 `--skip:classdecompile,nio`처럼 쉼표로 묶을 수 있습니다. 등록되지 않은 옵션이나 `--skip:` 값은 오타일 수 있으므로 종료 코드 2로 끝납니다.

#### 종료 코드

| 코드 | 의미 |
|---|---|
| 0 | 정상 종료 |
| 1 | 입력 파일 없음, WAR 파일 읽기 실패, `--baseline`, `--vulndb`, `--jsdb`, `--wcs` 파일 없음, `guide`의 입력이 답을 다 받기 전에 끝남 |
| 2 | 옵션 오류 (`-f` 누락, 옵션 값 누락, `-v` 범위 오류, 모르는 옵션이나 `--skip:` 값, 지원하지 않는 `--encoding` 문자셋, `--baseline` 파일이 findings.csv가 아님(헤더의 열 이름이나 순서가 다른 경우도 포함), `guide`에 옵션을 붙임, `--vulndb` 파일에 OSV 권고가 없음, `--jsdb` 파일이 Retire.js 저장소가 아님, `--wcs` 파일에 wcs 결과(제목이나 표)가 없음) |
| 3 | 보고서 생성 완료, 일부 분석 실패 |
| 4 | 결과 파일(로그, `summary.pdf`) 작성 실패 |
| 5 | `--fail-on`으로 정한 기준에 목표 점검 결과가 걸림 (보고서는 모두 쓴 뒤입니다. 3이나 4와 겹치면 3, 4가 먼저 나옵니다) |

### 서버 설정 분석 (wcs)

`java -jar appscan.jar wcs` 뒤에 적습니다.

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-t`, `--type` | 제품 종류 ([지원 제품](#서버-설정-분석-지원-제품) 표, 기본 `httpd`) |
| `-f`, `--filename` | 설정 파일 경로 (httpd, nginx, tomcat, jus7, webtob5, wls12) |
| `-sd`, `--serverdirectory` | 서버, 도메인, 프로파일 디렉터리 |
| `-home`, `--homedirectory` | Tomcat의 `CATALINA_HOME`이 `CATALINA_BASE`(`-sd`)와 다를 때 설치 디렉터리 |
| `-env`, `--envfile` | httpd의 `${변수}` 값을 정하는 시작 스크립트 파일(`env.sh`, `envvars`, `env.bat`). 없으면 자동으로 찾습니다 |
| `-p`, `--pid` | 이 서버의 프로세스 ID. 결과 끝에 Local process snapshot 표(상태, 경과 시간, CPU 사용률, RSS)를 붙이고, wls8, wls9, wsp6은 JVM 옵션, 메모리, APM 정보도 읽습니다. PID가 없거나 읽을 권한이 없으면 경고하고 설정 분석 결과는 그대로 보여줍니다 |
| `--host-info` | 결과 앞에 이 서버의 사양(Local host 표)을 붙입니다 |
| `-url`, `--url` | nginx: 이 URL이 가는 server, location, 결과. 여러 번 줄 수 있습니다 (`http://host/path`, `https://host:8443/path`, `/path`) |
| `-diff`, `--diff` | nginx: 변경 후 설정 파일이나 폴더. `-f`, `-sd`의 설정과 비교해 결과가 달라지는 URL을 보여줍니다 |
| `-o`, `--output` | 콘솔에 출력 (기본 동작과 같아 생략해도 됩니다) |
| `-twk`, `--tablewidthkey` / `-twv`, `--tablewidthvalue` | 표의 키 칸, 값 칸 너비 (기본 40, 70) |
| `-d`, `--debug` | 디버그 로그 |

`-url`과 `-diff`를 nginx가 아닌 제품에 주면 종료 코드 `2`, `-diff` 경로가 없으면 종료 코드 `1`로 끝납니다. `-ws`, `-wp`(웹 서버로 결과 보기)는 비활성화되어 있어 지정하면 오류로 종료합니다. 알 수 없는 옵션이나 제품, 누락된 옵션 값, 잘못된 PID와 표 너비는 종료 코드 `2`로 알려줍니다. `-f`나 `-sd`로 준 경로가 없으면 종료 코드 `1`, 경로를 생략해 묻는 제품(httpd의 `-f`, wls8 등의 `-sd`)에서는 `q`(또는 `quit`)로 종료 코드 `0`으로 끝낼 수 있고, 따옴표째 붙여 넣은 경로는 따옴표를 벗겨 받으며, 입력이 끊기면(파이프, 스크립트) 종료 코드 `1`로 끝납니다. nginx와 tomcat처럼 경로 옵션이 없으면 묻지 않고 종료 코드 `2`입니다. PID와 표 너비에는 양의 정수를 지정합니다. `-`로 시작하는 상대 파일 경로에는 `./`를 붙입니다.

### 서버 설정 결과 PDF (wcs-pdf)

`java -jar appscan.jar wcs-pdf [-o <PDF 파일>] <wcs 출력 파일> [<wcs 출력 파일> ...]`

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-o`, `--output` | 만들 PDF 파일. 기본은 입력이 하나면 같은 폴더의 `<입력 이름>.pdf`, 여러 개면 현재 폴더의 `wcs-report.pdf` |

종료 코드는 `0` 정상, `1` 입력 파일 없음이나 읽기 실패, `2` 옵션 오류나 wcs 결과(제목이나 표)가 없는 파일(오류만 찍힌 실행 결과 등), `4` PDF 작성 실패입니다. 같은 이름의 PDF가 있으면 바꿔 씁니다.

## 결과

### 애플리케이션 분석

실행한 위치의 `data/<밀리초 시각>_<이름>/` 폴더에 만들어집니다. `<이름>`은 입력 경로의 마지막 요소입니다(`shop/`, `./shop`, `/u01/apps/shop` 모두 `shop`).

| 파일 | 내용 |
|---|---|
| `summary.pdf` | 요약 보고서 (한글, 폰트 임베딩). 표지(앱 이름, 보고서 제목, 분석 일시와 데이터 기준일) 다음 [결론 페이지](#pdf-결론-페이지와-이슈-상세)에 결론 한 줄과 근거, 판정 범위, 숫자 네 개(이관 검토, 코드와 설정 보안 검토, 취약한 라이브러리, 분석 실패), 먼저 할 일, 먼저 열어볼 파일(상세 위치로 가는 링크). 다음 장에 판정, 분석 상태, 파일 유형별 분석 범위 표, 이어서 번호 붙은 절(절마다 새 페이지)과 이슈 상세(최대 300건). 이슈 상세는 이관 작업(`Issue Detail: Migration`)과 보안 항목(`Issue Detail: Security`)으로 나누고, 규칙마다 조치를 한 번 적은 뒤 위치(파일:줄)와 근거를 파일 순서로 나열합니다. 보안 상세의 취약한 라이브러리는 jar마다 한 행(라이브러리, 심각도별 CVE, 조치)으로 묶습니다(`findings.csv`에는 행마다 조치까지 있습니다). `--wcs`를 주면 이슈 상세 앞에 `Server Configuration` 절(JNDI 이름 대조와 서버 설정 표)이 들어갑니다 |
| `summary.log` | 요약 표 (텍스트) |
| `summary.json` | 한 번의 분석 결과를 고정된 필드로 담은 파일. 여러 앱의 이관 현황을 PDF를 열지 않고 모을 때 씁니다([summary.json](#summaryjson)) |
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

#### PDF 결론 페이지와 이슈 상세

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

#### 이전 결과와 비교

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
- `unverified`(미확인): 이전에 있었지만 이번 실행이 그 파일을 분석하지 못해 해소 여부를 알 수 없는 항목입니다. `--skip:classdecompile`로 클래스를 건너뛰었거나 디컴파일에 실패한 클래스가 있으면 클래스 항목이, 읽지 못한 JSP나 설정 파일, 열지 못한 폴더(권한 없음 등)와 심볼릭 링크로 바뀐 폴더 아래의 모든 파일, 분석하지 못한 web.xml이나 weblogic.xml, `--skip:jspworking`으로 뺀 파일의 항목이 여기에 들어갑니다. 분석을 생략한 것이 해소로 보이지 않게 하기 위해서입니다.
- PDF 결론 페이지에 해소, 잔존, 신규, 미확인 수가 나오고, 신규가 있으면 "먼저 할 일" 맨 앞(실제 공격 확인 취약점 다음)에 규칙별로 들어갑니다. 미확인이 있으면 줄어든 건수를 해소로 읽지 말라는 안내가 붙습니다.
- 이슈 상세의 규칙 제목에 그 규칙의 이전 대비 수가, 표의 "이전 대비" 열에 행마다 신규나 잔존이 나옵니다(신규와 미확인은 주황색). 이번에 하나도 남지 않은 규칙은 절 끝 "이번 실행에서 사라진 규칙"에 나옵니다. 판정 페이지에는 규칙별 표가 있습니다.
- 비교는 종료 코드에 영향을 주지 않습니다.
- 근거 문장은 버전마다 달라질 수 있으므로 같은 버전의 appscan으로 만든 `findings.csv`와 비교하는 것이 정확합니다.

#### 분석 상태

요약 표 마지막 줄의 `Analysis`는 `Complete`, `Partial (classes skipped)`, `Incomplete (n)` 중 하나입니다. `Incomplete`면 일부를 분석하지 못한 것이고, 그 이유가 표 아래 `[Incomplete]`로 나옵니다. PDF 결론 페이지에도 같은 내용이 들어갑니다. 요약 표의 `Java Class : Analyzed`, `Failed`, `Skipped`로 클래스 중 몇 개를 실제로 분석했는지 볼 수 있습니다.

- JSP나 설정 파일(`.properties`, `.xml`)을 읽지 못하면(권한 없음 등) 그 파일만 건너뛰고 나머지는 분석합니다. 경로와 사유를 `[Incomplete]`에 남기고 종료 코드 3으로 끝납니다. 요약 표의 `JSP : Failed`, `Configuration : Failed`에 개수가 나옵니다. 한 파일이 8 MiB 문자를 넘어도 같은 방식으로 읽기 실패로 셉니다.
- JSP와 설정 파일은 기본으로 UTF-8로 읽습니다. v0.6.25까지는 실행한 PC의 기본 문자셋으로 읽었으므로, 한국어 Windows에서 EUC-KR이나 MS949로 저장한 앱을 분석하던 경우에는 `--encoding MS949`를 줍니다. 주지 않으면 한글이 깨진 문자로 읽히지만 오류로 나오지는 않습니다.
- 디렉터리 안의 심볼릭 링크는 경로만 세고 링크가 가리키는 파일이나 폴더는 읽지 않습니다. 앱 밖의 파일을 분석해 결과에 남기지 않기 위해서입니다. `--baseline`으로 비교하면 링크 아래에 있던 이전 항목은 해소가 아니라 미확인으로 나옵니다.
- 폴더를 열지 못하면(권한 없음 등) 그 폴더만 건너뛰고 나머지 폴더는 계속 읽습니다. 경로와 사유를 `[Incomplete]`와 표준 오류에 남기고 종료 코드 3으로 끝나며, `--baseline`에서는 그 폴더 아래의 이전 항목을 해소가 아니라 미확인으로 둡니다.
- PDF 결론 페이지 다음 장의 분석 범위 표에 JSP, 클래스, 설정 파일, jar별로(JavaScript 파일과 키 파일이 있으면 그 행도) 찾은 수, 분석한 수, 생략한 수, 실패한 수와 무엇을 보는지(jar는 이름, MANIFEST, pom.properties와 모든 클래스 머리의 Java 버전까지)를 적습니다. 이슈가 0건일 때 실제로 몇 개 파일을 검사했는지 여기서 확인합니다.
- web.xml이나 weblogic.xml이 올바른 XML이 아니면 그 파일을 건너뛰고, 권장 서버를 `Undetermined`로 둡니다. weblogic.xml이면 Session Cluster도 `Unknown`입니다.
- 클래스 파일을 디컴파일하지 못하면 그 개수를 표시합니다. 그 클래스의 import와 IP는 집계에서 빠집니다.
- web.xml이 없는 경우(Servlet 3.0 이상에서는 정상일 수 있음)와 `--skip:classdecompile`로 디컴파일을 건너뛴 경우는 실패가 아니라 `[Note]`로 표시합니다. 건너뛴 경우 `Analysis`는 `Partial`입니다.
- 클래스를 건너뛰었거나 디컴파일하지 못한 클래스가 있으면, 보고서 문장은 "없다" 대신 "분석한 범위에서 발견되지 않았다"고 쓰고 빠진 클래스 수를 함께 적습니다.
- 하드코딩된 IP는 IP가 나온 파일 수(프로퍼티, JSP, 클래스별), 서로 다른 IP 수, 전체 출현 횟수를 따로 셉니다. 한 줄에 IP가 여러 개 있으면 모두 셉니다.

#### 분석 항목

- **파일 구성**: 확장자별 파일 수, JSP와 클래스 수, 심볼릭 링크 수
- **현재 서버(AS-IS)**: 서버 전용 설정 파일로 정합니다. `WEB-INF/weblogic.xml`이 있으면 WebLogic, `ibm-web-bnd`나 `ibm-web-ext`(`.xmi`, `.xml`)가 있으면 WebSphere, 둘 다 없으면 `Unknown`. 권장 서버(TO-BE)는 이와 별개로 코드가 무엇에 기대는지로 정합니다([Tomcat 배포 가능 여부](#tomcat-배포-가능-여부))
- **web.xml**: Servlet 스펙 버전, 그리고 context-param, listener, taglib, servlet, servlet-mapping, filter, filter-mapping, ejb-local-ref, mime-mapping, persistence-context-ref, resource-env-ref, resource-ref의 개수와 내용
- **weblogic.xml**: session-descriptor, servlet-descriptor, jsp-descriptor, charset-params, context-root. 세션 저장소(`PersistentStoreType` 또는 `persistent-store-type`)가 `replicated_if_clustered`면 클러스터 세션 복제를 쓰는 것으로 봅니다. `<wls:context-root>`처럼 네임스페이스 접두사가 붙은 요소도 읽습니다.
- **JSP**: `<%@ page %>`의 `import`, `contentType`, `pageEncoding` 값, 하드코딩된 IP. 페이지(`.jsp`, `.jspx`)뿐 아니라 여러 화면이 포함하는 조각(`.jspf`)과 태그 파일(`.tag`, `.tagx`)도 같은 방식으로 읽어, 공통 파일에만 있는 이슈도 그 파일의 줄 번호로 한 번씩 보고합니다. 요약의 JSP 수에도 들어갑니다. war와 압축을 푼 폴더가 같은 파일을 읽습니다.
- **클래스**: procyon으로 디컴파일한 뒤 import한 클래스와 IP를 JSP와 같은 방식으로 찾고, 이슈 규칙을 적용. 디렉터리와 war는 같은 설정으로 디컴파일하므로 같은 앱이면 같은 결과가 나옵니다. 내부 클래스는 바깥 클래스의 소스에 포함되므로 따로 세지 않습니다.
- **WebLogic이 미리 컴파일한 JSP**: `WEB-INF/classes/jsp_servlet` 아래 클래스는 JSP에서 생성된 WebLogic 전용 코드라서 Java Class 수에 넣지 않고 디컴파일하지도 않습니다. 요약 표의 `File Count : WebLogic precompiled JSP`에 개수가 나오고, 이슈 하나로 정리합니다. JSP 원본이 함께 있으면 지우면 되고, 원본 없이 이 클래스만 있으면 Tomcat에서 실행할 수 없으므로 권장 서버를 WebLogic으로 둡니다.
- **JavaScript**: 모든 `.js` 파일과 jar의 `META-INF/resources/` 아래 `.js`에서 라이브러리와 버전을 식별합니다([보안 점검](#보안-점검))
- **키 파일**: `.pem`, `.key`, `.jks`, `.p12` 같은 키 파일과 키 저장소에 개인키가 들었는지 봅니다([보안 점검](#보안-점검))
- **jar**: `WEB-INF/lib`의 jar마다 `MANIFEST.MF`의 `Specification-Title`, `Implementation-Title`, `Extension-Name` 순서로 설명을 읽습니다. Gauce, OZ Report, MiPlatform, ActiveMQ와 모니터링 에이전트 Scouter, Jennifer는 따로 표시합니다.
- **설정 파일**: 애플리케이션 안의 모든 `.properties`, `.xml`, `.yml`, `.yaml`, `.ini` 파일에서 IP와 이슈 규칙을 찾습니다. YAML은 들여쓰기로 된 키를 이어 붙여(`app:` 아래 `partner:` 아래 `url:`은 `app.partner.url`) 그 키를 읽는 코드를 찾는 데 씁니다.

##### 접근 제한과 세션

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

##### 애플리케이션 구조

디컴파일한 클래스와 JSP로 애플리케이션 자체의 구조를 정리해 PDF의 `Application Structure` 절과 `structure.csv`에 넣습니다. 이관 작업과 보안 이슈가 어느 패키지에 몰려 있는지 보는 용도입니다.

- IDE의 패키지 탐색기처럼 패키지(▣)와 클래스(○), JSP 폴더(▣)와 JSP 파일(◇)을 계층 트리로 보여 줍니다. 모든 패키지가 같은 접두사(`io.sarc.tour` 등)로 시작하면 그 접두사를 맨 위 노드로 둡니다.
- 패키지와 폴더 행에는 그 아래 전체의 파일 수, 이관 이슈 수, 보안 이슈 수(코드 규칙만, 라이브러리 제외)를, 클래스 행에는 역할과 그 클래스의 이슈 수를 적습니다. 이슈가 어느 클래스에 몰려 있는지 바로 보입니다.
- 클래스와 JSP가 300개를 넘으면 PDF에는 패키지와 폴더까지만 싣고, 전체는 `structure.csv`에 둡니다. `structure.csv`의 `uses` 열에 패키지마다 import하는 애플리케이션의 다른 패키지가 있습니다.
- 역할은 어노테이션과 클래스 이름으로 나눕니다. Controller(`@Controller`, `@RestController`, Struts Action), Servlet, Filter(필터, 리스너, 인터셉터), Service(`@Service`, `*Service`), Repository(`@Repository`, `@Mapper`, `*Dao`, `*Mapper`), Entity(`@Entity`), DTO(`*Dto`, `*VO`), Config(`@Configuration`, `@SpringBootApplication`), Component(`@Component`), 그 밖은 Other입니다.

##### 이슈 규칙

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

이 파일들은 서버가 읽는 자리인 `WEB-INF` 바로 아래에 있을 때만 봅니다. `WEB-INF/examples/ibm-web-bnd.xml` 같은 예제 사본은 이 앱의 배포 설정이 아니므로 현재 서버 판정에 쓰지 않습니다. `struts-config.xml`만 `WEB-INF` 아래 하위 폴더에 있어도 봅니다. 폴더 입력과 WAR 입력의 결과가 같습니다.

JSP와 클래스가 서버 전용 패키지의 타입을 import하면 그 서버의 전용 타입 참조로 남깁니다. WebLogic은 `weblogic.`, JBoss는 `jboss.`(Weld, JBoss Logging, RESTEasy, Netty 3, Jandex처럼 `WEB-INF/lib`에 넣어 어느 서버에서나 쓰는 `org.jboss` 라이브러리는 제외), WebSphere는 `com.ibm.websphere.`, `com.ibm.ws.`, `com.ibm.wsspi.`, `com.ibm.ejs.`, `com.ibm.isclite.`입니다(IBM JDK의 `com.ibm.jvm`이나 DB2 드라이버의 `com.ibm.db2`는 해당하지 않습니다). web.xml의 `servlet-class`, `filter-class`, `listener-class`가 이 패키지의 클래스를 가리키는 경우도 같습니다. 앱은 import하지 않고 서버가 클래스를 제공하는 경우(WebLogic의 `HttpClusterServlet`, WebSphere의 서블릿과 필터)라서 import 규칙으로는 보이지 않기 때문입니다.

import한 클래스는 JMS, EJB, JSF, JTA, JPA, StAX, JAX-WS, JAX-RS, Apache CXF, WebSocket, JCE별로 개수를 세고, 폐기된 Oracle JDBC 패키지도 표시합니다.

실행 가능한 Spring Boot WAR의 맨 위에 있는 `org/springframework/boot/loader/` 클래스는 앱 코드가 아니라 Spring Boot가 넣은 실행 로더라서 이슈 규칙을 적용하지 않습니다.

이슈의 권장 조치는 유형마다 정해 둔 문장으로, 끝나면 무엇을 확인하면 되는지(예: JNDI lookup이면 "대상 WAS에 같은 이름으로 리소스를 등록하고 배포 후 조회 성공 확인")를 적습니다. `findings.csv`의 신뢰도는 실제 이관 작업일 가능성입니다. 문자열 `EJB`만 일치한 경우는 `low`로, 실제 lookup 호출이나 EJB 사용과 구분됩니다.

##### 클래스 충돌

어느 클래스가 로드되는지는 서버의 클래스 로더가 정합니다. Tomcat은 `WEB-INF/classes`를 `WEB-INF/lib`의 jar보다 먼저 읽고, jar끼리는 읽는 순서를 정해 두지 않습니다. WebLogic(`prefer-web-inf-classes`)이나 WebSphere(클래스 로더 순서 PARENT_LAST)에서 설정으로 맞춰 두었던 순서가 Tomcat에서는 달라질 수 있어서, 같은 이름의 클래스가 여러 곳에 있으면 이관 후 다른 클래스가 쓰일 수 있습니다.

- 입력(WAR나 디렉터리) 루트의 `WEB-INF/classes`와 `WEB-INF/lib`에 바로 들어 있는 jar의 클래스 이름을 모읍니다. `examples/WEB-INF/lib`처럼 다른 앱의 폴더는 이 앱의 클래스 경로가 아니므로 보지 않습니다. jar 안의 항목은 CRC와 크기로 비교하므로 jar를 다시 풀지 않습니다. `module-info`, `package-info`, `META-INF/versions/`의 클래스, `WEB-INF/lib` 밖의 jar(애플릿, 클라이언트 jar, `WEB-INF/eclipse/plugins` 같은 OSGi 번들)는 웹 앱이 로드하지 않으므로 뺍니다.
- 내용까지 같으면 어디서 로드되든 같으므로 `duplicate_classes.csv`에만 남깁니다.
- 내용이 다르면 놓인 곳의 조합마다 한 건으로 `CLASS-CONFLICT`(이관 항목)에 올립니다. 근거에 두 경로, 식별한 Maven 좌표, 클래스 수와 예시 이름을 적고, 같은 라이브러리의 두 버전이면 그렇다고 적습니다(예: `commons-logging` 1.2와 1.3.4).
- `commons-logging`과 그것을 대신하는 `jcl-over-slf4j`나 `spring-jcl`, `aopalliance`와 그 클래스를 담은 `spring-aop`, 같은 표준 API의 다른 배포판(`geronimo-*_spec`와 `jakarta.*-api`)처럼 알려진 조합은 어느 쪽을 빼면 되는지 권장 조치에 적습니다.

##### 접속 정보 마스킹

검출은 원문으로 하지만, `issue.log`, `findings.csv`, PDF, 디버그 출력에 쓰는 근거에서는 접속 정보를 `****`로 바꿉니다.

- 이름이 password, passwd, pass, pwd, pw, secret, token, api key, access key, private key, credential로 끝나는 설정의 값 (`db.password=...`, `password: ...`, `password="..."`, URL 쿼리와 JDBC 옵션의 `password=...`)
- `<password>...</password>`, `<property name="password" value="..."/>`
- URL의 사용자 정보 (`http://user:****@host`), Oracle URL의 비밀번호 (`jdbc:oracle:thin:scott/****@db`, `oci` 등 다른 드라이버도 같음)
- `DriverManager.getConnection(url, "user", "...")`의 비밀번호 인자
- 형식이 알려진 토큰(AWS 액세스 키 ID, GitHub, GitLab, Slack, Google API, Stripe, npm, PyPI 토큰, Slack 웹훅 주소)은 앞 4자만 남기고 `****`로 바꿉니다(`AKIA****`). 어느 규칙의 근거에 들어가든 같습니다.

- `webxml.log`의 context-param과 init-param 표처럼 이름과 값을 따로 쓰는 곳에서는, 이름이 위 규칙에 맞으면(`db.password`) 값 전체를 `****`로 바꾸고, 아니면 값 안의 URL 비밀번호와 토큰을 같은 규칙으로 바꿉니다.
- 콘솔의 진행 메시지(`analyzing WEB-INF/weblogic.xml ...`)에는 파일 경로만 나옵니다. v0.6.26까지는 WAR를 분석하면 이 줄에 `weblogic.xml`의 원문(주석 포함)이 그대로 찍혔습니다. CI 로그 등에 남은 이전 출력이 있으면 확인하십시오.
- 디버그 출력(`-d`)은 읽은 파일의 내용을 찍지 않고 파일 이름, 요소 이름, 길이만 찍습니다. jar의 `MANIFEST.MF`도 원문 대신 jar 경로와 식별한 이름만 찍습니다. 이름과 떨어진 값은 비밀번호인지 알 수 없기 때문입니다. 나머지 디버그 줄도 위 규칙을 거칩니다.

정해진 형태만 바꾸므로, 다른 이름의 변수에 든 비밀번호는 그대로 남을 수 있습니다. 보고서를 밖으로 보내기 전에 확인하십시오.

##### 보안 점검

보안 도구가 없는 환경에서도 이관하면서 같이 고칠 보안 문제를 찾도록, 라이브러리 취약점(jar와 JavaScript), 코드와 설정의 취약 패턴, 요청값의 흐름, 배포물에 남은 키를 봅니다. 결과는 PDF의 `Security` 절과 결론 페이지 요약, `findings.csv`의 `SEC-` 규칙, `libraries.csv`, `javascript.csv`에 나옵니다. `--baseline`으로 해소 여부도 다른 이슈처럼 추적됩니다. 보안 항목은 권장 서버 판정에는 영향을 주지 않습니다.

**라이브러리 취약점.** 공개 취약점 데이터(GitHub Advisory Database의 Maven 권고, OSV 형식)와 오프라인으로 대조합니다. 기본은 jar에 넣어 둔 데이터(이 버전은 2026-12-13 기준 7,219건)이고, `--vulndb`로 더 최신 데이터를 지정할 수 있습니다([취약점 데이터 갱신](#취약점-데이터-갱신---vulndb)). 네트워크에 접속하지 않으므로 폐쇄망에서도 됩니다.

- jar의 `META-INF/maven/.../pom.properties`에서 정확한 좌표를 읽습니다. 여러 라이브러리를 합친(shaded) jar는 들어 있는 것을 모두 봅니다.
- `pom.properties`가 없으면 파일 이름(`commons-collections-3.2.1.jar`, `name_1.2.3.jar`)으로, 이름에 버전이 없으면 MANIFEST의 버전으로 식별합니다. OSGi 번들 이름(`org.springframework.web-3.0.5.RELEASE.jar`는 `org.springframework:spring-web`)과 WebLogic이 다시 묶은 jar(`com.bea.core.apache.log4j_1.2.13.jar`는 `log4j:log4j`)도 알아봅니다. 이름만으로는 틀릴 수 있어서 데이터에 있는 이름으로만 정하고, 권장 조치에 "실제 라이브러리와 버전이 맞는지 먼저 확인"을 붙입니다. `libraries.csv`의 `note`에 식별하지 못한 이유(이름에 버전 없음, 이 이름의 권고 없음, 여러 그룹에 같은 이름)가 나옵니다. 취약점 데이터에 이름이 없어도, 이름이 정해진 계열(Spring 핵심 모듈, Spring Boot, Security, Data, Batch, Cloud 등, iBATIS, MyBatis-Spring, `tomcat-embed-*`)은 좌표를 정합니다.
- CRITICAL과 HIGH는 취약점마다 한 행, MODERATE와 LOW는 jar마다 한 행으로 묶습니다.
- 권장 버전은 수정 버전을 따라 올라가며 데이터 기준 알려진 취약점이 더 없는 가장 낮은 버전입니다. 수정 버전이 없는 취약점이 남으면 그렇다고 적습니다.
- 권장 조치에는 라이브러리 이름, 현재 버전, 권장 버전, 데이터 기준일을 함께 적습니다(예: "logback-core: 현재 1.2.3. 1.5.34 이상으로 올리고(취약점 데이터 2026-12-13 기준 알려진 취약점이 없는 가장 낮은 버전), ..."). 앞자리 버전이 바뀌면 API와 설정 변경을 확인하라고 덧붙입니다. 근거는 행마다 CVE 번호(없으면 GHSA ID)입니다.
- `Security` 절의 jar 수는 실제 jar 파일 수이고, 식별한 라이브러리 수는 따로 적습니다. 여러 라이브러리를 합친 jar는 하나의 jar에서 라이브러리가 여럿 나옵니다.
- Spring Boot를 쓰는 앱이면, 권장 버전은 그 라이브러리 하나만 본 최소 수정 버전이므로 jar를 하나씩 올리기보다 Spring Boot 버전을 올려 Boot가 관리하는 의존 버전을 함께 맞추는 방법을 먼저 검토하라고 안내합니다(PDF는 보안 상세 머리에 한 번, `findings.csv`는 행마다).
- PDF 결론 페이지, `Security` 절, 보안 이슈 상세에 데이터 출처(jar 내장 또는 `--vulndb` 경로)와 기준일을 적습니다. 기준일이 90일을 넘으면 `--vulndb`로 갱신하라는 안내가 붙습니다.
- **실제 공격 확인(KEV).** 미국 CISA가 실제 공격에 쓰인 것으로 확인한 취약점 목록(Known Exploited Vulnerabilities, 이 버전은 2026-12-11 기준 1,826건)에 있는 CVE는 권장 조치 앞에 "실제 공격에 쓰인 것이 확인된 취약점입니다(CISA KEV, 등록일). 가장 먼저 처리."를 붙이고, PDF 결론 페이지과 `Security` 표의 `KEV` 열에 표시합니다. 표는 KEV가 있는 라이브러리부터 보여 줍니다. 랜섬웨어에 쓰인 것으로 알려진 경우도 적습니다.
- **지원 종료(`SEC-EOL-LIB`).** Spring Boot, Spring Framework, Spring Security, Log4j, Hibernate ORM, Struts, Tomcat, Jetty, Camel, Quarkus는 [endoflife.date](https://endoflife.date)의 지원 주기와 대조해(이 버전은 2026-12-15 기준), 지원이 끝난 주기(예: Spring Boot 2.2, 2020-10-16 종료)를 제품과 주기마다 한 건으로 알립니다. 지금 알려진 취약점이 없어도 새 취약점의 수정 버전이 나오지 않기 때문입니다. 권장 조치에 지원 중인 가장 낮은 주기와 그 최신 버전을 적습니다. endoflife.date 목록의 가장 오래된 주기보다 오래된 버전(예: Spring 2.5)도 지원 종료로 봅니다. endoflife.date에 없지만 공식적으로 끝난 프로젝트(Apache iBATIS, Commons HttpClient 3, Codehaus XFire)는 appscan이 따로 근거와 대체 제품을 적어 알립니다.

###### 취약점 데이터 갱신 (`--vulndb`)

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
[...] vulnerability data : OSV Maven advisories (GitHub Advisory Database, CC-BY 4.0) snapshot 2026-12-13, 7219 advisories, 13366 rows, from vulndb/all.zip
[...] exploited (KEV)    : CISA Known Exploited Vulnerabilities catalog 2026.12.11 (released 2026-12-11), 1826 CVEs, from vulndb/known_exploited_vulnerabilities.json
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
- [Retire.js](https://github.com/RetireJS/retire.js)의 저장소 데이터(80개 라이브러리, 이 버전은 2026-12-15 기준)로 식별하고 대조합니다. 식별은 데이터에 적힌 방법대로 파일 해시(SHA-1), 파일 내용(머리 주석이나 코드의 버전 문자열), 파일 이름, 경로 순서로 합니다. 이름을 바꾼 파일(`lib.js`)도 내용으로 찾고, 여러 라이브러리를 합친 번들에서도 버전 문자열이 남아 있으면 찾습니다. 근거에 어떤 방법으로 식별했는지 적고, 파일 이름이나 경로로만 식별했으면 실제 버전을 먼저 확인하라고 덧붙입니다.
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

###### JavaScript 데이터 갱신 (`--jsdb`)

jar에 넣은 Retire.js 데이터도 그 버전을 만든 날 기준입니다. 최신 데이터로 대조하려면 인터넷이 되는 PC에서 Retire.js 저장소 파일 하나를 받아 옮긴 뒤 `--jsdb`로 지정합니다.

```sh
curl -O https://raw.githubusercontent.com/RetireJS/retire.js/master/repository/jsrepository.json
java -jar appscan.jar -f /u01/apps/shop.war --jsdb jsrepository.json
```

- 실행 로그 앞부분의 `javascript data` 줄과 PDF 분석 범위 표의 JavaScript 행에 데이터와 기준일이 나옵니다. 받은 파일의 기준일은 파일의 수정 시각입니다.
- 파일이 없으면 종료 코드 1, Retire.js 저장소 형식이 아니면 종료 코드 2로 끝납니다. 취약점 목록(`vulnerabilities`)과 Java로 쓸 수 있는 식별 규칙(`extractors`)을 가진 라이브러리 항목이 하나도 없으면 형식이 아닌 것으로 봅니다.
- 데이터의 라이선스는 Apache License 2.0입니다.

##### SBOM

`bom.cdx.json`은 이 앱의 라이브러리 목록을 [CycloneDX](https://cyclonedx.org) 1.5 JSON으로 적은 것입니다. 로컬 파일만으로 만들고 취약점 데이터를 갱신하는 일과는 따로입니다.

- `WEB-INF/lib`의 jar마다 하나씩 넣습니다. Maven 좌표를 식별했으면 group, name, version과 패키지 URL(`pkg:maven/...`)을, 식별하지 못한 사내 jar는 파일 이름을 넣습니다. 모든 jar에 SHA-1과 SHA-256, WAR 안의 경로(`appscan:path`), 식별 방법, 컴파일 Java 버전, 지원 주기를 넣습니다. 같은 이름의 jar가 다음 납품본에서 바뀌었는지 해시로 확인할 수 있습니다.
- 구성요소는 파일마다 하나이고 해시는 그 파일의 것입니다. 여러 라이브러리를 합친 jar(`pom.properties`가 여럿인 shaded jar)는 jar 자체를 구성요소로 넣어 해시를 한 번 적고, 안에서 식별한 Maven 좌표는 해시 없이 그 아래 구성요소(`components`)로 넣습니다. jar의 해시는 그 안의 어느 라이브러리의 공개 체크섬과도 다르기 때문입니다. `dependencies`에 jar와 안의 라이브러리 관계를 적습니다.
- JavaScript 라이브러리도 파일마다 넣습니다(`appscan:language`가 `JavaScript`). 여러 라이브러리가 든 번들 파일도 jar와 같은 방식입니다.
- jar에서 찾은 취약점은 `vulnerabilities`에 CVE(없으면 GHSA ID), 심각도, 수정 버전, 실제 공격 확인 여부, 데이터 기준일과 함께 넣습니다.

##### 두 납품본의 라이브러리 비교 (bom-diff)

`java -jar appscan.jar bom-diff [-o <CSV 파일>] <이전 bom.cdx.json> <현재 bom.cdx.json>`

두 번의 분석이 남긴 `bom.cdx.json`만 읽으므로 WAR를 다시 분석하지 않습니다(오프라인, Java 7 이상). 각 파일의 경로(`appscan:path`)와 SHA-256로 다음을 가려 냅니다.

| 구분 | 뜻 |
|---|---|
| `content changed` | 경로와 버전이 같은데 SHA-256이 다름. 버전 표기가 부정확한 사내 jar를 바꿔 넣은 경우를 찾습니다 |
| `version changed` | 같은 라이브러리의 버전이 다름. 파일 이름에 버전이 들어 있어 경로가 바뀐 경우도 여기에 나옵니다 |
| `removed`, `added` | 이전에만 있거나 현재에만 있는 파일 |
| `path changed` | 버전과 내용은 같고 경로만 다름(폴더를 옮김) |

같은 경로의 파일을 먼저 짝지은 뒤, 남은 것은 같은 라이브러리(Maven 좌표, 없으면 이름)끼리 하나씩 짝짓습니다. `-o`를 주면 `change, library, old_path, old_version, old_sha256, new_path, new_version, new_sha256` 열의 CSV도 씁니다(`findings.csv`와 같은 형식: UTF-8 BOM, CRLF, `=`나 `+`로 시작하는 값은 앞에 `'`를 붙여 스프레드시트가 수식으로 실행하지 않게 함). 여러 라이브러리를 합친 jar 안의 라이브러리는 그 jar 파일의 일부로 보고 jar 단위로 비교합니다. 종료 코드는 `0` 비교를 마침(변경이 있어도 0), `1` 파일 없음, `2` 옵션 오류나 appscan이 쓴 `bom.cdx.json`이 아님, `4` CSV 작성 실패입니다.

##### Tomcat 배포 가능 여부

보고서는 권장 서버를 "Apache Tomcat", "Java EE Compliant", "WebLogic", "WebSphere", "JBoss" 중 하나로 정합니다. 현재 서버(AS-IS)는 설정 파일로 정하지만, 권장 서버는 코드가 실제로 쓰는 서버 전용 API와 Java EE 기능으로 정합니다. 그래서 weblogic.xml만 있고 WebLogic API를 쓰지 않는 앱은 현재 서버가 WebLogic이어도 권장 서버가 Tomcat일 수 있고, 이때 weblogic.xml의 설정은 이슈로 남아 옮길 작업이 됩니다. web.xml이나 weblogic.xml을 분석하지 못했으면 판정하지 않고 "Undetermined"로 둡니다. Tomcat으로 판정될 상황인데 클래스를 건너뛰었거나 디컴파일하지 못한 클래스가 있으면 "Review Needed"로 둡니다. Tomcat 판정은 Java EE 사용 흔적이 없다는 데 근거하므로, 클래스가 빠지면 그 근거가 성립하지 않기 때문입니다.

1. WebLogic 전용 타입을 import하거나 WebLogic 전용 어노테이션을 쓰거나, JSP가 원본 없이 WebLogic이 컴파일한 클래스로만 있으면 "WebLogic". 코드를 고치기 전에는 다른 서버에서 실행되지 않기 때문입니다. WebSphere 전용 타입이면 "WebSphere", JBoss 전용 타입이면 "JBoss"
2. WebLogic이고 세션 저장소가 `replicated_if_clustered`면 Tomcat 불가(세션 클러스터 필요)
3. web.xml에 `ejb-local-ref`가 있거나 EJB API를 import하면 Tomcat 불가(Tomcat에는 EJB 컨테이너가 없음). `WEB-INF/sip.xml`이 `sip-app`에 SIP 서블릿(`servlet-class`)이나 리스너(`listener-class`)를 선언해도 Tomcat 불가입니다(SIP 서블릿 컨테이너가 필요하고 Tomcat에는 없음). 주석 안에 남겨 둔 선언은 세지 않고, 이때 권장 서버는 `Java EE Compliant`, 이유에 `SIP`가 나옵니다
4. JPA, JAX-RS, JAX-WS, JTA, JMS API를 import하면, 그 구현체가 `WEB-INF/lib`(Spring Boot는 `BOOT-INF/lib`) 바로 아래에 없을 때만 Tomcat 불가. `downloads/`처럼 다른 곳에 둔 jar는 앱이 읽지 않으므로 이름이 같아도 구현체로 보지 않습니다(SBOM과 취약점 목록에는 그대로 나옵니다). 구현체를 앱에 넣어 두었으면 Tomcat에서도 동작하므로 막지 않습니다. 보는 구현체: JPA는 Hibernate, EclipseLink, OpenJPA, DataNucleus, JAX-RS는 Jersey, RESTEasy, CXF, Wink, JAX-WS는 CXF, Metro, Axis2, JTA는 Atomikos, Narayana, Bitronix, JOTM, Spring 트랜잭션(`spring-tx`), JMS는 ActiveMQ, Artemis, IBM MQ, TIBCO, Qpid 클라이언트
5. 그 외에는 Tomcat 가능. "분석한 범위에서 배포를 막는 요소를 찾지 못했다"고 적고, 코드 수정이 필요하거나 식별하지 못한 요소 때문에 안 될 수도 있다는 문구가 붙습니다.

Java EE API는 `javax.*`와 `jakarta.*`(Jakarta EE 9 이후)를 같은 기능으로 봅니다. 어느 쪽을 쓰는지로 대상 Tomcat 버전도 정합니다.

- `javax.*`를 쓰면 Tomcat 9.0, `jakarta.*`를 쓰면 Tomcat 10.1 이상, web.xml이 Servlet 6.1이면 Tomcat 11.0입니다. 그보다 높은 버전(예: 7.0)은 지원하는 Tomcat(9.0은 4.0, 10.1은 6.0, 11.0은 6.1까지)이 없으므로 Tomcat 버전을 `지원 대상 중 추천 없음`으로 표시하며, `--target`의 점검과 같은 표를 씁니다. 둘을 함께 쓰면 "혼용"으로 표시하고 한쪽으로 통일하라고 안내합니다. import가 없으면 web.xml 버전과 Spring Boot(2는 javax, 3은 jakarta), Spring Framework(5는 javax, 6은 jakarta) 버전을 봅니다. `javax`에서 10.1 이상으로 가려면 코드를 `jakarta`로 바꾸거나 Apache Tomcat Migration Tool for Jakarta EE로 변환해야 합니다.
- 최소 Java 버전은 앱이 읽는 클래스(`WEB-INF/classes`, `BOOT-INF/classes`)와 `WEB-INF/lib`의 jar(jar마다 모든 클래스의 머리를 읽음. `module-info.class`와 `META-INF/versions/`는 제외) 중 가장 높은 버전으로 정하고, 프레임워크(Spring Boot 3, Spring 6은 Java 17, Spring 4는 6, Spring 3은 5)나 Tomcat(9.0은 Java 8, 10.1은 11, 11.0은 17)의 요구가 더 높으면 그쪽을 따릅니다. 근거에 어느 클래스나 jar 때문인지 적습니다. 내려받기용으로 둔 클래스(`downloads/Tool.class`)나 서버가 만든 JSP 클래스(`WEB-INF/.warjspwork`)처럼 클래스 경로 밖의 파일은 반영하지 않습니다. `WEB-INF`나 `BOOT-INF`가 없는 입력(클래스 폴더 등)은 모든 클래스를 봅니다. 클래스 버전은 파일 목록을 읽을 때 클래스 파일 머리에서 읽으므로 `--skip:classdecompile`로 디컴파일을 건너뛰어도 같은 값이 나옵니다.
- PDF 결론 페이지의 결론 아래에 대상 Tomcat 버전, 최소 Java 버전, 각각의 근거, 배포를 막는 기능(주황색), 구현체 때문에 괜찮은 기능을 적습니다. `summary.log`에는 `TO-BE Tomcat Version`과 `Minimum Java`가 나옵니다.

참고용이며, 이슈 목록은 사람이 직접 확인해야 합니다.

#### 목표 환경 점검

권장 서버는 appscan이 고른 답입니다. 팀이 대상 환경을 이미 정했다면 `--target tomcat:10.1 --java 17`처럼 그 환경을 주어, 거기에 배포할 때 막히는 것과 바꿀 것을 항목별로 받습니다. 새로 분석하는 것은 없고, 위 판정에 쓰는 정보(javax와 jakarta 사용, 클래스와 라이브러리의 Java 버전, 앱에 넣은 구현체, 프레임워크 버전, `--wcs`의 JNDI 대조)를 정한 환경에 비춰 봅니다. 실제로 배포해 보는 것은 아닙니다.

| 항목 | 배포 차단으로 보는 경우 |
|---|---|
| 서버 전용 API | WebLogic, WebSphere, JBoss 전용 타입을 쓰는 경우 |
| Java EE 기능 | EJB를 쓰거나, JPA, JAX-RS, JAX-WS, JTA, JMS를 쓰는데 구현체가 `WEB-INF/lib`에 없는 경우, `WEB-INF/sip.xml`에 SIP 서블릿이나 리스너가 있는 경우(SIP 서블릿 컨테이너 필요) |
| javax와 jakarta | Tomcat 10.1 이상인데 `javax.*`를 쓰는 경우, Tomcat 9.0인데 `jakarta.*`를 쓰는 경우, 둘을 섞어 쓰는 경우 |
| 프레임워크 | Tomcat 10.1 이상인데 Spring Boot 2 / Spring Framework 5 이하인 경우, Tomcat 9.0인데 Spring Boot 3 / Spring Framework 6 이상인 경우 |
| Java 버전 | 목표 Java가 Tomcat의 요구(9.0은 8, 10.1은 11, 11.0은 17)보다 낮은 경우, 앱의 클래스나 라이브러리가 더 높은 Java로 컴파일된 경우 |
| Java 11에서 빠진 API | 목표 Java가 11 이상인데 JAXB(`javax.xml.bind`), JAX-WS(`javax.xml.ws`, `javax.jws`, `javax.xml.soap`), `javax.activation`, CORBA(`org.omg`)를 쓰고, 쓰는 클래스(예: `javax.xml.ws.Service`)가 `WEB-INF/lib`의 어느 jar에도 없는 경우. jar의 이름이 아니라 안에 든 클래스를 확인합니다 |

- 배포 차단은 아니지만 할 일은 `변경 필요`로 나옵니다: 세션 클러스터링, `--wcs` 서버 설정에 없는 JNDI 이름, 클래스를 분석하지 않아 확인하지 못한 경우(`--java` 11 이상만 줘도, 분석하지 않은 클래스가 있으면 JDK에서 빠진 API를 확인하지 못했다고 알립니다), 이름이 맞는 jar를 읽지 못해(권한 없음 등) 그 API가 들어 있는지 확인하지 못한 경우, 분석이 끝까지 되지 않은 경우, `--java` 없이 `--target`만 준 경우(Java 버전은 점검하지 않고 필요한 버전만 알림).
- 문제 없이 확인한 항목은 `확인됨`으로 함께 적습니다.
- 결과는 세 곳에 나옵니다. `summary.log`와 콘솔의 요약 표에 `Target`(예: `Tomcat 10.1, Java 17`)과 `Target : Result`(`Ready`, `Changes needed (n)`, `Blocked (n)`) 행이 생기고 표 아래에 `[Target] blocker: ...` 줄이 붙습니다. PDF 결론 페이지의 권장 서버 아래에 "목표 환경" 항목이 생깁니다. `summary.json`의 `target`에 같은 내용이 들어갑니다.
- 종료 코드는 기본으로 바뀌지 않습니다. 빌드를 판정으로 멈추려면 `--fail-on target-blocker`(배포 차단이 있을 때) 또는 `--fail-on target-change`(`Ready`가 아닐 때)를 줍니다. 보고서와 `summary.json`을 모두 쓴 뒤 종료 코드 5로 끝나고, 이유를 표준 오류에 한 줄로 알립니다(예: `java -jar appscan.jar -f shop.war --target tomcat:10.1 --java 17 --fail-on target-blocker`). `summary.json`을 따로 읽는 단계 없이 `target.ready`와 `target.blockers`를 쓴 것과 같은 판정을 얻습니다.
- 대상은 Tomcat만 받습니다. 다른 값이나 잘못된 Java 버전은 종료 코드 2로 끝납니다. 두 옵션을 주지 않으면 결과는 이전과 같습니다.

#### summary.json

분석할 때마다 결과 폴더에 만듭니다. UTF-8이고 키는 항상 모두 있으며, 해당 사항이 없으면 값이 `null`입니다. `ready`가 `true`이면 못 본 항목이 없다는 뜻입니다(`checked: false` 항목은 `change`라서 `ready`를 `false`로 만듭니다). 문장(`blockers`, `target.items[].text`)은 보고서의 문장과 같고, 다른 출력과 같은 마스킹을 거칩니다.

| 키 | 내용 |
|---|---|
| `schema` | `appscan-summary/1`. 필드의 뜻이 바뀌면 숫자가 올라갑니다 |
| `tool`, `analyzedAt` | appscan 버전과 분석 시각 |
| `application` | 앱 이름과 입력 형식(`archive`, `directory`). 입력의 전체 경로는 넣지 않습니다 |
| `currentServer`, `recommendedServer` | 요약 표의 `Application Server`, `TO-BE Application Server`와 같은 값 |
| `tomcatVersion`, `minimumJava` | 권장 Tomcat 버전(권장 서버가 Tomcat일 때)과 최소 Java 버전 |
| `blockers` | Tomcat 배포를 막는 Java EE 기능 |
| `analysis` | `status`(`complete`, `partial`, `incomplete`), 분석 실패 수, 클래스의 전체, 분석, 실패, 생략 수 |
| `findings` | `findings.csv`의 행 수 |
| `libraries` | jar 수, 취약점이 있는 라이브러리 수, CRITICAL과 HIGH 취약점 수, 실제 공격이 확인된 CVE 수 |
| `baseline` | `--baseline`을 준 경우 기준 파일 이름과 `resolved`, `remaining`, `new`, `unverified` 건수 |
| `serverConfig` | `--wcs`를 준 경우 파일 이름, 앱의 JNDI 이름 수, 어느 서버에도 없는 수(`jndiMissing`, 대조할 표가 없으면 `null`), 일부 서버에만 있는 수(`jndiPartial`) |
| `target` | `--target`이나 `--java`를 준 경우 대상, `ready`, 차단과 변경 건수, 항목 목록(`level`은 `blocker`, `change`, `ok`). 항목마다 바뀌지 않는 규칙 ID `rule`(예: `servlet.version`, `namespace`, `java.removed-api.jaxb`), 판정에 쓴 파일 `evidence`(앱 루트 기준 경로, 없으면 빈 배열), 점검을 실제로 했는지 `checked`(클래스를 건너뛰었거나 jar를 읽지 못했거나 `--java`를 주지 않아 못 본 항목은 `false`)가 있습니다 |

```bash
# 여러 앱의 결과를 한 줄씩 모으기 (jq)
jq -r '[.application.name, .recommendedServer, .minimumJava, .analysis.status, .findings] | @tsv' data/*/summary.json
```

### 이름 규칙 검사

`--lint naming`을 주면 앱 자체 코드(`WEB-INF/classes`)의 이름이 Java 규칙을 따르는지 함께 봅니다. 이관과는 별개의 점검이라 기본으로는 켜지지 않고, 켜도 `--target` 판정과 종료 코드는 그대로입니다. 결과는 `findings.csv`와 `summary.pdf`에 `NAMING-*` 규칙으로 나옵니다.

| 규칙 ID | 기준 | 신뢰도 |
|---|---|---|
| `NAMING-PACKAGE` | 소문자 영문과 숫자만 (`com.shop`) | high |
| `NAMING-CLASS` | UpperCamelCase (`UserService`) | high |
| `NAMING-METHOD` | lowerCamelCase (`getUser`) | high |
| `NAMING-FIELD` | lowerCamelCase (`userName`). `static`이지만 `final`이 아닌 필드도 여기에 해당 | high |
| `NAMING-CONSTANT` | `static final`은 UPPER_SNAKE_CASE (`MAX_COUNT`) | high |
| `NAMING-VARIABLE` | 지역 변수와 매개변수는 lowerCamelCase | low |

- 클래스, 메소드, 필드, 상수 이름은 바이트코드에 있는 그대로이고, 줄 번호는 디컴파일 결과 기준입니다. 지역 변수와 매개변수 이름은 `-g`로 빌드했을 때만 원래 이름이고, 아니면 디컴파일러가 붙인 이름이라 신뢰도를 낮게 표시합니다(`var1_1` 같은 디컴파일러 이름은 건너뜁니다).
- `$`가 든 생성 이름(`access$000`, 익명 클래스), 컴파일된 JSP 클래스(`_jspService`가 있는 클래스), RMI와 JAX-RPC가 만든 `_Stub`, `_Tie` 클래스, `serialVersionUID`, `WEB-INF/lib`의 라이브러리는 보지 않습니다.
- 예외: 타입이 `Logger`나 `Log`인 `static final` 필드의 `log`, `logger`, 밑줄을 떼면 Java 키워드가 되는 이름(`_return`), Axis 빈의 밑줄 이름. 타입 이름이 `Logger`로 끝나면(`JeusLogger` 등) 그것도 로거로 봅니다. 그 밖의 `_Impl`, `_Helper`, `_Holder` 같은 이름은 그대로 알립니다.
- 고칠 이름을 함께 보여 줍니다(`description_b`는 `descriptionB`, `s_instance`는 `instance`). `static`이지만 `final`이 아닌 `MAX_SIZE` 같은 필드는 이름이 틀린 것인지 `final`이 빠진 것인지 코드만으로 알 수 없어 두 가지를 모두 안내합니다. 같은 프로퍼티의 필드와 getter, setter는 한 건으로 묶고 "(also ...)"로 나머지 이름을 보입니다. 스캔은 이름을 바꾸지 않습니다. 공개 getter와 setter의 이름은 외부 코드가 쓸 수 있어 적용 여부는 작성자가 정합니다.
- 같은 이름은 파일과 종류별로 한 번만, 처음 나온 줄로 알립니다. `--skip:classdecompile`과 함께 쓰면 검사할 소스가 없어 아무것도 나오지 않습니다.

### 서버 설정 분석 (wcs)

결과는 파일을 만들지 않고 표준 출력에 표로 나옵니다. 저장하려면 `> result.txt`로 돌립니다. 저장한 출력은 `wcs-pdf`로 PDF를 만들거나 `--wcs`로 애플리케이션 보고서에 실을 수 있습니다([PDF로 보기](#서버-설정-결과를-pdf로)).

- Host: 호스트 이름, OS 버전
- JVM, APM Tool: JVM 옵션, 사용 중인 APM 도구 (`-p`를 준 경우)
- Local host: wcs를 실행한 서버의 OS, CPU 모델, 물리 코어, 논리 CPU, 메모리. Linux는 소켓 수와 가용 메모리도 표시합니다. 가상 머신이나 컨테이너에서는 그 환경에 보이는 값입니다 (`-t host`, `--host-info`)
- Local process snapshot: `-p`로 준 프로세스의 상태, 경과 시간, CPU 사용률, RSS(KiB, JVM을 포함한 프로세스 전체의 상주 메모리) (`ps`로 읽음)
- Component Count: 서버, 클러스터, 애플리케이션, 데이터소스 개수
- Configuration: 서버(주소, 포트, 클러스터), 로그, 스레드 풀, 데이터소스, 애플리케이션 등 제품별 설정
- 이슈: 확인이 필요한 항목 (예: 데이터소스 비밀번호를 설정 파일에서 확인할 수 없음)

httpd는 `httpd.conf`의 지시자(`ServerRoot`, `Listen`, `ServerName`, `IfModule`, `VirtualHost` 등)를 파일별 표로 보여주고, 그 뒤에 Listen, VirtualHost, Log, WAS connection, JK worker, JK load balancing, JK behavior 요약 표를 보여줍니다.

#### 출력 예

WebLogic 9 도메인 하나를 읽은 결과의 일부입니다.

```text
  *** Host (machine running wcs, not from the configuration) ***
+----------------------+--------------------------------+
| Hostname             | myhost                         |
| OS Version Info      | Linux 3.10.0                   |
+----------------------+--------------------------------+

  *** Component Count ***
+----------------------+---------------------------------------------------------------+
| Name                 | Value / Count                                                 |
+----------------------+---------------------------------------------------------------+
| Server / Thread      | 2                                                             |
| Cluster              | 0                                                             |
| Application          | 0                                                             |
| DataSource           | 0                                                             |
+----------------------+---------------------------------------------------------------+

  *** Server (2) ***
+----------------------+-----------+----------------------+----------------+--------------------+
| Server Name          | Version   | Address              | Port           | Cluster            |
+----------------------+-----------+----------------------+----------------+--------------------+
| AdminServer          | 9.2.3.0   | (default) all        | (default) 7001 | off                |
| ms1                  | 9.2.3.0   | (default) all        | 7003           | off                |
+----------------------+-----------+----------------------+----------------+--------------------+

```

설정 파일에 없는 값은 제품 기본값이 정해져 있으면 `(default) 값`으로, 아니면 `(X) N/A`로 표시합니다.

## 제한 사항

### 애플리케이션 분석

- 코드를 파싱하지 않고 줄 단위 문자열로 찾기 때문에 오탐과 미탐이 있을 수 있습니다. 이슈 목록은 검토할 위치를 찾는 용도로 사용합니다.
- 현재 서버(AS-IS)는 설정 파일로 WebLogic과 WebSphere만 구분합니다. JEUS, JBoss 등은 `Unknown`입니다(JBoss는 전용 타입을 쓰면 권장 서버에서는 구분합니다). WebSphere는 weblogic.xml처럼 설정 내용까지 분석하지 않고, 파일이 있다는 것만 이슈로 남깁니다.
- `WEB-INF/lib`의 jar 안에 든 클래스는 디컴파일하지 않고 jar 목록, MANIFEST, `pom.properties`, 클래스 이름(충돌 확인용)만 봅니다. 라이브러리 취약점은 버전으로만 판단하므로 그 취약한 기능을 실제로 쓰는지는 알 수 없습니다.
- 보안 점검은 정해진 패턴과 공개된 취약점만 찾습니다. 아무것도 나오지 않았다고 안전하다는 뜻은 아닙니다. 사내 라이브러리처럼 식별하지 못한 jar는 대조하지 않습니다.
- SIP Servlet(`javax.servlet.sip`, `sip.xml`)은 따로 보지 않습니다. SIP 애플리케이션은 Tomcat에서 실행되지 않지만 판정에 반영되지 않습니다.
- 확인은 직접 만든 테스트 입력, GitHub에 공개된 WebLogic 예제 앱(oracle/weblogic-kubernetes-operator, oracle/docker-images, jeffreyawest/WInS_Demos, atricore/josso1의 예제), WebLogic 8.1, 9.2, 10.3.6 설치본에 들어 있는 예제(MedRec, examples, SIP 예제 등 웹 앱 123개), WebSphere 8.5.5, 9.0.5 설치본의 시스템 앱과 설치용 앱(관리 콘솔, DefaultApplication, UDDI 등 웹 모듈 78개)으로 했습니다. 실제 운영 중인 애플리케이션으로는 확인하지 않았습니다.

### 서버 설정 분석 (wcs)

- 설정 파일 기준입니다. 실행 중에 바뀐 값이나 시작 스크립트로 넘긴 최종 값은 알 수 없습니다(`-p`로 프로세스 정보 일부만 읽습니다). httpd의 `${변수}`는 시작 스크립트의 단순한 대입만 읽습니다.
- 보안 점검 도구가 아닙니다. Check 표는 참고용이고 점검 기준 전체를 다루지 않습니다.
- 새로 추가한 제품은 실제 서버의 설정 파일로 확인하지 못했습니다. 아래 검증 범위를 참고하세요.
- 결과는 콘솔 표로 출력하며 JSON 출력은 지원하지 않습니다. PDF는 저장한 출력을 Java 7 이상에서 `wcs-pdf`나 `--wcs`로 만듭니다.
- `--wcs`의 JNDI 대조는 이름만 봅니다. 제품별 리소스 표의 JNDI 이름 칸에 같은 이름이 있으면 찾은 것으로 보고, 그 리소스의 종류(DataSource, JMS)나 접속 정보가 맞는지는 보지 않습니다. JMS 리소스는 대조하지 않습니다. `weblogic.xml`의 `resource-description`처럼 앱 안에서 이름을 다른 이름으로 연결한 설정은 반영하지 않으며, `lookup`은 코드에 문자열로 적힌 이름만 찾습니다.
- 네트워크에 접속하지 않고, 결과를 외부로 보내지 않으며, 설정 파일을 바꾸지 않습니다. 분석하는 PC에서 OS 명령을 실행하는 경우는 다음과 같습니다. wls8, wls9, ipl6, ipl7 결과의 Host 표와 `-t host`, `--host-info`의 Local host 표는 wcs를 실행한 PC의 값(`hostname`, `uname`, Linux는 `lscpu`, `getconf`와 `/proc/meminfo`, macOS는 `system_profiler`)이고, `-p`로 준 프로세스와 `-t java_process`의 Java 프로세스는 `ps`로 읽습니다. `-t java_process`는 Java 버전을 알기 위해 그 프로세스의 `java`(절대 경로로 실행된 경우만)를 셸 없이 `-fullversion`으로 실행합니다. 다른 서버에서 복사한 설정을 분석하면 이 표들은 그 서버가 아니라 분석한 PC의 값입니다.
- 출력에는 호스트 이름, 경로, 데이터소스 URL이 포함됩니다. 공유 전에 내용을 확인해야 합니다.

#### 검증 범위

- 샘플 설정 파일을 실제 Java 5에서 실행해 확인한 제품: httpd 2.4, nginx, tomcat 9와 10.1, jus7(8), webtob5, wls9, wls12(14), wsp85.
- nginx는 공식 Docker 이미지(nginx 1.27)와 Ubuntu 24.04 패키지의 기본 설정 파일과 `nginx -T` 출력, 그리고 nginx 1.27의 `nginx -t`를 통과한 테스트 설정으로 확인했습니다. Apache 요약 표는 공식 httpd 2.4 이미지와 Ubuntu 24.04 apache2 패키지의 기본 설정, 그리고 Ubuntu apache2와 mod_jk의 `apache2 -t`를 통과한 테스트 설정(LENA 형식의 `env.sh`를 읽어 실행한 설정 포함)으로 확인했습니다. 시작 스크립트 변수는 Ubuntu 24.04의 `/etc/apache2/envvars`로도 확인했습니다. 운영 중인 서버의 설정 파일로는 확인하지 못했습니다.
- 실제 설치한 서버의 설정 파일로 확인한 제품: WebLogic 8.1.6(`wls8`), 9.2.3(`wls9`), 10.3.6(`wls9`, `wls12`), WebSphere 8.5.5.31과 9.0.5.29(`wsp85`, 서버 디렉터리는 `wsp6`). 모두 설치 직후의 기본 도메인과 프로파일이라 클러스터, 데이터소스 같은 구성은 거의 없습니다.
- Apache 2.4, Tomcat 9와 10, JEUS 7과 8, WebtoB 5, WebLogic 12와 14, WebSphere 8.5는 문서와 웹 자료를 바탕으로 작성한 샘플로 검증했으며, 실제 서버 설정 파일로는 검증하지 않았습니다. JEUS 7과 8, WebtoB 5, WebSphere 8.5는 공식 문서 본문과의 대조도 수행하지 못했습니다. 실제 파일의 요소 이름이나 구조가 다르면 값이 `(X) N/A`로 표시되거나 누락될 수 있습니다. 새 파서는 각 요소를 선택 사항으로 처리합니다.
- jus6, wsp6, ipl6, ipl7은 직접 만든 샘플로도 확인했습니다(한 줄 XML, 작은따옴표, XML 접두어 같은 형식 차이 포함). jus6은 실제 설치한 JEUS 5.0과 6.0의 설정 파일로도 확인했고, ipl6, ipl7은 실제 서버의 설정 파일로는 확인하지 못했습니다.
- java_process는 실제 설치한 서버에서 실행 중인 Tomcat 9, JEUS 5와 6, JBoss 5.1과 EAP 6.2, WebLogic 8.1, WebSphere 9.0 프로세스로 확인했습니다(Java 5 ~ 8, Sun, Zulu(OpenJDK), IBM JDK).

## 변경 이력

버전별 변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 서버 설정 분석의 v0.6.18 이전 이력(wcs v0.7.18까지)은 [wcs 저장소의 릴리스 노트](https://github.com/sarcio/wcs/blob/main/RELEASE_NOTES.md)에 있습니다.

## 관련 문서

- [배포 파일](https://github.com/sarcio/appscan): `appscan.jar`
- [소스 저장소](https://github.com/sarcio/appscan-src)
- [릴리스 노트](RELEASE_NOTES.md)
- [Apache License 2.0](LICENSE)
- [라이브러리와 폰트 라이선스](THIRD_PARTY_NOTICES.md)
- [이전 wcs 배포 저장소](https://github.com/sarcio/wcs): `wcs.jar` v0.7.18까지
