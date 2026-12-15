# 릴리스 노트

버전은 0.6.x로 관리하며, 새로 낼 때마다 끝자리를 올립니다.

appscan은 Java 웹 애플리케이션(war 또는 디렉터리)을 분석해 다른 WAS, 특히 Apache Tomcat으로 옮길 때 확인할 항목을 보고서로 만드는 도구입니다.

## v0.6.38 (2026-12-15)

`bom-diff`의 CSV를 다른 결과 CSV와 같은 형식으로 쓰고, 같은 일을 하던 코드를 하나로 모은 버전입니다. 앱 분석 방식, 결과 파일(`findings.csv`, `summary.json`, `summary.pdf`, `baseline.csv`, `libraries.csv`), 종료 코드, 서버 설정 분석(wcs) 출력, `view`와 `guide`의 화면은 v0.6.37과 같습니다. 내장 보안 데이터도 v0.6.37과 같은 스냅숏입니다(다시 받았지만 바뀐 것이 없음).

### Changed
- `bom-diff -o`의 CSV가 `findings.csv`와 같은 형식이 됩니다. `=`, `+`, `-`, `@`로 시작하는 값(납품받은 SBOM의 라이브러리 이름이나 경로)은 앞에 `'`를 붙여 스프레드시트가 수식으로 실행하지 않게 하고, UTF-8 BOM을 붙여 엑셀에서 한글 경로가 깨지지 않게 하며, 줄 끝은 CRLF입니다. 값이 일반 문자뿐이면 내용은 이전과 같고, 줄 끝과 맨 앞 BOM만 달라집니다.

### Internal
- CSV 읽기와 쓰기를 `Csv` 하나로 모았습니다(`findings.csv`, `baseline.csv`, `libraries.csv`, `structure.csv`, `access.csv`, `bom-diff`, `--baseline`, `view`). 결과 파일은 v0.6.37과 같습니다(legacyshop의 분석과 `--baseline` 결과를 바이트 단위로 비교).
- XML 파서 설정을 `SafeXml` 하나로 모았습니다(wcs의 server.xml 등, `web.xml`과 `weblogic.xml`, 접근 제어 읽기). 외부 엔티티, DTD, XInclude를 막고 엔티티 확장에 한도를 두는 설정이 네 곳에서 같아졌습니다. 이전에도 외부 엔티티는 막고 있었고, 설정이 곳마다 달랐던 것을 맞춘 것입니다. wcs 출력 99건은 v0.6.37과 같습니다.
- `guide`와 `view`가 질문 반복, `q`와 `h` 처리, 한글 표시 확인을 `Dialog`에서 같이 씁니다. `view`는 `summary.json`을 `bom-diff`, 보안 데이터와 같은 JSON 파서로 읽습니다(전용 파서 154줄 삭제).

### Tested
- `sh tests/run.sh`에 사례 1개를 더했습니다(모두 234개): `bom-diff` CSV의 BOM, 수식 앞의 `'`, CRLF. v0.6.37에서는 실패합니다.
- `python3 tests/input_safety.py`에 Tomcat `server.xml`과 앱 `web.xml`의 외부 엔티티, XInclude, 엔티티 폭탄(64,000개 한도에서 멈춤) 검사를 더했습니다.

## v0.6.37 (2026-12-15)

서버 설정 분석(wcs)의 표를 콘솔 창 너비(120자)에 맞춘 버전입니다. 앱 분석 방식, 결과 파일(`findings.csv`, `summary.json`, `summary.pdf`), 종료 코드는 v0.6.36과 같습니다. wcs 출력은 콘솔 표의 모양과 Tomcat Connector 표가 둘로 나뉜 것 말고는 같습니다. 내장 보안 데이터는 다시 받았고, endoflife.date와 Retire.js 데이터는 기준일만 바뀌고 내용은 v0.6.36과 같습니다.

### Changed
- wcs: 콘솔 창에 출력할 때 120자보다 넓은 표는 가장 넓은 열부터 한 글자씩 좁히고, 긴 값과 열 제목은 같은 행의 다음 줄로 이어 씁니다. 지금까지는 값이 긴 표(예: Tomcat Connector 257자, httpd mod_jk 221자, JEUS 7 189자)가 창 너비에서 접혀 오른쪽 테두리가 어긋났습니다. 포트나 on/off 같은 짧은 열은 그대로 두고, 열은 12자 밑으로 좁히지 않습니다. `secret=(not set)`, `keystorePass=(set, hidden)` 같은 비밀값 표시는 줄을 나누지 않습니다(나뉘면 콘솔 출력의 마스킹이 표시를 알아보지 못해 값을 `(hidden)`으로 바꾸고 표가 어긋났습니다).
- wcs: 파일로 저장하거나(`> tomcat.txt`) 파이프로 넘기는 출력은 지금처럼 값마다 한 줄로 둡니다. `wcs-pdf`와 `--wcs`가 저장된 출력을 한 줄에 한 행으로 읽기 때문입니다(두 줄로 나뉜 값은 두 행이 되고, 긴 JNDI 이름은 대조되지 않습니다). httpd 지시자 목록의 120자 맞춤(v0.6.35)도 같은 규칙을 따릅니다. `-Dwcs.table.width=N`으로 너비를 직접 정할 수 있고, `0`은 좁히지 않습니다. Java 5는 콘솔과 파일을 구별하지 못하므로 좁히지 않습니다.
- wcs `-t tomcat`: Connector 표를 둘로 나눴습니다. 첫 표는 port, protocol, address, maxThreads / executor, acceptCount, maxConnections, timeout이고, 이어지는 `Connector TLS and extra` 표가 port, TLS, extra입니다. 9열은 열마다 12자로 줄여도 120자에 들어가지 않기 때문입니다. `wcs-pdf`와 `--wcs`의 PDF에도 두 표로 나옵니다.

### Tested
- `python3 tests/wcs/verify.py`에 사례 2개를 더했습니다(모두 40개): 8개 제품의 표가 콘솔 배치에서 120자 안이고 모든 행이 테두리와 같은 길이이며 비밀값 표시가 그대로인지, 저장된 출력이 `-Dwcs.table.width=0`의 출력과 같은지. 실제 Java 5 검증에 콘솔 배치의 Tomcat 표 검사를 더했습니다.
- 가상 터미널(pty)에서 Java 8, 17, 21, 25로 실행해 표가 120자로 좁혀지고, 같은 명령을 파일로 저장하면 좁혀지지 않는지 확인했습니다.

## v0.6.36 (2026-12-14)

저장된 분석 결과를 콘솔에서 읽는 `view`를 넣고, 첫 도움말에 용도별 시작 명령을 보여 주는 버전입니다. 분석 방식, 결과 파일(`findings.csv`, `summary.json`, `summary.pdf`), 종료 코드, 서버 설정 분석(wcs) 출력은 v0.6.35와 같습니다. 내장 보안 데이터도 v0.6.35와 같은 스냅숏입니다(다시 받았지만 바뀐 것이 없음).

### Added
- `view <결과 폴더>`: PDF를 열 수 없는 서버에서 분석 결과 폴더(`data/..._앱이름`)를 다시 분석하지 않고 읽습니다. 첫 화면은 분석 끝의 결론 줄(`Analysis`, `Target`, `Review`)과 메뉴(이전 분석 뒤 새로 생긴 항목, 대상 환경 또는 Tomcat 이관의 차단 항목, 규칙별 항목, 취약 라이브러리, 해결된 항목)입니다. 번호로 목록을 열고, 목록에서 번호를 고르면 그 항목의 파일과 줄, 근거, 권장 조치를 보여 줍니다. `b`는 뒤로, `q`는 종료, 20건이 넘는 목록은 `n`, `p`로 쪽을 넘깁니다. `--print`는 첫 화면만 출력하고 끝납니다. `summary.json`, `findings.csv`, `baseline.csv`, `libraries.csv`만 읽고 아무것도 쓰지 않습니다. `view`를 입력할 때만 열리므로 일반 분석과 CI는 그대로 입력을 기다리지 않습니다. 화면 제어 없이 번호 입력 방식이라 Windows `cmd`, PuTTY, 파이프에서 같게 동작하고, 콘솔이 한글을 표시하지 못하면 메뉴가 영어로 나옵니다. 종료 코드는 0 정상, 1 폴더 없음이나 `q` 전에 입력이 끝남, 2 결과 폴더가 아님(`summary.json` 없음), 모르는 옵션, 다른 `schema`입니다.

### Changed
- 첫 도움말(`-h`, 옵션 없이 실행)이 옵션 목록 앞에 "What do you want to do?"와 용도별 시작 명령을 보여 줍니다: 앱 이관 점검(`guide`), WAR나 디렉터리 바로 분석(`-f app.war`), 저장된 결과 보기(`view`), WAS와 웹 서버 설정 확인(`wcs -h`), 두 납품본의 라이브러리 비교(`bom-diff`).
- `guide`의 첫 문구가 "앱 이관 점검을 처음 한다면 질문에 답하세요"로 바뀌었습니다.

### Tested
- `sh tests/run.sh`에 사례 24개를 더했습니다(모두 233개): 도움말의 시작 명령, `view`의 첫 화면과 결론 줄, 새 항목의 파일과 근거와 조치, 목록 이동과 잘못된 번호 재질문, `--baseline`과 `--target`이 없는 결과의 메뉴, 쪽 넘김, 종료 코드 1과 2, 영어 메뉴, 실행 뒤 결과 폴더가 그대로인지. 배포본(v0.6.35)에서는 모두 실패합니다.
- test_was의 legacyshop을 `--target tomcat:10.1 --java 17 --baseline`으로 분석한 결과 폴더를 `view`로 열어, 새 항목 3건, 차단 항목 2건, 취약 라이브러리 5개가 분석 결과 파일과 같게 나오는지 확인했습니다.

## v0.6.35 (2026-12-14)

모든 분석의 마지막에 결론을 보여 주고, `wcs -t httpd`가 Windows 시작 스크립트(`env.bat`)를 읽게 한 버전입니다. 앱 분석 결과 파일(`findings.csv`, `summary.json`, `summary.pdf`), 종료 코드, 서버 설정 분석(wcs) 출력은 v0.6.34와 같습니다. 달라진 것은 콘솔 마지막 줄, `httpd` 첫 표의 줄바꿈, 새로 받은 내장 보안 데이터입니다.

### Added
- 분석이 끝나면 콘솔 마지막에 결론을 보여 줍니다. 지금까지는 `guide`로 시작한 실행만 보고서 경로를 알려 줬습니다. `Analysis`는 분석 상태(`Complete`, `Partial`, `Incomplete`), `Target`은 `--target`을 준 경우 `Tomcat 10.1, Java 17 - Ready`(또는 `Changes needed (n)`, `Blocked (n)`), 주지 않은 경우 권장 서버와 최소 Java, Tomcat에 대한 차단 수(`recommended Java EE Compliant, Java 8 or later, 1 blocker(s) for Tomcat`), `Review`는 검토할 항목 수와 `--baseline`을 줬다면 `resolved`, `remaining`, `new`, `unverified` 수입니다. 그 아래에 `summary.pdf`, `summary.log`와 `summary.json`, `findings.csv`의 경로를 보여 줍니다. 숫자는 `summary.json`과 같습니다.
- `wcs -t httpd`: Windows 시작 스크립트를 읽습니다(`-env`로 `.bat`이나 `.cmd` 파일 지정, 안 주면 `httpd.conf` 상위 폴더의 `env.bat`, `env.cmd`, 같은 폴더의 `env.bat`, 상위 폴더 `bin/env.bat`을 순서대로 찾음). `set NAME=값`, `set "NAME=값"`, `set /a NAME=식`(숫자, 변수, `+ - * / %`, 괄호), `%VAR%`, `%~dp0`을 처리합니다. `if`와 `for` 블록, `set /p`, `!VAR!`, 모르는 변수를 쓰는 값은 짐작하지 않고 `value not known` 경고로 알립니다. LENA for Windows처럼 `Include ${INSTALL_PATH}/conf/extra/*.conf`의 값을 `env.bat`이 정하는 설정에서 변수가 풀리지 않아 `Include` 파일이 모두 건너뛰어지던 문제를 줄입니다.

### Changed
- 내장 보안 데이터를 다시 받았습니다(OSV 2026-12-13 7,219건, CISA KEV 2026-12-11 1,826건, endoflife.date 2026-12-14, Retire.js 2026-12-14 80개 라이브러리).
- `wcs -t httpd`의 첫 표(파일, 항목, 값)가 콘솔 창 너비(120자)를 넘지 않습니다. 긴 값은 `/` 뒤에서 끊어 같은 행의 다음 줄로 이어 씁니다. 좁은 창에서 표의 오른쪽 `|`가 다음 줄로 밀려 표가 흐트러지던 것을 고칩니다. 다른 표(Tomcat, WebLogic 등)는 열이 많아 같은 제한을 걸면 열이 너무 좁아져서 그대로 둡니다.

### Tested
- `sh tests/run.sh`에 사례 6개를 더했습니다(모두 209개): `--target`이 없는 실행의 결론 줄, `--baseline`을 준 실행의 비교 수, 차단된 지정 환경, 차단 수 표시, 보고서 줄이 한 번만 나오는지. 배포본(v0.6.34)에서는 모두 실패합니다.
- `python3 tests/wcs/verify.py`에 `env.bat` 사례를 더했습니다(모두 38개): 변수 8개, `set /a`로 계산한 포트, 모르는 변수 경고, `Include` 파일 읽기, 표가 120자를 넘지 않는지. 배포본에서는 실패합니다. 예제는 `tests/wcs/data/httpd-lenaw/`입니다.
- 실제 LENA for Windows의 시작 스크립트로는 확인하지 못했습니다. 위 형식은 문서에 있는 `env.bat` 문법으로 만든 예제입니다.

## v0.6.34 (2026-12-11)

JSP 조각과 태그 파일 분석, `--wcs`의 `weblogic.xml` 이름 연결, 두 납품본의 라이브러리 비교(`bom-diff`), SIP 앱의 Tomcat 판정을 넣은 버전입니다. JSP 조각이나 태그 파일, `sip.xml`이 있는 앱은 기본 실행의 JSP 수, 이슈, 권장 서버가 달라질 수 있습니다. 그 밖의 분석 방식, 종료 코드, 서버 설정 분석(wcs) 출력은 v0.6.33과 같습니다(내장 보안 데이터를 새로 받은 것만 다릅니다).

### Fixed
- JSP 조각(`.jspf`), 태그 파일(`.tag`, `.tagx`), XML 구문 JSP(`.jspx`)를 분석하지 않았습니다. 이슈를 분류하는 쪽은 `.jspf`와 `.tag`를 알았지만, war와 폴더에서 JSP를 읽는 조건이 `.jsp`로 끝나는 파일만 받았습니다. 여러 화면이 공유하는 `common.jspf`의 이관 이슈를 놓쳤습니다. 이제 JSP 대상인지 정하는 조건을 `Location.isJspSource` 한 곳에 두고 파일 목록, war 읽기, 폴더 읽기, 구조와 주소 분류가 모두 그것을 씁니다. 공통 파일의 이슈는 war와 폴더 모두에서 같은 파일, 같은 줄 번호로 한 번씩 나옵니다. 요약의 JSP 수에도 이 파일들이 들어가므로, 이런 파일이 있는 앱은 JSP 수와 이슈가 늘 수 있습니다.

### Changed
- 내장 보안 데이터를 다시 받았습니다(OSV 2026-12-11 7,197건, CISA KEV 2026-12-10 1,825건으로 v0.6.33과 같고, endoflife.date 2026-12-11, Retire.js 2026-12-11 80개 라이브러리는 변화 없음).
- SIP 서블릿 애플리케이션의 Tomcat 판정: `WEB-INF/sip.xml`이 `sip-app`에 SIP 서블릿(`servlet-class`)이나 리스너(`listener-class`)를 선언하면, 일반 Tomcat에는 SIP 서블릿 컨테이너가 없다는 점을 차단 사유로 올립니다. 권장 서버가 `Apache Tomcat`에서 `Java EE Compliant`로 바뀌고 이유에 `SIP`가 나오며, `--target`에는 `SIP: Tomcat에는 SIP 서블릿 컨테이너가 없습니다` 차단 항목이 생깁니다. 주석 안에 남겨 둔 선언은 세지 않습니다. 이전에는 SIP 앱이 서버 전용 API를 쓰지 않으면 Tomcat이 권장될 수 있었습니다.

### Added
- `--wcs`의 JNDI 대조가 `weblogic.xml`의 이름 연결을 따라갑니다. 앱이 `jdbc/Orders`를 쓰고 `weblogic.xml`이 이를 `jdbc/OrdersProd`에 연결했다면, 표의 한 행에 `jdbc/Orders -> jdbc/OrdersProd`와 서버 설정별 등록 여부가 나옵니다. WebLogic 설정에서는 연결된 이름을, 그 밖의 서버 설정에서는 앱의 이름을 찾습니다(다른 서버는 `weblogic.xml`을 읽지 않기 때문입니다). 연결이 없는 이름은 이전과 같습니다. `--target`의 JNDI 항목에도 연결된 이름이 함께 적힙니다.
- `bom-diff <이전 bom.cdx.json> <현재 bom.cdx.json>`: 두 납품본의 라이브러리 변경을 비교합니다(`-o`로 CSV도 씀). 두 분석이 남긴 `bom.cdx.json`의 경로와 SHA-256만 읽으므로 WAR를 다시 분석하지 않습니다. 추가, 제거, 버전 변경, 경로만 바뀐 파일, 경로와 버전이 같은데 내용이 바뀐 jar(버전 표기가 부정확한 사내 jar 교체)를 구분합니다. 종료 코드는 0 비교 완료, 1 파일 없음, 2 입력 오류, 4 CSV 작성 실패입니다.

### Tested
- `sh tests/run.sh`에 SIP 사례 5개를 더했습니다(폴더와 war의 `sip.xml` 선언이 Tomcat 차단으로 올라오는지, 선언이 주석에만 있는 `sip.xml`은 올라오지 않는지). 배포본에서는 차단 사례가 실패합니다.
- `sh tests/run.sh`에 JNDI 이름 연결 사례 3개를 더했습니다(WebLogic과 Tomcat 설정을 함께 준 표, 집계, Tomcat만 준 경우). 배포본(v0.6.33)에서는 연결 표시 사례가 실패합니다.
- `sh tests/run.sh`에 `bom-diff` 사례 7개를 더했습니다(추가, 제거, 버전 변경, 내용 변경, 경로 변경이 한 번에 나오는 비교와 종료 코드, 출력, 같은 파일끼리 비교, 파일 없음, 형식 오류, 파일 하나만 준 경우). 배포본에서는 모두 실패합니다.
- `sh tests/run.sh`에 사례 4개를 더했습니다(모두 188개): `.jspf`, `.tag`, `.tagx`, `.jspx` 각각의 JNDI lookup이 폴더와 war에서 같은 파일과 줄로 한 번씩 보고되는지. 배포본(v0.6.33)에서는 파일 검사 2건이 실패합니다.

## v0.6.33 (2026-12-11)

`--lint naming`의 로거 예외를 넓힌 버전입니다. 옵션을 주지 않은 호출의 분석 방식, 종료 코드, 서버 설정 분석(wcs) 출력은 v0.6.32와 같습니다(내장 보안 데이터를 새로 받은 것만 다릅니다).

### Fixed
- `--lint naming`: 이름이 `Logger`로 끝나는 타입(`JeusLogger` 같은 제품 자체 로거)의 `static final` 필드 `log`, `logger`도 상수 규칙에서 뺍니다. 전수 `test_was` 실행에서 JEUS 5의 `logger` 3건이 상수로 보고된 것을 고쳤습니다.

### Changed
- 내장 보안 데이터를 다시 받았습니다(OSV 2026-12-09 7,194건으로 v0.6.32와 같고, CISA KEV 2026-12-10 1,825건, endoflife.date 2026-12-11, Retire.js 2026-12-11 80개 라이브러리).

## v0.6.32 (2026-12-10)

이름 규칙 검사 `--lint naming`을 넣은 버전입니다. 옵션을 주지 않은 호출의 분석 방식, 종료 코드, 서버 설정 분석(wcs) 출력은 v0.6.31과 같습니다(내장 보안 데이터를 새로 받은 것만 다릅니다).

### Added
- `--lint naming`: 앱 자체 Java 코드의 이름 규칙(패키지, 클래스, 메소드, 필드, 상수, 변수와 매개변수)을 검사합니다. 기본은 꺼져 있고 `--target` 판정과 종료 코드에는 영향이 없으며, 옵션이 없을 때의 출력은 그대로입니다. 규칙 ID는 `NAMING-PACKAGE`, `NAMING-CLASS`, `NAMING-METHOD`, `NAMING-FIELD`, `NAMING-CONSTANT`, `NAMING-VARIABLE`입니다. 컴파일된 JSP 클래스와 `_Stub`, `_Tie` 클래스는 생성 코드라 건너뜁니다. 변수와 매개변수는 `-g` 없이 빌드하면 디컴파일러가 이름을 붙이므로 신뢰도를 낮게(low) 표시합니다.
- 이름 규칙의 예외와 표시 방식: 타입이 `Logger`나 `Log`인 `static final` 필드의 이름 `log`, `logger`는 상수 규칙에서 뺍니다. 밑줄을 떼면 Java 키워드가 되는 이름(`_return`, `_class`)과 Axis 빈의 밑줄 이름은 허용합니다. 이름 때문에 `static`이지만 `final`이 아닌 대문자 필드(`MAX_SIZE`)는 "값이 바뀌면 `maxSize`로, 재할당을 막으려면 `final`로"라고 안내하고 어느 쪽인지 단정하지 않습니다. 이름이 틀린 경우에는 `descriptionB`, `AccountImpl`, 접두어를 뗀 `instance`처럼 고칠 이름을 함께 보여 줍니다. 같은 프로퍼티의 `description_b`, `getDescription_b`, `setDescription_b`는 한 건으로 묶고 나머지 이름을 "(also ...)"로 붙입니다. 이름을 자동으로 바꾸지는 않습니다.

### Changed
- 내장 보안 데이터를 다시 받았습니다(OSV 2026-12-09 7,194건, CISA KEV 2026-12-09 1,821건, endoflife.date 2026-12-10, Retire.js 2026-12-10 80개 라이브러리).

## v0.6.31 (2026-12-09)

세 도구의 대화형 입력을 견준 검토에서 나온 지적을 고친 버전입니다. 분석 결과와 옵션은 v0.6.30과 같습니다.

### Fixed
- `guide`의 마지막 질문 `분석을 시작할까요? [Y/n]`이 오타를 실행 동의로 받았습니다. `nn`을 넣으면 다시 묻지 않고 분석해 `summary.pdf`까지 만들었습니다. 이제 Enter와 분명한 예(`y`, `yes`, `예`, `네`), 아니오(`n`, `no`, `아니오`, `아니요`)만 받고 나머지는 "Y 또는 n으로 답하세요"라고 알린 뒤 다시 묻습니다.
- 서버 설정 분석 `wcs`가 경로를 생략했을 때 묻는 질문(httpd의 `-f`, wls8 등의 `-sd`)이 `guide`와 달랐습니다. `q`가 파일 이름으로 읽혀 종료 코드 1, 입력이 끊기면 2였고, 따옴표째 붙여 넣은 경로는 찾지 못했습니다. 이제 `q`(또는 `quit`)는 아무것도 분석하지 않고 종료 코드 0, 입력이 끊기면 종료 코드 1(`guide`와 같음), 따옴표는 벗겨서 받습니다. 경로 옵션이 없는 nginx와 tomcat은 이전처럼 묻지 않고 종료 코드 2입니다. 출력의 다른 부분은 같습니다.

### Changed
- 문서: "답을 기다리는 것은 `guide`뿐"이라는 설명을 애플리케이션 분석에 한정하고, `wcs`의 경로 질문과 종료 코드 설명을 맞췄습니다.

### Tested
- `sh tests/run.sh`에 사례 8개를 더했습니다(모두 177개): 마지막 질문에 `nn`, `maybe`를 넣으면 다시 묻고 `n`이면 분석하지 않는지, 오타 뒤 `yes`면 분석하는지, `wcs -t httpd`의 경로 질문에 `q`는 0, 입력 끝은 1, 따옴표 경로는 0인지. 새 사례 가운데 5건은 v0.6.30 배포본에서 실패합니다.

## v0.6.30 (2026-12-09)

CI에서 목표 점검 결과로 빌드를 멈출 수 있게 `--fail-on`을 넣은 버전입니다. 옵션을 주지 않은 호출의 종료 코드와 분석 결과는 v0.6.29와 같고, 서버 설정 분석(wcs) 출력도 같습니다.

### Added
- `--fail-on <기준>`: 보고서와 `summary.json`을 모두 쓴 뒤 목표 점검 결과가 기준에 걸리면 종료 코드 5로 끝나고, 이유를 표준 오류에 한 줄로 알립니다. `target-blocker`는 배포 차단이 있을 때, `target-change`는 차단이나 변경 필요(점검하지 못한 항목 포함)가 있을 때, 곧 `Ready`가 아닐 때입니다. 읽지 못한 jar나 건너뛴 클래스처럼 확인하지 못한 항목까지 막으려면 `target-change`를 씁니다. 파이프라인에서 `summary.json`을 따로 해석하는 단계가 필요 없습니다. `--target`이나 `--java` 없이 쓰거나 값이 없거나 모르는 값이면 종료 코드 2입니다. 종료 코드 3(분석 미완료)과 4(결과 파일 작성 실패)가 겹치면 그 코드가 먼저 나옵니다. 옵션을 주지 않으면 차단이 있어도 종료 코드는 0 그대로입니다.

### Tested
- `sh tests/run.sh`에 사례 11개를 더했습니다(모두 169개): 차단일 때 5와 보고서(`ready: false`)가 쓰였는지와 표준 오류의 이유, `Ready`일 때 0, 옵션 없이 차단이면 0, `target-blocker`는 변경 필요만 있으면 0이고 `target-change`는 5, `--java`만 준 경우, 모르는 값과 값 없음과 `--target`, `--java` 없음은 2. 새 사례 가운데 7건은 v0.6.29 배포본에서 실패합니다.
- `python3 tests/input_safety.py`, `python3 tests/wcs/verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. wcs 출력 99개가 v0.6.29 배포본과 같습니다. 실제 Java 5 컴파일(182개 클래스)과 실행 검증 통과. 내장 보안 데이터를 다시 받았고 v0.6.29와 같습니다.
- 전수 테스트: 공용 테스트 환경의 WAR 164개, EAR 안의 WAR 37개, 웹 앱 폴더 287개(모두 488개)를 v0.6.29(Java 17)와 v0.6.30(Java 17, Java 8)로 실행했습니다. 모두 종료 코드 0이었고(전수 실행은 `--fail-on`을 주지 않습니다), 결과 CSV와 `summary.json`(분석 시각과 버전 제외)은 두 버전에서 488개 모두 같습니다. Java 8과 Java 17의 차이는 이전 릴리스와 같은 14개 입력에서만 나옵니다(디컴파일러의 변수 이름과 형 변환 표기, petstore.war의 줄 번호 하나).

## v0.6.29 (2026-12-09)

처음 쓰는 사람이 옵션 설명을 읽지 않고 보고서까지 갈 수 있게 대화형 `guide`를 넣은 버전입니다. 분석 결과와 기존 옵션은 v0.6.28과 같고 서버 설정 분석(wcs) 출력도 같습니다.

### Added
- `java -jar appscan.jar guide`: 옵션을 하나씩 묻지 않고 "이번 분석으로 무엇을 확인하려는지"를 묻습니다. 분석할 WAR나 디렉터리, 목적(이관할 서버 추천받기, 정해 둔 Tomcat과 Java 환경 점검), 점검이면 Tomcat 버전과 Java 버전, 이전 결과 비교(`--baseline`)를 묻고, 같은 분석을 다시 실행할 명령을 보여 준 뒤 시작 여부를 확인합니다. 경로를 넣고 Enter만 누르면 기본 분석을 합니다. 어느 질문에서나 `q`(또는 `quit`)는 분석하지 않고 종료 코드 0으로 끝내고, `h`(또는 `help`)는 그 질문의 안내와 선택지를 다시 보여 줍니다. 번호 질문은 범위와 기본값을 `선택 (1-2) [1]:`로 보여 주고, 빈 경로에는 "경로를 입력하세요."라고 알립니다. 답은 평소의 명령줄 인자로 바뀌어 같은 검증을 거치므로(검증과 기본값이 한 곳), 보여 준 명령을 그대로 다음 분석이나 CI에 쓸 수 있습니다. 공백이 있는 경로는 따옴표로 묶어 보여 줍니다. 분석이 끝나면 `summary.pdf`, `summary.log`, `summary.json`의 경로를 마지막에 알려 줍니다.
- 답을 기다리는 것은 `guide`뿐입니다. 다른 실행 방법은 입력을 기다리지 않으므로 CI와 스크립트는 그대로입니다. 입력이 중간에 끝나면(파이프, Ctrl+D) 종료 코드 1로, `guide`에 옵션을 붙이면 2로 끝나고, 콘솔이 한글을 표시하지 못하면 질문이 영어로 나옵니다.
- `-h`의 맨 위에 "처음이면 `guide`"를 안내하는 줄을 넣었습니다.

### Tested
- `sh tests/run.sh`에 사례 19개를 더했습니다(모두 158개): 표준 입력으로 답을 넣어 경로와 Enter만으로 기본 분석이 끝나고 `summary.pdf`가 생기는지, 틀린 경로, 번호, Java 버전을 다시 묻는지, 보여 준 명령이 `--target`, `--java`, `--baseline`을 담는지, 공백 있는 경로를 따옴표로 묶는지, `n`이면 분석하지 않는지, 입력이 끝나면 종료 코드 1, 옵션을 붙이면 2인지, 빈 경로 안내와 번호 범위, 번호 목록 모양, `q`와 `h`, `-h`가 `guide`를 안내하는지. 새 사례 가운데 16건은 v0.6.28 배포본에서 실패합니다.
- 내장 보안 데이터를 다시 받았고 v0.6.28과 같습니다(OSV 2026-12-08 7,157건, CISA KEV 2026-12-08 1,815건, endoflife.date 2026-12-09, Retire.js 2026-12-09 80개 라이브러리).
- `python3 tests/input_safety.py`, `python3 tests/wcs/verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. wcs 출력 99개가 v0.6.28 배포본과 같습니다. 실제 Java 5 컴파일(182개 클래스)과 실행 검증 통과.
- 전수 테스트: 공용 테스트 환경의 WAR 164개, EAR 안의 WAR 37개, 웹 앱 폴더 287개(모두 488개)를 v0.6.28(Java 17)과 v0.6.29(Java 17, Java 8)로 실행했습니다. 모두 종료 코드 0이었고, 결과 CSV와 `summary.json`(분석 시각과 버전 제외)은 두 버전에서 488개 모두 같습니다. 이번 변경은 대화형 입구만 더한 것이라 분석 결과가 같은 것이 기대한 결과입니다. Java 8과 Java 17의 차이는 이전 릴리스와 같은 14개 입력에서만 나옵니다(디컴파일러의 변수 이름과 형 변환 표기, petstore.war의 줄 번호 하나).

## v0.6.28 (2026-12-09)

`--target`과 `--java` 점검의 판정을 자동화가 믿고 쓸 수 있게 한 버전입니다. `summary.json`의 목표 점검 항목에 근거를 넣었고, 검토에서 찾은 문제 6건을 고쳤습니다. 새 옵션은 없고 서버 설정 분석(wcs) 출력은 v0.6.27과 같습니다.

### Added
- `summary.json`의 `target.items[]`에 세 필드를 더했습니다(스키마는 `appscan-summary/1` 그대로, 기존 키는 바뀌지 않음). `rule`은 릴리스가 바뀌어도 유지되는 규칙 ID(`servlet.version`, `namespace`, `framework.namespace`, `java.class-version`, `java.removed-api.jaxb`, `server.javaee.jpa`, `jndi.names` 등), `evidence`는 판정에 쓴 파일(앱 루트 기준 경로, 없으면 빈 배열), `checked`는 점검을 실제로 했는지입니다. 클래스를 건너뛰었거나 jar를 읽지 못했거나 `--java`를 주지 않아 못 본 항목은 `checked: false`라서, 자동화에서 "문제 없음"과 "확인 못 함"을 가를 수 있습니다. PDF와 `summary.log`의 문장은 그대로입니다.

### Fixed
- `--java 11` 이상에서 JDK에서 빠진 API(JAXB, JAX-WS 등)를 jar 이름만 보고 있다고 판정했습니다. 클래스가 하나도 없는 `saaj-api-1.3.jar`를 `WEB-INF/lib`에 넣으면 `javax.xml.ws.Service`를 쓰는 앱의 차단이 사라지고 `ready: true`가 되었습니다. 이제 jar 안의 클래스에서 앱이 import한 클래스(예: `javax/xml/ws/Service.class`)가 실제로 있는지 확인합니다. 이름은 상관없어서 `shared-api.jar`로 바꾼 jar도 클래스가 있으면 인정하고, 한 API 그룹에서 여러 클래스를 import하면 모두 있어야 합니다. 중첩 클래스(`javax.xml.bind.JAXBElement.GlobalScope`)는 jar의 `JAXBElement$GlobalScope.class`와 맞춥니다.
- 읽을 수 없는 jar(권한 없음 등)는 이름이 맞아도 인정하지 않습니다. 그 API가 들어 있는지 확인하지 못했다는 `변경 필요`(`checked: false`, jar 경로 포함)로 기록하고 `ready`는 `false`입니다. 이전에는 이름만 맞으면 종료 코드 0, `complete`, `ready: true`가 나왔습니다.
- web.xml이 Servlet 6.0(Jakarta EE)인데 코드가 `javax.*`를 import하면 추천은 Tomcat 10.1 이상, `--target tomcat:10.1`은 배포 차단으로 서로 달랐습니다. 이제 추천도 둘을 함께 평가해 `혼용 (javax와 jakarta)`으로 내고, 이유에 `javax.*`를 쓰는 파일을 적습니다. `--target`의 `namespace` 항목 근거에는 그 파일과 web.xml이 함께 들어갑니다.
- `--baseline`에 열 순서를 바꾼 `findings.csv`(예: `file`과 `line` 열을 맞바꾼 것)를 주면 같은 이슈가 해소 1건과 신규 1건으로 집계되었습니다. 헤더 일부만 보고 고정된 열 번호로 읽었기 때문입니다. 이제 헤더 8개 열의 이름과 순서가 모두 맞는지 비교 전에 확인하고, 다르면 종료 코드 2로 끝납니다.

### Changed
- 내장 보안 데이터를 다시 받았습니다(OSV 2026-12-08 7,157건, CISA KEV 2026-12-08 1,815건, endoflife.date 2026-12-09, Retire.js 2026-12-09 80개 라이브러리).
- 클래스가 없는 jar나 읽을 수 없는 jar를 JAXB, JAX-WS용으로 넣어 두고 `Ready`를 받던 앱은 이제 차단이나 `변경 필요`로 나옵니다. 의도한 변화입니다.

### Tested
- `sh tests/run.sh`에 사례 10개를 더했습니다(모두 139개): 규칙 ID, 근거 파일, `checked`가 summary.json에 나오는지(JAXB, 클래스를 건너뛴 경우, namespace), 이름만 같은 jar와 클래스가 있는 jar(`ready` 변화), 이름을 바꾼 jar, `chmod 000`으로 읽을 수 없는 jar, 중첩 클래스 import, Servlet 6.0 web.xml과 javax 코드의 혼용(추천과 `--target`), 열 순서를 바꾼 `--baseline`. 새 사례 가운데 9건은 수정 전 빌드에서 실패하는 것을 확인했습니다. 기존 JAXB 사례의 `jaxb-api-2.3.1.jar`는 클래스가 없는 가짜여서 `JAXBContext.class`를 넣었습니다.
- `python3 tests/input_safety.py`, `python3 tests/wcs/verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개(데이터를 갱신했는데도 기대 결과와 같음) 통과. wcs 출력 99개가 v0.6.27 배포본과 같습니다. 실제 Java 5 컴파일(182개 클래스)과 실행 검증 통과.
- 전수 테스트: 공용 테스트 환경의 WAR 164개, EAR 안의 WAR 37개, 웹 앱 폴더 287개(모두 488개)를 v0.6.27 소스에 새 데이터를 넣어 만든 jar(Java 17)와 v0.6.28(Java 17, Java 8)로 실행했습니다. 모두 종료 코드 0이었고, 결과 CSV와 `summary.json`(분석 시각과 버전 제외)은 두 jar에서 488개 모두 같습니다. 전수 실행은 `--target`을 주지 않아 목표 점검 항목은 이 비교에 들어 있지 않고, 그 부분은 `tests/run.sh`의 사례가 확인합니다. Java 8과 Java 17의 차이는 v0.6.27과 같은 14개 입력에서만 나오며 디컴파일러가 쓴 변수 이름과 형 변환 표기, 그리고 petstore.war의 줄 번호 하나입니다.

## v0.6.27 (2026-12-08)

v0.6.26을 검토해 찾은 문제 5건을 고친 버전입니다. 설정 원문이 콘솔에 찍히던 문제와, 검사하지 않은 것을 `Ready`나 `resolved`로 판정하던 문제가 먼저입니다. 새 옵션은 없고 서버 설정 분석(wcs) 출력은 v0.6.26과 같습니다.

### Security
- WAR를 분석하면 콘솔의 진행 메시지 `analyzing ...`에 파일 경로 대신 `WEB-INF/weblogic.xml`의 원문(주석 포함)이 그대로 찍혔습니다. CI 로그에 운영 설정값이 남을 수 있었습니다(v0.6.25 이전 배포본에도 있던 문제). 이제 폴더와 WAR 모두 파일 경로만 찍습니다.

### Fixed
- `--java 17`만 주고 `--skip:classdecompile`로 클래스를 건너뛰면 분석은 `partial`인데 목표 점검은 `Ready`(`target.ready: true`)였습니다. Java 11에서 JDK에서 빠진 API(JAXB 등)는 클래스의 import로 찾으므로, 클래스를 건너뛰면 쓰는지 알 수 없습니다. 이제 목표 Java가 11 이상이고 분석하지 않은 클래스(생략이나 디컴파일 실패)가 있으면 `변경 필요` 항목으로 알립니다. `--target`을 함께 주면 전처럼 서버 판정의 확인 필요 항목도 나옵니다.
- `--baseline`에서 폴더를 심볼릭 링크로 바꾸면(v0.6.26부터 링크 대상은 읽지 않음) 그 아래에 있던 이전 이슈가 `resolved`로 나왔습니다. 생략한 경로를 파일 하나로만 비교했기 때문입니다. 이제 생략한 경로가 폴더면 그 아래 모든 파일의 이전 항목을 `unverified`로 둡니다. 이름만 같게 시작하는 다른 폴더(`conf`와 `conf2`)는 영향을 받지 않습니다.
- 내려받기용으로 둔 클래스(`downloads/Example.class`) 하나가 앱의 최소 Java를 올렸습니다. Java 8 앱에 Java 17 클래스 하나를 두면 최소 Java가 17이 되고 `--java 8`에서 차단되었습니다(폴더와 WAR 모두). 이제 웹 앱(`WEB-INF`나 `BOOT-INF`가 있는 입력)은 클래스 경로(`WEB-INF/classes`, `BOOT-INF/classes`)의 클래스만 최소 Java에 반영합니다. jar에 이미 적용하던 규칙(`WEB-INF/lib`만)과 같습니다. 서버가 만든 JSP 클래스(`WEB-INF/.warjspwork` 등)도 반영하지 않으며, 이슈 분석에는 전처럼 씁니다. `WEB-INF`나 `BOOT-INF`가 없는 입력은 모든 클래스를 봅니다.
- web.xml이 Servlet 7.0이면 같은 보고서에서 Tomcat 9.0을 추천하면서 목표 점검은 호환되는 Tomcat이 없다고 했습니다. 추천은 Servlet 5.x, 6.x만 jakarta로 보고 나머지를 9.0으로 보냈기 때문입니다. 이제 추천과 `--target` 점검이 같은 호환성 표(9.0은 4.0, 10.1은 6.0, 11.0은 6.1까지)를 쓰고, 표를 넘는 버전은 Tomcat 버전을 `지원 대상 중 추천 없음`으로 표시합니다(`summary.json`의 `tomcatVersion`도 같음).

### Changed
- src README의 릴리스 절차에, 배포 저장소에 넣은 최종 jar로 배포 README의 사용 예제를 실행해 버전과 옵션을 확인하는 단계를 넣었습니다.
- 내장 보안 데이터를 다시 받았고 v0.6.26과 같습니다(OSV 2026-12-07 7,156건, CISA KEV 2026-12-07 1,815건, endoflife.date 2026-12-08, Retire.js 2026-12-08 80개 라이브러리).

### Tested
- `sh tests/run.sh`에 사례 24개를 더했습니다(모두 129개): WAR와 폴더에서 weblogic.xml 원문이 표준 출력과 표준 오류에 없는지, 클래스 속 JAXB와 `--java 17`의 클래스 생략(`--java 8`은 그대로 `Ready`), 심볼릭 링크로 바뀐 폴더의 `--baseline`(NIO와 `--skip:nio`, 이름이 비슷한 `conf2`는 `resolved`), `downloads/`와 `WEB-INF/.warjspwork`의 Java 17 클래스(폴더와 WAR, `WEB-INF`가 없는 폴더는 반영), Servlet 7.0의 추천과 `--target`. v0.6.26 배포본에서는 이 중 15건이 실패합니다.
- `python3 tests/input_safety.py`, `python3 tests/wcs/verify.py` 37개, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. wcs 출력 99개가 v0.6.26 배포본과 같습니다. 실제 Java 5 컴파일(182개 클래스)과 실행 검증 통과.
- 전수 테스트: 공용 테스트 환경의 WAR 164개, EAR 안의 WAR 37개, 웹 앱 폴더 287개(모두 488개)를 v0.6.26(Java 17), v0.6.27(Java 17), v0.6.27(Java 8)으로 실행했습니다. 모두 종료 코드 0이었고, 결과 CSV와 `summary.json`(분석 시각과 버전 제외)은 v0.6.26과 488개 모두 같습니다. 콘솔에 weblogic.xml 원문이 찍힌 입력은 v0.6.26의 73개에서 0개가 되었습니다. Java 8과 Java 17의 차이는 v0.6.26과 같은 14개(디컴파일한 코드 문구)입니다.

## v0.6.26 (2026-12-08)

분석할 앱의 파일을 읽는 방식을 안전하게 바꾼 버전입니다. 설정 XML의 외부 엔티티, 앱 밖을 가리키는 심볼릭 링크, 아주 큰 텍스트 파일 때문에 앱 밖의 내용이 결과에 들어가거나 실행이 멈추지 않게 했습니다. JSP와 설정 파일을 읽는 문자셋을 고르는 `--encoding`을 더했습니다. test_was 앱 488개의 결과와 wcs 출력 99개는 v0.6.25와 같습니다.

### Security
- 서버 설정 분석(wcs)의 XML 파서 세 개(`XmlParser`, `XmlParserForIpl6`, `XmlParserForWsp6`) 중 일부 경로는 외부 엔티티와 외부 DTD를 막지 않았습니다. 설정 파일에 `<!ENTITY x SYSTEM "file:///...">`가 있으면 그 파일의 내용이 출력에 들어갈 수 있었습니다. 이제 세 파서가 같은 설정(보안 처리 켬, 외부 일반 엔티티와 매개변수 엔티티 끔, 외부 DTD 읽지 않음)으로 문서를 만들고, 내장 DTD가 아닌 외부 참조는 빈 내용으로 처리합니다. 파싱하지 못하면 스택 트레이스 대신 `[Error] Unable to parse XML` 한 줄을 출력합니다.
- 디렉터리 안의 심볼릭 링크를 따라가 링크 대상을 분석했습니다(기본 NIO 경로는 링크 수를 세면서 대상도 읽었고, `--skip:nio`는 링크된 폴더 안까지 들어갔습니다). 앱 밖의 설정 파일(예: 다른 앱의 `db.properties`)이 결과에 남을 수 있었습니다. 이제 두 경로 모두 링크의 앱 기준 경로만 기록하고 대상은 읽지 않으며, 분석 상태에 생략으로 남깁니다.

### Added
- `--encoding <문자셋>`: JSP와 설정 파일을 읽을 문자셋을 지정합니다(예: `--encoding MS949`). Java가 지원하지 않는 이름이면 분석 전에 종료 코드 2로 끝납니다.

### Changed
- JSP와 설정 파일의 기본 문자셋을 실행한 PC의 기본 문자셋에서 UTF-8로 바꿨습니다. 같은 앱이 실행한 PC에 따라 다르게 읽히지 않게 하기 위해서입니다. 한국어 Windows에서 EUC-KR이나 MS949로 저장한 앱을 분석하던 경우에는 `--encoding MS949`를 줍니다. 주지 않으면 한글이 깨진 문자로 읽히고 오류로는 나오지 않습니다.
- JSP와 설정 파일은 파일당 8 MiB 문자까지 읽습니다. 넘으면 그 파일을 읽기 실패로 세고(`[Incomplete]`, 종료 코드 3) 나머지는 분석합니다.
- 텍스트를 읽는 코드를 하나로 모았습니다. 파일 맨 앞의 BOM을 빼고, CR, LF, CRLF 줄바꿈을 같게 다룹니다. web.xml 같은 설정 XML은 이미 읽은 문자열을 그대로 파싱해 문자셋을 두 번 바꾸지 않습니다. 디렉터리의 설정 파일을 읽지 못했을 때 오류 메시지만 찍던 경우도 이제 분석 상태의 읽기 실패로 셉니다.
- 내장 보안 데이터: Retire.js 데이터를 다시 받았습니다(2026-12-08 기준 80개 라이브러리, 같은 날 갱신된 항목 하나의 CWE 표기만 바뀜). 라이브러리 취약점(OSV 2026-12-07, 7,156건), CISA KEV(2026-12-07, 1,815건), endoflife.date(2026-12-08)는 새로 받은 데이터가 v0.6.25와 같습니다.
- 배포 README의 KEV 기준일이 2026-11-30, 1,810건으로 남아 있던 두 곳을 2026-12-07, 1,815건으로 고쳤습니다. `THIRD_PARTY_NOTICES.md`의 KEV 날짜(2026.11.30)도 2026.12.07로 고쳤고, v0.6.16 이후 갱신되지 않던 배포 저장소의 `THIRD_PARTY_NOTICES.md`를 jar 안의 것과 같게 맞췄습니다.

### Tested
- `sh tests/run.sh` 105개, `python3 tests/input_safety.py`(외부 엔티티, 디렉터리와 `--skip:nio`의 심볼릭 링크, 8 MiB를 넘는 JSP의 디렉터리와 WAR, 지원하지 않는 문자셋), `python3 tests/wcs/verify.py` 37개, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과.
- wcs 출력 99개가 v0.6.25 배포본과 같습니다.
- 실제 Java 5 컴파일(182개 클래스)과 실행 검증 통과. 실행 검증의 첫 시도는 컨테이너 안의 JVM이 출력 없이 종료 코드 139로 끝났고, 다시 실행한 두 번은 모두 통과했습니다(amd64 에뮬레이션에서 생긴 문제로 봅니다).
- 전수 테스트: 공용 테스트 환경의 WAR 164개, EAR 안의 WAR 37개, 웹 앱 폴더 287개(모두 488개)를 v0.6.25(Java 17), v0.6.26(Java 17), v0.6.26(Java 8)으로 실행했습니다. 모두 종료 코드 0이었고, 결과 CSV와 `summary.json`(분석 시각과 버전 제외)은 v0.6.25와 v0.6.26이 488개 모두 같습니다. Java 8과 Java 17은 14개에서 디컴파일한 코드 문구(변수 이름, 캐스트)가 다르고 그중 1개는 같은 이슈의 줄 번호가 한 줄 다릅니다. 규칙과 파일은 같으며, 디컴파일 결과가 실행한 JDK에 따라 달라지는 것으로 이번 변경과 관계없습니다.

## v0.6.25 (2026-12-08)

내장 보안 데이터를 최신으로 바꾼 버전입니다. v0.6.22부터 v0.6.24까지는 데이터를 새로 받지 않아 12월 2일에서 4일 기준이었습니다. 분석 규칙과 wcs 출력은 v0.6.24와 같습니다.

### Changed
- 라이브러리 취약점 데이터(GitHub Advisory Database의 Maven 권고, OSV 형식)를 2026-12-07 기준 7,156건(13,254행)으로 바꿨습니다(전: 2026-12-02, 7,151건).
- 실제 공격이 확인된 CVE 목록(CISA KEV)은 2026-12-07 기준 1,815건, 지원 종료 주기(endoflife.date)는 2026-12-08 기준입니다.
- JavaScript 라이브러리 데이터(Retire.js 저장소)는 2026-12-08 기준 80개 라이브러리로 바꿨습니다(전: 2026-12-04, 78개).
- `README.md`와 `RELEASE_NOTES.md`에서 "고객사에는 `appscan.jar` 하나만 가져가면 됩니다"를 "실행에는 `appscan.jar` 하나만 있으면 됩니다"로 고쳤습니다.

### Tested
- `sh tests/run.sh` 105개, `python3 tests/wcs/verify.py` 37개, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. wcs 출력 99개는 v0.6.24와 바이트까지 같습니다. 실제 Java 5 컴파일(184개 클래스)과 실행 검증 통과. 앱 전수 테스트는 이번에 하지 않았습니다(코드 변경 없음).

## v0.6.24 (2026-12-08)

v0.6.23의 이관 판정 코드를 검토해 찾은 문제 6건을 고친 버전입니다. 서버 설정 분석(wcs) 출력은 v0.6.23과 같고, 새 옵션은 없습니다.

### Fixed
- `--target`이 지원하지 않는 Servlet 버전을 `Ready`로 표시했습니다. Servlet 6.1을 선언한 앱에 `--target tomcat:10.1 --java 17`을 주면 권장 Tomcat은 11.0인데 목표 환경은 `ready: true`였습니다. 이제 web.xml의 Servlet 버전을 목표 Tomcat의 지원 상한(9.0은 4.0, 10.1은 6.0, 11.0은 6.1)과 대조해 넘으면 배포 차단으로 표시하고 필요한 Tomcat을 적습니다. 어느 Tomcat도 지원하지 않는 버전(7.0 등)은 호환되는 버전을 찾지 못했다고 알립니다.
- jar의 컴파일 Java 버전을 클래스 처음 5개만 읽어, 앞쪽에 Java 8 클래스가 있고 Java 17 클래스가 뒤에 있으면 최소 Java가 낮게 나왔습니다. 이제 모든 클래스의 머리 8바이트를 읽어 가장 높은 버전을 씁니다(`module-info.class`와 `META-INF/versions/`는 전처럼 제외).
- WAR의 맨 앞에 `META-INF/` 같은 디렉터리 항목이 있으면 이후 모든 파일의 경로에 그 이름이 붙어 `WEB-INF`를 알아보지 못했고, `downloads/`에 둔 jar까지 최소 Java에 반영했습니다. 이제 WAR의 파일 목록은 항목 이름 그대로(앱 루트 기준) 저장하며, 디렉터리 항목의 유무와 순서가 결과에 영향을 주지 않습니다.
- web.xml의 Servlet 버전을 줄 단위 텍스트로 읽어 표기에 따라 결과가 달랐습니다. XML 선언과 `<web-app>`이 한 줄이면 선언의 `version="1.0"`을, 작은따옴표 속성은 못 읽었고, `version="6&#46;1"`처럼 문자 참조를 쓰면 다른 값으로 읽었습니다. 이제 파싱한 문서의 루트 요소 `version` 속성을 읽고, 속성이 없을 때만 DOCTYPE의 DTD로 판단합니다. 파싱하지 못한 web.xml만 텍스트로 읽습니다. 그 결과 여러 줄 DOCTYPE와 `j2ee/dtds/` 주소의 DTD(Servlet 2.2, 2.3)도 읽고, 설정값 문자열(`version="2.5"` 등)을 Servlet 버전으로 잘못 읽던 경우가 사라집니다.
- `javax.transaction.xa.Xid`처럼 JDK가 제공하는 타입을 쓰는 것만으로 JTA 구현체 누락과 jakarta 변환 필요로 차단되었습니다. 이제 `javax.transaction.xa`는 네임스페이스 변환과 JTA 판정에서 뺍니다. `UserTransaction` 같은 JTA 타입은 전처럼 셉니다.
- `summary.pdf`와 README가 jar의 Java 버전을 "클래스 몇 개"로 확인한다고 적었습니다. 실제 검사 범위인 모든 클래스의 머리로 고쳤습니다.

### Tested
- 전수 테스트: 공용 테스트 환경의 WAR 156개와 폴더 284개를 v0.6.23 배포본과 비교했습니다. 모두 정상 종료했고, 결과가 달라진 29건은 모두 위 수정에 해당합니다(web.xml 버전을 읽지 못하던 22건과 잘못 읽던 3건의 정정, `javax.transaction.xa`가 JTA에서 빠진 3건과 그에 따른 권장 서버 변화). 나머지는 `--skip:classdecompile`에서 최소 Java가 다른 것으로 검사 기준에 따른 차이입니다.
- `sh tests/run.sh`에 사례 13개를 더했습니다(모두 105개): Servlet 6.1과 7.0의 목표 판정, 한 줄 XML 선언과 작은따옴표와 문자 참조의 버전, `javax.transaction.xa`와 `UserTransaction`, 순서가 다른 두 jar 각각의 최소 Java, WAR와 폴더에서 `downloads/`의 jar. v0.6.23 배포본에서는 이 중 6건이 실패합니다.
- v0.6.23 배포본과 비교: wcs 출력 99개가 바이트까지 같고, 실제 WAR 하나의 결과 파일 11개가 같으며 `summary.pdf`는 분석 시각과 위 문구만 다릅니다. `verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. 실제 Java 5 컴파일(184개 클래스)과 실행 검증 통과.

## v0.6.23 (2026-12-08)

정한 목표 환경으로 갈 수 있는지 점검하는 `--target`, 서버별 JNDI 대조표, 자동화용 `summary.json`을 더하고, 공용 테스트 환경의 앱 440개와 서버 8종에 대한 전수 테스트에서 찾은 문제 3건을 고친 버전입니다. 새 옵션을 쓰지 않으면 종료 코드와 기존 결과 파일은 아래 Fixed 항목 말고는 v0.6.22와 같고, 서버 설정 분석(wcs) 출력도 같습니다.

### Added
- `--target tomcat:<버전>`과 `--java <릴리스>`: 정한 환경 기준으로 점검합니다. Tomcat은 `9`, `9.0`, `10`, `10.1`, `11`, `11.0`을 받고, 둘 중 하나만 줘도 됩니다.
  - 점검 항목: Tomcat으로 갈 수 없게 하는 기능(EJB, 구현체 없는 JPA 등), javax와 jakarta 네임스페이스, Spring과 Spring Boot 세대, 앱과 라이브러리가 요구하는 Java, Tomcat이 요구하는 Java, Java 11에서 JDK에서 빠진 API(JAXB, JAX-WS, activation, CORBA)를 쓰는데 jar가 없는 경우, `--wcs`를 함께 줬을 때 서버에 없는 JNDI 이름.
  - 결과는 `배포 차단`, `변경 필요`, `확인됨`으로 나뉘어 요약 표(`Target`, `Target : Result`가 `Ready`, `Changes needed (n)`, `Blocked (n)`), `summary.pdf`의 결론 페이지, `summary.json`에 나옵니다. 분석이 완전하지 않으면 변경 필요 항목으로 알립니다.
  - 종료 코드는 바꾸지 않습니다. 값이 잘못되면 분석 전에 종료 코드 2로 끝납니다.
- `--wcs`를 여러 번 주면 JNDI 대조표가 서버 설정 파일마다 한 열씩 `등록됨`, `없음`, `확인 불가`(리소스 표가 없는 설정)를 보여 줍니다. 클러스터의 한 노드에만 리소스가 빠진 경우가 드러나고, 결론 페이지에 일부 서버 설정에만 있는 이름의 수가 나옵니다.
- `summary.json`: 결과 폴더에 고정 필드의 요약을 냅니다(`"schema": "appscan-summary/1"`). 현재 서버와 권장 서버, Tomcat 버전, 최소 Java, 분석 완전성, 이슈 수, 라이브러리와 취약점 수, `--baseline` 대비 건수, `--wcs` 대조 건수, `--target` 결과가 들어 있습니다. 문자열은 다른 결과 파일처럼 마스킹을 거칩니다.

### Fixed
- WAR 입력에서 `WEB-INF/classes` 밖에 있는 클래스(JEUS가 만든 `WEB-INF/.warjspwork`의 JSP 클래스 등)가 메서드 본문 없이 디컴파일되어 그 안의 이슈가 빠졌습니다. 분석한 클래스 수에는 포함되어 누락이 드러나지 않았고, 같은 앱을 폴더로 주면 찾았습니다(한 샘플은 폴더 119건, WAR 85건). 이제 클래스 파일에 적힌 이름으로 그 클래스를 찾아 두 입력의 결과가 같습니다.
- `--wcs`의 JNDI 대조가 WebLogic 8.1 출력(`-t wls8`)의 데이터소스 표를 알아보지 못해 `확인할 수 없음`으로 나왔습니다. 이제 그 표의 `JNDI Name` 칸을 읽습니다.
- WAR 안에 같은 이름의 항목이 두 번 들어 있으면(WebLogic 9.2의 `datasync.war`) 그 파일을 두 번 세어 같은 이슈가 두 줄 나왔습니다. 이제 한 번만 셉니다.
- 코드의 `lookup("java:comp/env")`와 `lookup("jdbc/" + name)`처럼 이름 전체가 아닌 문자열이 JNDI 대조표에 `comp/env`, `jdbc/`라는 이름으로 올라왔습니다. 이제 접두어뿐인 이름과 다른 값을 이어 붙이는 문자열은 대조하지 않습니다.

### Known
- WebLogic 9.2, 10.3을 `-t wls9`로 읽은 출력에는 JNDI 이름이 없어 대조가 `확인 불가`로 나옵니다. 10.3은 `-t wls12`로 읽으면 대조됩니다.
- JEUS 5, 6(`-t jus6`)의 애플리케이션 표는 wcs를 실행한 Java에 따라 순서가 다를 수 있습니다. 내용은 같습니다.

### Tested
- 전수 테스트: 공용 테스트 환경의 WAR 156개(EAR 안의 WAR 포함)와 풀린 웹 앱 폴더 284개를 각각 네 가지(기본, `--skip:classdecompile`, v0.6.22 배포본, WAR를 푼 폴더)로 실행했습니다. 모두 정상 종료했고, v0.6.22와 결과가 다른 것은 위 첫 번째 수정에 해당하는 WAR 2개뿐입니다.
- 서버 설정: WebLogic 8.1, 9.2, 10.3.6, WebSphere 8.5.5, 9.0.5, JEUS 5, 6, Tomcat 9의 설정에 대한 wcs 출력이 v0.6.22와 같습니다. 각 서버를 띄워 그 서버의 Java로도 실행했습니다: Java 1.5(WebLogic 8.1, 9.2, JEUS 5, 6)에서 wcs 정상과 앱 분석의 Java 7 안내, Java 7(WebLogic 10.3.6)과 Java 8(Tomcat 9, WebSphere 8.5.5, 9.0.5)에서 wcs, 프로세스 정보, 앱 분석, PDF 정상.
- `sh tests/run.sh`에 사례 20개를 더했습니다(모두 92개): 서버별 대조표, `--target`과 `--java`의 판정과 잘못된 값, `summary.json` 필드, `WEB-INF/classes` 밖의 클래스(폴더와 WAR), WebLogic 8.1 데이터소스 표.
- v0.6.22 배포본과 비교: wcs 출력 99개가 바이트까지 같고, 실제 WAR 하나의 결과 파일 11개와 `summary.pdf`가 같습니다. `verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. 실제 Java 5 컴파일(184개 클래스)과 실행 검증 통과.

## v0.6.22 (2026-12-07)

같은 앱인데 jar의 위치, 디컴파일 옵션, 입력 형식(폴더나 WAR)에 따라 판정이 달라지던 세 가지와, 디버그 출력에 jar의 MANIFEST 원문이 나오던 문제를 고친 버전입니다. 서버 설정 분석(wcs) 출력은 v0.6.21과 같습니다.

### Fixed
- 앱이 읽지 않는 jar가 권장 서버를 바꿨습니다. JPA를 쓰고 구현체가 없는 앱(`Java EE Compliant`)의 `downloads/` 폴더에 `hibernate-core-5.4.0.Final.jar`라는 이름의 jar만 넣어도 `Apache Tomcat`으로 바뀌었습니다. 이제 구현체(JPA, JAX-RS, JAX-WS, JTA, JMS), Spring과 Spring Boot 버전, 라이브러리의 Java 버전은 `WEB-INF/lib`나 `BOOT-INF/lib` 바로 아래의 jar에서만 봅니다. 클래스 충돌 검사와 같은 규칙입니다. SBOM, `libraries.csv`, 취약점 목록은 전처럼 모든 jar를 기록합니다. `WEB-INF`와 `BOOT-INF`가 없는 입력(jar만 모은 폴더)은 전처럼 모든 jar를 봅니다.
- `--skip:classdecompile`에서 최소 Java 버전이 낮게 나왔습니다(Java 11로 컴파일한 앱이 8). 클래스 버전을 디컴파일할 때만 읽었기 때문입니다. 이제 파일 목록을 읽을 때 클래스 파일의 첫 8바이트에서 읽으므로 디컴파일 여부와 상관없이 같습니다. 폴더 입력도 WAR 입력처럼 `WEB-INF/classes` 밖의 클래스까지 봅니다. 가장 높은 버전의 클래스가 여럿이면 근거에 적는 예시는 이름순 첫 번째입니다(전에는 읽은 순서라 실행 방식에 따라 달랐음).
- 폴더 입력의 디버그 출력(`-d`)이 jar마다 `MANIFEST.MF` 원문을 찍어, 사용자 정의 속성에 넣은 키나 비밀번호가 콘솔에 남을 수 있었습니다. 이제 jar 경로와 식별한 이름만 찍습니다.
- `WEB-INF/examples/ibm-web-bnd.xml`처럼 하위 폴더에 든 예제 설정 파일을 WAR 입력에서만 배포 설정으로 보아, 같은 앱의 현재 서버가 폴더 입력은 `Unknown`, WAR 입력은 `WebSphere`였습니다. 이제 두 입력 모두 앱 기준 경로로 보고, 서버 전용 설정 파일은 `WEB-INF` 바로 아래에 있을 때만 인정합니다. `struts-config.xml`은 하위 폴더에 두는 경우가 많아 `WEB-INF` 아래 어디에 있어도 보며, 폴더 입력에서도 찾습니다.

### Tested
- `sh tests/run.sh`에 회귀 사례 7개를 더했습니다(모두 72개): `downloads/`의 Hibernate 이름 jar(폴더와 WAR), `--skip:classdecompile` 유무와 폴더, WAR 네 가지 실행의 최소 Java, `-d`에서 MANIFEST 사용자 정의 속성의 값, `WEB-INF/examples/`와 `WEB-INF/`의 `ibm-web-bnd.xml`(폴더와 WAR). v0.6.21 배포본에서는 5건이 실패하고 이번 버전에서 모두 통과합니다.
- 0.6.21 배포본과 비교: wcs 출력 99개가 바이트까지 같고, 실제 WAR 하나의 결과 파일 11개가 같으며(SBOM은 UUID와 시각만 다름), `summary.pdf`는 최소 Java 근거의 예시 클래스 이름만 다릅니다. `verify.py`, audit 79개, `pdf_check`, MaskTest, 샘플 13개 통과. 실제 Java 5 컴파일(184개 클래스)과 실행 검증 통과.

## v0.6.21 (2026-12-07)

서버 설정 분석(wcs) 결과를 PDF로 볼 수 있게 하고, 분석 누락이 해소로 기록되던 문제와 비밀값이 로그에 남던 문제를 고친 버전입니다. wcs 결과만 PDF로 만들 수도 있고, 애플리케이션 분석 보고서에 함께 실어 앱이 쓰는 JNDI 이름이 서버에 등록되어 있는지 대조할 수도 있습니다. 새 옵션을 쓰지 않으면 wcs 출력은 v0.6.20과 같고, 애플리케이션 분석 결과는 아래 Fixed 항목 말고는 같습니다.

### Added
- `java -jar appscan.jar wcs-pdf [-o out.pdf] <wcs 출력> ...`: 서버에서 저장한 wcs 출력(`wcs ... > tomcat.txt`)을 PDF로 만듭니다. Java 7 이상에서 실행하므로, wcs는 서버(Java 5 이상)에서 돌리고 PDF는 출력을 가져온 PC에서 만듭니다. 표지, 목차(파일이 여러 개일 때), PDF 책갈피가 붙고, 출력의 제목과 표를 PDF 표로 옮깁니다.
  - 칸이 많아 한 줄에 들어가지 않는 표는 행이 5개 이하면 행과 열을 바꿔 그리고(Tomcat Connector는 `port | 8080 | 8443 | 8009`), 행이 많으면 글자를 최소 7pt까지 줄입니다.
  - httpd 지시자 목록은 파일, 범위(`IfModule ...`, `VirtualHost ...`), 지시자, 값의 4칸 표로 정리합니다.
  - 입력은 UTF-8, 기본 문자셋, MS949, UTF-16(Windows PowerShell의 `>`)을 읽고, 손으로 고친 파일에 비밀값이 있어도 다시 가립니다. wcs 결과(제목이나 표)가 없는 파일은 종료 코드 2로 알립니다.
- `--wcs <wcs 출력>`(여러 번 가능): 애플리케이션 분석의 `summary.pdf`에서 이슈 상세 앞에 `Server Configuration` 절을 넣습니다.
  - 절 첫머리에서 앱이 쓰는 JNDI 이름(`web.xml`의 `resource-ref`, 코드의 `lookup("...")` 문자열, `java:comp/env/` 등은 떼고)을 서버에 등록된 리소스의 JNDI 이름 칸(Tomcat `Resource`의 name, WebLogic과 WebSphere `DataSource`의 jndi, JEUS의 export-name 등)에서만 찾습니다. 배포 경로처럼 다른 칸에 같은 글자가 있어도 등록으로 보지 않습니다. 찾지 못한 이름은 `찾지 못함`, 리소스 표가 없는 설정만 주면 `확인할 수 없음`으로 표시합니다.
  - 결론 페이지의 판정 범위 아래에 함께 실은 서버 설정과 찾지 못한 이름의 수가 나옵니다.
  - 파일이 없으면 종료 코드 1, wcs 출력이 아니면 2로 분석 전에 끝납니다.

### Fixed
- 폴더를 열지 못하면(권한 없음 등) 파일 목록 읽기가 거기서 멈춰 나머지 폴더를 분석하지 않았는데도 종료 코드 0으로 끝났고, `--baseline`은 그 아래의 이전 항목을 해소(resolved)로 표시했습니다. `--skip:nio`에서는 예외로 종료 코드 1이 났습니다. 이제 그 폴더만 건너뛰고 나머지를 계속 읽으며, 경로와 사유를 `[Incomplete]`와 표준 오류에 남기고 종료 코드 3으로 끝납니다. 그 폴더 아래의 이전 항목은 미확인(unverified)입니다.
- `webxml.log`의 context-param과 init-param 표가 값을 그대로 적어, `db.password` 같은 값과 Oracle URL의 비밀번호가 결과 파일에 남았습니다. 이제 이름이 비밀값 이름이면 값 전체를, 아니면 값 안의 URL 비밀번호와 토큰을 `****`로 바꿉니다.
- 디버그 출력(`-d`)이 마스킹 없이 나왔고, web.xml 전체, 읽은 파일의 모든 줄, 디컴파일한 소스, XML 요소의 값을 찍었습니다. 이제 모든 디버그 줄이 마스킹을 거치고, 파일 내용 대신 파일 이름, 요소 이름, 길이만 찍습니다(값만 따로 찍히면 비밀번호인지 알 수 없기 때문).
- 디렉터리 입력에서 애플리케이션 루트의 `pom.properties`(Maven 빌드 정보)를 알아보지 못해 `overview.log`의 Known Component에 Maven이 WAR 입력에서만 나왔습니다. 이제 두 입력 모두 앱 기준 경로로 같게 나옵니다.

### Tested
- `sh tests/run.sh`에 위 수정의 회귀 사례를 더했습니다: 열지 못한 폴더(NIO와 `--skip:nio` 모두 종료 코드 3, 이전 항목 미확인), `-d`의 세 가지 출력 수준에서 web.xml, 프로퍼티, JSP에 넣은 비밀값이 콘솔, 결과 파일, PDF 어디에도 없는지(폴더와 WAR), 같은 앱의 폴더와 WAR에서 Maven 표시가 같은지, 배포 경로에만 있는 JNDI 이름을 등록으로 보지 않는지. 모두 v0.6.20 배포본에서는 실패하고 이번 버전에서 통과합니다. `MaskTest`에 이름과 값을 따로 쓰는 경우 7항목을 더했습니다.
- `tests/wcs/pdf_check.py`(새로 추가): 샘플과 audit 출력 83개를 PDF로 만들어, PDF에서 다시 뽑은 텍스트에 원래 출력의 모든 제목, 표 칸, 텍스트 줄이 있는지 확인합니다. 다른 입력의 PDF와 비교하면 누락을 잡는 것도 확인했습니다. 오류만 찍힌 실행 결과 15개는 거부, 손으로 넣은 비밀값 마스킹, UTF-16과 MS949 한글 입력, 여러 입력과 목차, 옵션 오류도 확인합니다.
- `sh tests/run.sh`에 `--wcs`(JNDI 대조 결과, 결론 문장, 서버 설정 표), `--wcs` 파일 없음과 잘못된 파일, `wcs-pdf` 사례를 더했습니다. 실제 Java 5에서 `wcs-pdf`가 Java 7 이상이 필요하다고 알리는지도 확인합니다.
- 0.6.20 배포본과 비교: wcs 출력 99개가 바이트까지 같고, 실제 WAR 하나의 결과 파일이 같으며(SBOM은 UUID와 시각만 다름), `summary.pdf`는 내부 구조까지 같습니다(문서 ID만 다름). 이 WAR에는 비밀값 이름의 context-param이 없어 `webxml.log`도 같습니다. `verify.py`, audit 79개, MaskTest, 샘플 13개 통과. 실제 Java 5 컴파일(184개 클래스)과 실행 검증 통과.

## v0.6.20 (2026-12-07)

v0.6.19에서 합치지 않고 남겨 두었던 공통 코드를 메서드 단위로 정리하고, 출력의 줄 끝을 OS 기본값 하나로 맞춘 버전입니다. 애플리케이션 분석 결과와 서버 설정 분석 결과의 내용은 v0.6.19와 같습니다.

### Changed
- 서버 설정 분석(wcs) 출력의 줄 끝이 실행한 OS의 방식을 따릅니다. Linux와 Unix에서 표의 줄이 `\r\n`으로 끝나 vi에서 `^M`이 보이고 grep의 `$`가 맞지 않던 것이 이제 모든 줄 `\n`입니다. 줄이 끊기는 위치, 빈 줄, 내용은 같습니다. Windows는 이전처럼 모든 줄이 `\r\n`입니다. appscan은 원래 OS 기본값을 썼습니다.
- 줄 끝은 공통 유틸의 `LineEnd.NL` 하나만 씁니다. 출력 코드에는 줄 끝 문자를 직접 쓰지 않습니다.
- `StringUtil`, `ValueUtil`, `FileOpen`, `TableStringUtil`을 공통 유틸에 한 벌만 둡니다. 같은 동작은 합치고, 다른 동작은 메서드를 나눴습니다. `rpad`와 `lpad`는 자르지 않고 `rpadTrim`과 `lpadTrim`은 자르며, `FileOpen.openText`는 wcs의 UTF-8 판별로 읽습니다. 긴 값을 자를지는 각 도구가 정합니다(`TableStringUtil.cut`). appscan에만 필요한 설정 줄 해석은 `AppValueUtil`로 옮겼습니다.

### Tested
- `tests/wcs/compare.py`에 `--ignore-cr`를 더했습니다. 0.6.19 배포본과 wcs 출력 99개를 비교해 `\r`을 무시하면 모두 같고, 바이트 그대로 비교하면 표 줄 끝의 `\r`만 다릅니다(6개).
- `verify.py`에 줄 끝 테스트를 더했습니다(37개 통과). 4개 제품에서 출력에 `\r`이 없고, `-Dline.separator`로 Windows 방식을 주면 모든 줄이 `\r\n`으로 끝납니다.
- `sh tests/run.sh` 53개 통과, `python3 -I tests/samples/run.py` 13개 이전과 같음, `audit_parsers.py` 79개 통과, `MaskTest` 통과. 실제 WAR 하나의 결과 파일 12종이 0.6.19와 같습니다(SBOM은 실행마다 바뀌는 UUID와 시각만 다름).
- 실제 Java 5 `rt.jar`로 컴파일(184개 클래스)과 실제 Java 5 실행 검증을 통과했습니다.

## v0.6.19 (2026-12-07)

appscan과 wcs가 따로 갖고 있던 공통 코드를 하나로 정리하고, wcs 출력에 appscan의 토큰 마스킹을 적용한 버전입니다. 애플리케이션 분석 결과는 Oracle `oci` URL의 비밀번호를 가리는 것 말고는 v0.6.18과 같습니다.

### Changed
- 공통 유틸 `io.sarc.sarcutil`을 Java 5로 컴파일하고 두 도구가 함께 씁니다. 배너(`Logo`, `Version`), 로그(`LogUtil`), `FileUtil`, `NetworkUtil`, `ListStack`, `XmlElement`는 한 벌만 남기고 wcs 사본을 지웠습니다. 쓰지 않던 wcs 사본(`MapUtil`, `TableStringUtil`)도 지웠습니다.
- appscan 설정에 묶이거나 Java 7 API를 쓰는 유틸(파일 읽기, zip, web.xml 파서, 표 출력)은 `io.sarc.appscan.util`로 옮겼습니다. 공통 패키지는 어느 도구의 클래스도 참조하지 않습니다.
- 이름은 같아도 동작이 다른 것(`ValueUtil`, `FileOpen`의 문자셋 판별, 긴 값을 자르는지가 다른 표 출력)은 출력이 바뀌지 않도록 합치지 않았습니다.

### Fixed
- 서버 설정 분석에서 AWS 액세스 키, GitHub, GitLab, Slack, Google API, Stripe, npm, PyPI 토큰이 키 이름에 password나 secret이 없으면 그대로 출력되었습니다(예: `setenv.sh`의 `-Daws.accessKeyId=...`). 이제 애플리케이션 분석과 같은 규칙으로 앞 4자만 남기고 `AKIA****`처럼 가립니다. 표 칸과 모든 콘솔 줄에 적용되며 두 번 적용해도 결과가 같습니다. `secretRequired` 같은 설정 이름과 일반 설정값은 그대로 보입니다.
- 애플리케이션 분석의 Oracle URL 비밀번호 마스킹이 `jdbc:oracle:thin:`만 보았습니다. 이제 `oci` 등 다른 드라이버의 `사용자/비밀번호@`도 가립니다(서버 설정 분석과 같은 규칙).
- 서버 설정 분석의 진행 시각이 `2026-12-341`처럼 1년 중 며칠째로 찍혔습니다(iPlanet). 이제 `2026-12-07`입니다.

### Tested
- `tests/wcs/compare.py`(새로 추가): 0.6.18 배포본과 wcs 출력 99개(제품 샘플, 도움말, 잘못된 입력 포함)를 줄 단위로 비교해, 위 날짜 줄 말고는 같습니다. 디버그 출력(`-d`)과 appscan 디버그 출력(`-d -v 2`)도 걸린 시간 말고는 같습니다.
- `tests/wcs/MaskTest.java`(새로 추가): 두 도구의 마스킹 23항목. 이전 jar에서는 새로 채운 4항목만 실패합니다. `verify.py`에 시작 스크립트의 토큰이 출력되지 않는 사례를 더했습니다(36개 통과).
- `tests/wcs/java5/compile-java5.sh`(새로 추가): Java 5 부분 185개 클래스를 실제 Java 5의 `rt.jar`만으로 컴파일합니다. 기존 패턴 검사가 놓치는 Java 6 API(`File.getUsableSpace`)를 잡는 것을 확인했습니다. 실제 Java 5 실행 검증도 통과합니다.
- `sh tests/run.sh` 53개 통과, `python3 -I tests/samples/run.py` 13개 이전과 같음. 실제 WAR 하나의 결과 파일 12종이 0.6.18과 같습니다.

## v0.6.18 (2026-12-07)

WAS와 웹 서버 설정 분석기 wcs를 appscan에 넣은 버전입니다. 실행에는 `appscan.jar` 하나만 있으면 됩니다. 애플리케이션 분석 결과는 v0.6.17과 같습니다.

### Added
- `java -jar appscan.jar wcs [옵션]`으로 wcs v0.7.18과 같은 기능을 실행합니다. 옵션, 지원 제품, 출력, 종료 코드는 그대로이며 사용법은 배포 저장소 [README](https://github.com/sarcio/appscan)에 애플리케이션 분석과 함께 장마다 나눠 적었습니다. 따로 배포하던 `wcs.jar`는 v0.7.18로 지원을 마쳤습니다.
- wcs 부분은 Java 5에서 실행됩니다. jar가 처음 실행하는 클래스와 wcs는 Java 5 형식으로, 나머지는 지금처럼 Java 7 형식으로 컴파일합니다. Java 5나 6에서 `wcs` 없이 실행하면 `UnsupportedClassVersionError` 대신 Java 7 이상이 필요하다고 알리고 종료 코드 1로 끝납니다.
- `-h` 도움말 끝에 wcs 실행 방법을 적습니다.

### Changed
- jar의 Main-Class가 `io.sarc.launch.Main`(시작 클래스)으로 바뀌었습니다. `java -jar appscan.jar -f ...`로 실행하는 방법은 같습니다.
- wcs 배너의 버전은 appscan 버전(0.6.18)을 표시합니다.

### Tested
- `sh tests/run.sh`: 53개 사례 모두 통과(`wcs` 실행 사례 추가).
- wcs 테스트(`tests/wcs`로 옮김): `verify.py` 35개, `audit_parsers.py` 79개 모두 통과. 샘플 설정 22가지로 wcs v0.7.18 jar와 출력을 비교해 배너 버전과 Usage 줄 말고는 같습니다.
- 실제 Java 5(1.5.0_14)에서 `wcs`로 제품 샘플 21가지 실행과 비밀값 미출력을 확인하고, `wcs` 없이 실행하면 Java 7 필요 안내로 끝나는 것을 확인했습니다. Java 6에서도 같은 안내가 나오고, Java 7에서는 appscan이 실행됩니다.
- `python3 -I tests/samples/run.py`: 13개 샘플 모두 이전과 같습니다. 실제 WAR 하나를 v0.6.17과 이 버전으로 Java 17에서 분석해 `findings.csv`가 같고, Java 8에서도 두 버전이 같은 것을 확인했습니다. 분석 코드는 바꾸지 않아 WebLogic, WebSphere 예제는 다시 돌리지 않았습니다.

## v0.6.17 (2026-12-04)

v0.6.16 검토에서 나온 문제를 고친 버전입니다. 보고서에 토큰 일부가 남던 문제와, 검사하지 못한 항목이 해소로 바뀌던 문제가 가장 중요합니다.

### Fixed
- 요청값 흐름(`SEC-SQL-FLOW`, `SEC-XSS-FLOW`)의 근거에서 긴 줄을 100자로 줄인 뒤에 마스킹해, 잘리는 자리에 걸린 토큰은 형식이 깨져 앞부분이 `findings.csv`, `issue.log`, PDF에 남았습니다. 이제 줄 전체를 먼저 마스킹하고 줄입니다.
- 8MB를 넘어 읽지 않은 JavaScript 파일이 아무 기록 없이 빠져, `--baseline`으로 비교하면 그 파일의 `SEC-VULN-JS`가 해소로 나왔습니다. 이제 분석 범위 표의 JavaScript 행에 생략으로 세고, 분석 상태의 `[Note]`에 경로를 남기며, 이전 항목은 미확인으로 나옵니다. 키 파일도 같습니다. JavaScript와 키 파일을 읽지 못하면 그 행의 실패로 세고(이전에는 설정 파일 실패 수에 더했음) 종료 코드 3입니다.
- `--jsdb`에 Retire.js 데이터가 아닌 JSON 객체(`{"settings":{"enabled":true}}`)를 주면 그 객체를 라이브러리로 받아 종료 코드 0으로 끝나고, JavaScript 취약점을 하나도 찾지 못했습니다. 이제 취약점 목록과 쓸 수 있는 식별 규칙을 가진 항목이 하나도 없으면 종료 코드 2입니다. 내장 데이터를 읽지 못하는 경우도 분석 상태에 문제로 남깁니다.
- 숫자 변환이 식 전체를 안전한 값으로 만들어, `q + Integer.parseInt("1")`처럼 요청값에 숫자를 이어 붙인 값의 출력을 놓쳤습니다. 이제 숫자 변환과 HTML 인코딩은 그 호출의 인자에만 적용되고, 이어 붙인 다른 값은 그대로 따라갑니다. `Integer.valueOf(x)`는 숫자 변환으로 봅니다(`String.valueOf`만 값을 그대로 넘김).
- 입력 안의 다른 앱 폴더(`examples/WEB-INF/lib`, `examples/WEB-INF/classes`)를 이 앱의 클래스 경로로 보고 `CLASS-CONFLICT`를 냈습니다. 이제 WAR와 디렉터리 모두 입력 루트 기준 상대 경로로 바꿔, 루트 바로 아래의 `WEB-INF/classes`와 `WEB-INF/lib`만 비교합니다.
- SBOM에서 shaded jar 안의 Maven 좌표마다 구성요소를 만들고 각각에 jar 전체의 해시를 붙였습니다. 그 해시는 어느 라이브러리의 공개 체크섬과도 다릅니다. 이제 파일마다 구성요소 하나에 해시를 한 번 적고, 안에서 식별한 라이브러리는 해시 없이 그 아래 구성요소로 넣어 `dependencies`로 잇습니다. 여러 라이브러리가 든 JavaScript 번들도 같습니다.

### Tested
- `sh tests/run.sh`: 52개 사례 모두 통과. 위 여섯 문제를 재현하는 사례(자르는 자리에 걸린 토큰, 8MB를 넘긴 jQuery와 `--baseline`, 설정 객체만 든 `--jsdb`, 숫자를 이어 붙인 요청값, `examples/WEB-INF`의 jar와 클래스, `pom.properties`가 둘인 jar의 SBOM)를 더했고, 모두 v0.6.16 jar에서는 실패합니다.
- `python3 -I tests/samples/run.py`: 13개 샘플 모두 이전과 같습니다. WebLogic 예제 123개와 WebSphere 앱 78개도 v0.6.16과 판정, 종료 코드, 규칙별 건수가 같습니다.

## v0.6.16 (2026-12-04)

납품받은 WAR 하나로 볼 수 있는 범위를 넓힌 버전입니다. 이관 쪽에 클래스 충돌을, 보안 쪽에 JavaScript 라이브러리, 개인키와 토큰, 요청값 흐름을 더하고 SBOM을 내보냅니다. 모두 네트워크 없이 동작합니다.

### Added
- 클래스 충돌(`CLASS-CONFLICT`, 이관 항목): `WEB-INF/classes`와 `WEB-INF/lib`의 jar, 또는 jar끼리 이름이 같고 내용이 다른 클래스를 놓인 곳의 조합마다 한 건으로 알립니다. Tomcat은 `WEB-INF/classes`를 먼저 읽고 jar끼리는 순서를 정하지 않아, WebLogic이나 WebSphere에서 맞춰 둔 로딩 순서가 달라질 수 있기 때문입니다. jar 항목의 CRC와 크기로 비교해 jar를 다시 풀지 않습니다. 같은 라이브러리의 두 버전, `commons-logging`과 `jcl-over-slf4j`나 `spring-jcl`, `aopalliance`와 `spring-aop`, 같은 표준 API의 다른 배포판은 권장 조치에 무엇을 빼면 되는지 적습니다. 내용까지 같은 중복은 `duplicate_classes.csv`에만 남깁니다. `WEB-INF/lib` 밖의 jar(애플릿, OSGi 번들)는 웹 앱이 로드하지 않으므로 뺍니다.
- JavaScript 라이브러리 취약점(`SEC-VULN-JS`): WAR의 `.js`와 jar의 `META-INF/resources/`(WebJars)를 Retire.js 저장소 데이터(78개 라이브러리, 2026-12-04 받음, jar 내장)로 식별해 대조합니다. 해시, 파일 내용, 파일 이름, 경로 순서로 식별하고 어떤 방법이었는지 근거에 적습니다. 버전을 찾지 못한 라이브러리 파일은 `javascript.csv`에 버전 미확인으로만 남깁니다. `--jsdb <jsrepository.json>`으로 새로 받은 데이터를 쓸 수 있습니다(파일 없음은 종료 코드 1, 형식이 다르면 2). 패턴 하나가 파일 하나에 0.5초를 넘으면 그 방법만 건너뜁니다.
- 개인키와 토큰(`SEC-PRIVATE-KEY`): 개인키가 든 PEM과 키 파일, 개인키나 비밀 키가 든 JKS와 JCEKS(암호 없이 항목 종류만 읽음), PKCS#12 파일, 코드와 설정의 개인키 블록과 형식이 알려진 토큰(AWS, GitHub, GitLab, Slack, Google API, Stripe, npm, PyPI). 인증서만 든 파일과 트러스트 스토어는 알리지 않습니다. 근거에는 종류와 설정 이름만 적고, 토큰은 모든 출력에서 앞 4자만 남기고 가립니다. 토큰이 유효한지는 확인하지 않습니다.
- 요청값 흐름(`SEC-SQL-FLOW`, `SEC-XSS-FLOW`): 요청값이 한 메서드(한 JSP) 안에서 대입, 이어 붙이기, `StringBuilder`를 거쳐 SQL 실행이나 응답 출력까지 가면 "읽은 곳 → 조합한 곳 → 쓴 곳"을 줄 번호로 적습니다. `?` 매개변수, 숫자 변환, HTML 인코딩, 다른 메서드에 인자로 넘긴 값(`map.get(id)`), 커스텀 태그 속성, `System.out`은 제외합니다. 클래스는 디컴파일한 소스의 줄 번호라고 근거에 적습니다.
- SBOM `bom.cdx.json`(CycloneDX 1.5): jar마다 WAR 안의 경로, SHA-1, SHA-256, 식별한 Maven 좌표와 패키지 URL, 식별 방법, 컴파일 Java 버전, 지원 주기. 식별하지 못한 사내 jar도 파일 이름과 해시로 넣어 다음 납품본에서 바뀌었는지 비교할 수 있습니다. JavaScript 라이브러리와 jar의 취약점(CVE, 심각도, 수정 버전, 실제 공격 확인 여부)도 넣습니다.
- PDF 분석 범위 표에 JavaScript와 키 파일 행을 더하고, JSP와 클래스 행에 요청값 흐름을 적습니다.

### Changed
- 여러 파일에 걸친 이슈(두 jar의 클래스 충돌 등)는 PDF 이슈 상세의 위치에 모든 파일을 적고, "먼저 열어볼 파일"의 어느 파일에서 눌러도 그 행으로 갑니다.

### Tested
- `sh tests/run.sh`: 47개 사례 모두 통과(SBOM 해시, 클래스 충돌, 개인키와 토큰, JavaScript 라이브러리, `--jsdb` 종료 코드, 요청값 흐름 사례 추가).
- `python3 -I tests/samples/run.py`: 13개 샘플의 판정(권장 서버, Tomcat 버전, 최소 Java, 분석 상태)은 모두 같고, 새 규칙의 건수만 늘었습니다(`CLASS-CONFLICT` 8개 앱, `SEC-VULN-JS` 5개 앱, `SEC-XSS-FLOW` 1개 앱). 항목을 하나씩 확인했습니다.
- WebLogic 예제 123개, WebSphere 앱 78개를 v0.6.14 결과와 비교했습니다. 판정과 종료 코드는 모두 같고(v0.6.14에서 고친 `iehs.war` 3개는 이제 정상 종료), 바뀐 것은 새 규칙의 행뿐입니다. 새 항목은 모두 확인했습니다: 클래스 충돌(WebLogic 1개 앱, WebSphere 관리 콘솔 2개 버전), JavaScript 라이브러리(prototype.js, handlebars, highlight.js), 요청값 흐름(WebLogic 예제 JSP와 WebSphere 관리 콘솔, CacheMonitor, SAML 서블릿의 출력).
- 확인 중 고친 것: 큰 문자열 상수가 든 클래스에서 정규식이 스택을 넘던 문제(반복문으로 바꾸고, 흐름 분석이 실패해도 그 파일만 건너뜀), `System.out.println`을 응답 출력으로 본 오탐, 맵 조회 결과와 비교식을 요청값으로 본 오탐, 커스텀 태그 속성을 출력으로 본 오탐, `highlight.7.3.pack.js`의 버전을 `7.3.pack`으로 읽던 문제, Retire.js의 `3.999.999` 같은 범위 표기를 권장 버전으로 내던 문제.
- 실행 시간은 이전과 같은 수준입니다(관리 콘솔 `isclite.war` 약 7분).

## v0.6.15 (2026-12-04)

PDF 보고서를 읽는 순서대로 다시 짠 버전입니다. 표지 다음 장만 읽어도 권장 환경을 알고 먼저 열어볼 파일을 고를 수 있습니다.

### Changed
- 표지 다음에 결론 페이지("결론과 먼저 할 일")를 둡니다. 결론 한 줄(예: "Tomcat 9.0 배포를 막는 요소를 찾지 못했습니다", Tomcat이 아니면 주황색), 권장 서버와 최소 Java 버전의 근거, 판정 범위(분석하지 못한 파일이 있으면 "확인 필요"), 숫자 네 개(이관 검토, 코드와 설정 보안 검토, 취약한 라이브러리, 분석 실패), 먼저 할 일 3개, 먼저 열어볼 파일 순서입니다. 검은 격자표 대신 흰 바탕에 남색 제목과 회색 선을 쓰고, 주황색은 확인이 필요한 곳에만 쓰며 상태를 글로도 적습니다.
- "먼저 할 일"은 같은 규칙을 한 작업으로 묶어 건수와 파일을 적습니다(예: "자격증명 하드코딩 의심 5 건(파일 4 개), 요청값 출력 3 건(search.jsp)").
- "먼저 열어볼 파일"은 이관과 보안에서 검토 항목이 많이 모인 파일 3개씩과 건수, 규칙별 내역, 상세 쪽 번호입니다. 행을 누르면 이슈 상세에서 그 파일이 처음 나오는 곳으로 이동합니다(PDF 내부 링크).
- 이슈 상세는 규칙마다 제목과 조치를 한 번 적고, 위치(파일:줄)와 근거를 파일과 줄 순서로 나열합니다. 같은 파일의 두 번째 위치부터는 줄 번호만 적고, 표가 다음 페이지로 넘어가면 경로를 다시 적습니다. http와 https처럼 유형이 나뉘어도 규칙이 같으면 한 묶음입니다. 보안 규칙의 근거(CWE, OWASP)는 조치 위에 따로 적습니다. "위와 같음" 표기는 없앴습니다.
- 긴 경로는 `/` 뒤에서 줄을 바꿔 파일 이름이 중간에서 잘리지 않습니다.
- `--baseline`: 결론 페이지에 해소, 잔존, 신규, 미확인 수를 상자로 보여 주고, 신규가 있으면 "먼저 할 일"에 넣습니다. 이슈 상세의 규칙 제목에 이전 대비 수를, 표의 "이전 대비" 열에 행마다 신규나 잔존을 적습니다(신규와 미확인은 주황색). 하나도 남지 않은 규칙은 절 끝 "이번 실행에서 사라진 규칙"에 나옵니다.
- `WEB-INF/lib`에 jar가 없으면 "jar 0 개 중 0 개" 대신 라이브러리를 확인하지 않았다고 적고, 공용 lib 폴더의 jar는 따로 분석하라고 안내합니다.

### Tested
- `sh tests/run.sh`: 33개 사례 모두 통과. `python3 -I tests/samples/run.py`: 13개 샘플 모두 이전과 같습니다(`summary.log`와 csv는 바뀌지 않음).
- shop 예제, struts2-showcase 2.3.35, wicket-examples 8.18.0, WebLogic 예제(`trader_service.war`, `examplesWebApp`), 클래스를 생략한 실행, `--baseline` 실행의 PDF를 페이지 이미지로 확인했습니다. 첫 장 링크가 맞는 페이지와 위치로 가는지 PDFBox로 확인했습니다.

## v0.6.14 (2026-12-03)

접근 제한 표를 Spring Security와 Shiro 설정까지 넓힌 버전입니다.

### Added
- Spring Security: XML의 `<intercept-url>`, `<http security="none">`, Java 설정의 `antMatchers`, `requestMatchers` 등과 `permitAll`, `authenticated`, `hasRole` 규칙(디컴파일한 클래스와 줄을 근거로), `@PreAuthorize`, `@Secured`, `@RolesAllowed` 메소드 보안의 개수와 예시를 접근 제한 표에 넣습니다.
- Shiro INI(`.ini`를 설정 파일로 읽음): `[urls]` 규칙을 줄마다 표에 넣고, `[users]`에 비밀번호가 적힌 계정을 `SEC-CREDENTIAL`로 잡습니다.
- `cipherKey`, `encryptionKey` 같은 암호화 키 설정도 하드코딩된 비밀로 잡고 보고서에서 가립니다(Shiro의 rememberMe 키가 알려지면 원격 코드 실행으로 이어지는 CVE-2016-4437 유형).
- 접근 제한 표는 파일과 줄 순서를 지킵니다. Shiro와 Spring Security는 처음 맞는 규칙 하나만 적용하기 때문입니다.

### Fixed
- 디렉터리 입력에서 `Application Structure`(패키지와 클래스 트리)가 비던 문제(v0.6.10부터). 디렉터리 입력은 클래스마다 디컴파일한 소스를 스캔 뒤 지우는데, 구조를 스캔이 끝난 뒤 소스에서 만들었습니다. 이제 클래스를 스캔할 때 정보를 모읍니다. WAR 입력은 영향이 없었습니다.
- 서명된 jar의 매니페스트가 서명 뒤에 바뀐 경우(제품 벤더가 다시 묶은 jar, WebSphere의 `iehs.war`) `SecurityException`으로 분석 전체가 끝나던 문제(v0.6.12부터, 라이브러리의 Java 버전을 읽으려고 클래스를 열면서 생김). 이제 서명을 검증하지 않고 읽습니다.

### Tested
- `sh tests/run.sh`: 33개 사례 모두 통과. 서명이 깨진 jar 사례를 추가했습니다(v0.6.14 수정 전 jar로는 실패). Shiro, Spring Security XML과 Java 설정 사례, 디렉터리와 WAR의 구조 표가 같은지 확인하는 사례를 추가했습니다(v0.6.13으로는 디렉터리 구조 사례가 실패).
- `python3 -I tests/samples/run.py`: Shiro 샘플에서 `[urls]` 규칙 4개가 표에 나오고, `cipherKey`와 `[users]` 계정 5개가 `SEC-CREDENTIAL`로 새로 나오는 것 말고는 같습니다.
- test_was 전수 테스트: 회귀 입력 23개, WebLogic 예제 123개, WebSphere 앱 78개의 권장 서버가 v0.6.9와 모두 같습니다. test_was Tomcat 9에 legacyshop과 modernshop을 배포해 주소 7개가 모두 200으로 응답했습니다.

## v0.6.13 (2026-12-03)

이관 검수에 바로 쓸 수 있도록 URL별 접근 제한과 세션 쿠키 설정을 정리하는 버전입니다.

### Added
- 접근 제한과 세션(`Access Control and Session` 절, `access.csv`). web.xml의 `security-constraint`, `login-config`, `security-role`, `session-config`, weblogic.xml의 역할 매핑과 쿠키 설정, Spring Boot의 `server.servlet.session.cookie` 설정을 읽어, 행마다 선언 내용과 근거 파일, 이관 후 확인할 항목을 적습니다. 선언이 없으면 공개된다는 뜻이 아니라 앱이나 프록시에서 막는지 확인하라고 적습니다.
- `CONTAINER-AUTH`: 컨테이너 인증(로그인 방식, weblogic.xml 역할 매핑)을 쓰면 Tomcat Realm에 사용자와 역할을 구성하는 이관 이슈.
- `SEC-METHOD-GAP`: 역할 제약이 `http-method`로 일부 메서드만 막아 나머지 메서드가 제약 밖인 경우(CWE-650).
- `SEC-SESSION-COOKIE`: 세션 쿠키의 HttpOnly나 Secure를 끈 경우(CWE-1004, CWE-614).

### Changed
- `SEC-CREDENTIAL` 조치를 운영 자격증명인지 확인, 교체와 기존 값 폐기, 설정 이전 후 WAR 재검사의 순서로 적습니다. 보고서에는 값 대신 키 이름만 남습니다.

### Tested
- `sh tests/run.sh`: 30개 사례 모두 통과. web.xml(GET만 막는 제약, FORM 로그인, HttpOnly false)과 YAML(Secure false) 사례를 추가했습니다.
- `python3 -I tests/samples/run.py`: Jolokia(BASIC 로그인과 역할 jolokia)에 `CONTAINER-AUTH`가 새로 나오는 것 말고는 같습니다. Struts 쇼케이스의 `*.jsp` 직접 접근 차단은 이슈 없이 용도 확인으로 나옵니다.

## v0.6.12 (2026-12-03)

실제 애플리케이션으로 확인하면서 찾은 오탐과 누락을 고치고, 그 샘플 확인을 저장소에서 계속 돌릴 수 있게 한 버전입니다.

### Added
- 실제 애플리케이션 샘플 테스트(`tests/samples`). Maven Central의 공개 WAR 11개(Struts 2.3과 7.0, Wicket 8과 10, Shiro, JSPWiki, Axis2 1.8과 2.0, Jolokia, Hawtio 2와 4)와 test_was 앱 2개를 받아 돌리고, 앱마다 판정과 규칙별 건수를 기대 결과와 비교합니다.
- 최소 Java 버전에 `WEB-INF/lib` jar의 클래스 파일 버전도 반영합니다(JSPWiki 2.12는 Java 11, Axis2 2.0은 Java 17).
- 이름이 정해진 라이브러리 계열(Spring 핵심 모듈, Spring Boot, Security, Data 등, iBATIS, MyBatis-Spring, `tomcat-embed-*`)은 취약점 데이터에 이름이 없어도 식별합니다. 지원 종료 항목의 jar 목록이 빠짐없이 나오고, 같은 이름이 두 그룹에 있어 놓치던 `tomcat-embed-core`의 취약점도 나옵니다.
- endoflife.date에 없지만 공식적으로 끝난 프로젝트(Apache iBATIS, Commons HttpClient 3, Codehaus XFire)의 지원 종료를 근거와 대체 제품과 함께 알립니다.

### Fixed
- Weld(`org.jboss.weld`) 같은 `org.jboss` 오픈소스 라이브러리를 JBoss 전용 API로 보고 권장 서버를 JBoss로 판정하던 문제(Wicket 예제).
- jQuery `$(x).bind(`, dojo `dojo.io.bind(`, 웹 프레임워크 세션의 `bind()`를 JNDI bind로 잡던 문제.
- 외부 주소: DTD와 XSD 주소(`<!DOCTYPE` 다음 줄 포함), `xmlns:x` 선언, 주석의 참고 링크, JSP와 HTML에서 브라우저가 여는 주소(`href`, `src`, `onclick`, taglib `uri`), 네트워크가 아닌 스킴(`engine://` 등)을 잡던 문제. JSPWiki 126건이 5건, Struts 2.3 쇼케이스 83건이 0건이 됐습니다.
- XSS: `<c:if test="${param.x}">`처럼 커스텀 태그 속성에 쓴 EL과 `${param.x == 'a' ? ... : ...}`처럼 비교만 하는 EL을 잡던 문제. 요청 값을 그대로 찍는 `value="${param.x}"`는 그대로 잡습니다.
- `META-INF/maven/`의 pom.xml 빌드 설정을 하드코딩된 비밀번호로 잡던 문제.
- 최소 Java 근거가 Spring 2.5, 4.3 앱에서도 "Spring Framework 5 요구 사항"으로 나오던 문제. 프레임워크별 최소 Java를 바로잡고(Spring 3은 5, 4는 6, 5는 8, 6은 17), 클래스나 jar 근거를 함께 적습니다.
- endoflife.date 목록의 가장 오래된 주기보다 오래된 버전(Spring 2.5 등)을 지원 종료로 보지 않던 문제.
- 지원 종료 항목이 붙는 jar가 디렉터리와 WAR 입력에서 달라지던 문제.

### Tested
- `sh tests/run.sh`: 28개 사례 모두 통과. 위 오탐 사례(onclick, 주석 링크, 여러 줄 DOCTYPE, `xmlns:x`, 비교 EL, 커스텀 태그 EL)와 실제 XSS, iBATIS, Spring 모듈 jar를 테스트 입력에 추가했습니다.
- `python3 -I tests/samples/run.py`: 샘플 13개 모두 종료 코드 0. javax판은 Tomcat 9.0, jakarta판(Struts 7, Wicket 10, Axis2 2.0, Hawtio 4)은 10.1 이상으로 나옵니다.
- test_was의 legacyshop, modernshop을 Tomcat 9.0.124에 실제로 배포해 판정(Apache Tomcat, Tomcat 9.0, Java 8 이상)대로 동작하는 것을 확인했습니다.
- WebLogic 예제와 WebSphere 앱 샘플은 이번 버전으로 다시 돌리지 않았습니다.

## v0.6.11 (2026-12-03)

Tomcat 판정을 더 정확하게 하고, 대상 Tomcat 버전과 Java 버전을 알려 주는 버전입니다. YAML 설정도 읽습니다.

### Added
- 대상 Tomcat 버전과 최소 Java 버전. `javax.*`면 Tomcat 9.0, `jakarta.*`면 10.1 이상(Servlet 6.1이면 11.0), 둘을 함께 쓰면 "혼용"으로 알립니다. import가 없으면 web.xml 버전과 Spring Boot, Spring Framework 버전을 봅니다. 최소 Java는 앱 클래스 파일 버전과 프레임워크, Tomcat의 요구 중 높은 것입니다. PDF 표지의 "버전과 근거" 행, 판정 문단, `summary.log`의 `TO-BE Tomcat Version`, `Minimum Java`.
- YAML 설정(`.yml`, `.yaml`). 외부 주소, IP, 비밀번호, 이슈 규칙을 찾고, 들여쓰기로 된 키를 이어 붙여(`app.partner.url`) 그 키를 읽는 코드를 찾습니다.

### Changed
- `jakarta.*` import(`jakarta.persistence`, `jakarta.ejb` 등)도 Java EE 기능으로 인식합니다. 전에는 Jakarta EE 앱의 EJB, JPA 사용을 놓쳤습니다.
- JPA, JAX-RS, JAX-WS, JTA, JMS를 써도 구현체(Hibernate, Jersey, CXF, Atomikos, Spring 트랜잭션, ActiveMQ 클라이언트 등)를 `WEB-INF/lib`에 넣었으면 Tomcat 불가로 보지 않습니다. 전에는 import만으로 `Java EE Compliant`로 판정했습니다. EJB는 그대로 Tomcat 불가입니다. 권장 서버 판정이 바뀔 수 있습니다.

### Tested
- `sh tests/run.sh`: 28개 사례 모두 통과. YAML 키 추적과 판정 사례(JPA 구현체 유무, javax와 jakarta, Tomcat 버전)를 추가했습니다.
- Spring Boot WAR 6개: 권장 서버는 모두 Apache Tomcat 그대로이고, Tomcat 9.0, Java 8 이상으로 나옵니다.
- WebLogic 예제와 WebSphere 앱 샘플은 이번 버전으로 다시 돌리지 않았습니다. 판정 규칙이 바뀌었으므로 다음에 다시 확인합니다.

## v0.6.10 (2026-12-03)

취약점 데이터를 jar 밖에서 바꿀 수 있게 하고, Spring Boot 앱에서 나오던 오탐을 정리한 버전입니다.

### Added
- `--vulndb <all.zip 또는 폴더>`. 내장 데이터 대신 OSV가 배포하는 Maven 취약점 데이터(`https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip`)를 그대로 읽어 대조합니다. 새 jar 없이 최신 취약점으로 다시 대조할 수 있습니다. 파일이 없으면 종료 코드 1, OSV 권고가 없으면 2.
- 보고서에 취약점 데이터의 출처(jar 내장 또는 `--vulndb` 경로)와 기준일. 기준일이 90일을 넘으면 갱신 안내.
- 설정 파일의 외부 주소에 그 키를 읽는 코드(클래스, 줄, 메소드)를 권장 조치에 적습니다(`@Value("${키}")`, `getProperty("키")`, `@ConfigurationProperties`).
- 코드 보안 규칙의 근거로 CWE와 OWASP Top 10 항목을 권장 조치 앞에 적습니다.
- 실제 공격에 쓰인 취약점 표시. CISA Known Exploited Vulnerabilities(2026-11-30 기준 1,810건)에 있는 CVE를 권장 조치, PDF 첫 장, `Security` 표의 `KEV` 열, `libraries.csv`의 `exploited_kev`에 표시하고, 표는 KEV가 있는 라이브러리부터 보여 줍니다. `--vulndb`와 같은 폴더에 `known_exploited_vulnerabilities.json`을 두면 그것을 씁니다.
- 지원 종료 확인(`SEC-EOL-LIB`). Spring Boot, Spring Framework, Spring Security, Log4j, Hibernate ORM, Struts, Tomcat, Jetty, Camel, Quarkus의 버전을 endoflife.date 지원 주기와 대조해, 지원이 끝난 주기를 제품과 주기마다 한 건으로 알리고 지원 중인 버전을 권장합니다. `libraries.csv`에 `release_line`, `end_of_life` 열.
- 애플리케이션 구조. PDF의 `Application Structure` 절에 IDE의 패키지 탐색기처럼 패키지, 클래스, JSP 폴더와 파일을 계층 트리로 보여 주고, 패키지마다 파일 수와 이관, 보안 이슈 수를, 클래스마다 역할(Controller, Service, Repository 등)과 이슈 수를 적습니다. 전체 목록과 패키지 간 import는 `structure.csv`.
- PDF 여백. 번호 붙은 절이 각각 새 페이지에서 시작하고, 제목 아래와 본문과 표 사이, 표 칸 안쪽 여백을 넓혔습니다.

### Changed
- 라이브러리 권장 조치에 라이브러리 이름, 현재 버전, 권장 버전, 데이터 기준일을 적고, 앞자리 버전이 바뀌면 API와 설정 변경을 확인하라고 덧붙입니다.
- 이슈 상세를 이관 작업(`Issue Detail: Migration`)과 보안 항목(`Issue Detail: Security`)으로 나누고, 같은 유형에서 조치가 바로 위와 같으면 "위와 같음"으로 줄입니다. 표가 다음 페이지로 넘어가면 유형과 조치를 다시 적습니다.
- PDF 표지를 결론 한 장으로 바꿨습니다. 권장 서버와 근거, 먼저 처리할 항목 3개(실제 공격 확인 취약점, 서버 전용 API, 지원 종료, CRITICAL, 코드 보안 항목, 이관 이슈 순), 실제 공격이 확인된 CVE와 영향 라이브러리 수, 지원 종료 버전, 분석 실패와 생략, 식별하지 못한 jar 수, 분석 일시, appscan 버전, 데이터 기준일.
- 보안 상세의 취약한 라이브러리를 취약점마다 한 행에서 jar마다 한 행(라이브러리, 심각도별 CVE, 조치)으로 묶고, 실제 공격이 확인된 것부터 싣습니다. Spring Boot WAR 기준으로 PDF가 25쪽 안팎에서 15~19쪽이 됐습니다.
- Spring Boot를 쓰는 앱이면 개별 jar보다 Spring Boot 버전을 올려 의존 버전을 함께 맞추도록 안내합니다.
- `Security` 절의 jar 수를 실제 jar 파일 수로 세고, 식별한 라이브러리 수를 따로 적습니다(한 jar에 여러 라이브러리가 든 경우 요약 표의 jar 수와 달라 보이던 문제).
- Tomcat 판정 문구를 "배포할 수 있는 것으로 확인"에서 "분석한 범위에서 배포를 막는 요소를 찾지 못했습니다"로 바꿨습니다.
- 내장 데이터에 SEMVER 범위와 버전 목록만 있는 권고도 넣었습니다(7,130건에서 7,151건). 기준일은 데이터를 받은 날이 아니라 권고들의 최종 수정일입니다(2026-12-02).
- 실행할 때 화면 없는(headless) 모드로 동작합니다. macOS에서 PDF를 만들 때 Java가 Dock에 떠서 입력 포커스를 가져가던 문제.

### Fixed
- Spring의 URL 매핑(`@GetMapping("/v1/...")` 등)과 `"/v1/..."`, `"/api/..."` 같은 API 경로를 하드코딩된 파일 경로로 잡던 문제.
- 호스트 없는 `"://"`, `file://`, XML `schemaLocation`, `META-INF/maven/`의 pom.xml을 외부 주소로 잡던 문제. 실행 가능한 Spring Boot WAR의 로더 클래스(`org/springframework/boot/loader/`)는 앱 코드가 아니므로 이슈 규칙을 적용하지 않습니다.
- 설정 파일에 이미 있는 주소에 "주소를 설정으로 빼라"는 조치를 붙이던 문제. 대상 환경에서 그 값(또는 환경 변수)을 지정하라고 안내합니다.

### Tested
- `sh tests/run.sh`: 21개 사례 모두 통과. `--vulndb`(폴더, zip, 없는 파일, OSV가 아닌 파일), 같은 폴더의 KEV 목록을 읽는지, 위 오탐 사례를 추가했습니다.
- WebLogic 예제와 WebSphere 앱 샘플은 이번 버전으로 다시 돌리지 않았습니다.
- Spring Boot WAR 6개: 하드코딩된 파일 경로 70건과 외부 주소 18건의 오탐이 사라지고, 권장 서버 판정은 같습니다. 같은 `all.zip`으로 `--vulndb`와 내장 데이터의 `libraries.csv`가 같습니다. 6개 모두 Spring Framework 5.2, Spring Boot 2.2, Log4j 2.12 지원 종료와 Spring4Shell(CVE-2022-22965, KEV)이 나옵니다.

## v0.6.9 (2026-12-03)

보안 점검을 넣은 버전입니다. 별도 보안 도구가 없는 환경에서도, 이관하면서 같이 고칠 보안 문제를 같은 보고서에서 볼 수 있게 했습니다. 보안 항목은 권장 서버 판정에 영향을 주지 않습니다.

### Added
- 라이브러리 취약점 대조. `WEB-INF/lib`의 jar를 `pom.properties`(정확한 Maven 좌표), 파일 이름, MANIFEST 버전 순서로 식별하고, jar 안에 넣은 공개 취약점 데이터(GitHub Advisory Database의 Maven 권고, OSV 형식, 2026-12-03 기준 7,130건)와 오프라인으로 대조합니다. CRITICAL과 HIGH는 취약점마다, MODERATE와 LOW는 jar마다 `SEC-VULN-LIB-*` 이슈가 되고, 권장 버전(데이터 기준 알려진 취약점이 없는 가장 낮은 버전)을 조치에 적습니다. 파일 이름으로 식별한 jar는 버전이 맞는지 먼저 확인하라고 덧붙입니다.
- `libraries.csv`. jar마다 식별한 좌표, 식별 방법, 심각도별 취약점 수, 권장 버전, 취약점 ID. 다른 보안 도구에 넘길 라이브러리 목록으로도 씁니다.
- 코드와 설정의 보안 규칙 8개: 하드코딩된 비밀번호와 토큰(`SEC-CREDENTIAL`), SQL 문자열 연결(`SEC-SQL-CONCAT`), JSP의 이스케이프 없는 요청 값 출력(`SEC-XSS`), 역직렬화(`SEC-DESERIALIZATION`), OS 명령 실행(`SEC-COMMAND`), 약한 암호화(`SEC-WEAK-CRYPTO`), 인증서 검증 해제(`SEC-TLS-VERIFY`), 디렉터리 목록 허용(`SEC-DIR-LISTING`). 한 줄만 보고 판단할 수 있는 것으로 좁혔고, 조치에는 끝났는지 확인하는 방법을 적었습니다.
- PDF의 `Security` 절(식별한 jar 수, 데이터 기준일, 취약한 라이브러리 표, 코드 규칙 설명)과 첫 장의 보안 요약 한 줄.
- `tools/update-vulndb.py`. 릴리스 전에 취약점 데이터를 새로 받아 jar에 넣는 스크립트입니다. 출처와 CC-BY 4.0 고지를 `THIRD_PARTY_NOTICES.md`에 추가했습니다.

### Changed
- HTML의 단축키 속성 `accesskey="s"`를 접속 키로 보고 가리던 문제. 이제 마스킹하지 않습니다.

### Tested
- `sh tests/run.sh`: 12개 사례 모두 통과. 보안 규칙과 라이브러리 식별(pom.properties, 파일 이름, 식별 불가)이 디렉터리와 WAR에서 같은지 확인하는 사례, 화면 문구와 `:`로 이은 설정 이름을 비밀번호로 보지 않는지 확인하는 사례를 추가했습니다.
- 회귀 입력 23개: v0.6.8과 결과가 같습니다(보안 항목 제외).
- WebLogic 예제 123개, WebSphere 앱 78개: 모두 종료 코드 0. 권장 서버 판정이 바뀐 앱 0개, 기존 이슈에서 빠진 줄 0개. WebLogic 예제에서 Log4j 1.2.13과 Spring 3.0.5 모듈의 취약점, 하드코딩된 예제 비밀번호, JSP의 요청 값 출력을 찾았습니다.
- WebSphere 관리 콘솔의 설정 XML과 `plugin.properties`에서 나온 비밀번호 오탐 351건과 Eclipse jar 오식별 1건을 고친 뒤, 해당 앱 3개를 다시 돌려 오탐이 없어지고 보안 외 결과가 같은지 확인했습니다.

## v0.6.8 (2026-12-02)

외부 검토에서 제안한 탐지 누락 수정, 저장소 안의 회귀 테스트, 이관 작업 추적 기능을 넣은 버전입니다. 앞으로 appscan은 "Tomcat 등으로 옮길 때까지 남은 작업을 추적하는 도구"를 목표로 합니다.

### Added
- `--baseline <findings.csv>`. 이전 실행의 `findings.csv`와 비교해 항목마다 해소(resolved), 잔존(remaining), 신규(new), 미확인(unverified)으로 나눈 `baseline.csv`를 만들고, 콘솔과 PDF 첫 장에 규칙별 수를 보여 줍니다. 같은 항목은 규칙 ID, 앱 기준 상대 경로, 근거로 판단하고 줄 번호는 위치 안내에만 씁니다. 다른 코드를 고쳐 줄이 밀려도 잔존으로 나옵니다. 이번 실행에서 클래스를 건너뛰었거나 디컴파일하지 못했거나, 파일을 읽지 못했으면 그 파일의 이전 항목은 해소가 아니라 미확인으로 둡니다. 없는 파일은 종료 코드 1, findings.csv가 아닌 파일은 종료 코드 2입니다.
- 회귀 테스트 `sh tests/run.sh`. 예제 앱(`tests/fixture/shop`, 클래스는 실행할 때 컴파일)을 디렉터리와 WAR로 각각 분석해 종료 코드와 이슈(규칙 ID, 상대 경로, 줄 번호)를 기대값과 대조하고, 비밀번호 마스킹, `--baseline`의 해소, 잔존, 신규, 미확인 판정, 옵션 오류의 종료 코드를 확인합니다. v0.6.7 jar로 돌리면 아래 두 문제 때문에 실패합니다.

### Fixed
- 한 줄에 JDBC 접속 문자열과 다른 URL이 함께 있으면 다른 URL을 놓치던 문제. 예를 들어 `<ds db="jdbc:mysql://db/demo" callback="https://api.example.test/callback"/>`에서 `JDBC-URL`만 남고 콜백 주소는 빠졌습니다. JDBC가 하나라도 걸리면 그 줄의 프로토콜 검사를 통째로 건너뛰었기 때문입니다. 이제 JDBC로 인식한 URL만 빼고 나머지 URL은 계속 검사합니다.
- 결과의 파일 경로에서 입력 경로를 지우는 방식이 문자열 전체 치환이라, 입력 이름이 파일 이름에 들어 있으면 경로가 깨지던 문제(`-f app`이면 `app/WEB-INF/app-config.xml`이 `WEB-INF/-config.xml`로). 입력 경로에 `//`가 들어 있으면(`TMPDIR`가 `/`로 끝나는 macOS 등) 상대 경로가 아니라 절대 경로가 남던 문제도 함께 고쳤습니다. 이제 경로 앞부분만 지우고, 입력한 형태와 정규화한 형태를 모두 봅니다. `findings.csv`, `issue.log`, PDF 이슈 상세 표에 해당합니다.

### Changed
- README의 서버 판단 기준을 둘로 나눠 적었습니다. 현재 서버(AS-IS)는 서버 전용 설정 파일로 정하고, 권장 서버(TO-BE)는 코드가 쓰는 서버 전용 API와 Java EE 기능으로 정합니다. 소스 README에 남아 있던 "서버 종류는 WebLogic 여부만 구분합니다"를 바로잡았습니다.

### Tested
- `sh tests/run.sh`: 10개 사례 모두 통과 (JDK 8과 JDK 17 각각에서 픽스처 컴파일과 실행).
- 기존 테스트 입력 23개와 WebLogic 예제 123개: 모두 종료 코드 0이고, 요약, `class.log`, `issue.log`, PDF 텍스트가 v0.6.7과 같음. 이 입력들에는 JDBC 접속 문자열과 다른 URL이 한 줄에 있는 경우가 없었습니다.
- WebSphere 웹 모듈 78개: 모두 종료 코드 0이고 결과가 v0.6.7과 같음.
- WebLogic MedRec(이슈 89건)을 자기 자신의 `findings.csv`와 비교: 89건 모두 잔존이고 해소, 신규, 미확인은 0건.

## v0.6.7 (2026-12-02)

WebSphere 8.5.5, 9.0.5 설치본에 들어 있는 웹 모듈 78개(관리 콘솔, DefaultApplication, UDDI, 서비스 통합 버스 등)로 검증하면서 나온 문제를 고친 버전입니다. WebSphere 앱과 web.xml이 서버 클래스를 가리키는 앱의 판정이 바뀝니다.

### Added
- WebSphere 인식. `ibm-web-bnd`, `ibm-web-ext`(`.xmi`, `.xml`)가 있으면 현재 서버를 `WebSphere`로 둡니다. 이전에는 78개 모두 `Unknown`이었습니다. `ibm-ejb-jar-bnd`, `ibm-webservices-bnd` 같은 파일도 EJB, 웹 서비스 사용으로 남깁니다.
- WebSphere 전용 타입(`com.ibm.websphere.`, `com.ibm.ws.`, `com.ibm.wsspi.`, `com.ibm.ejs.`, `com.ibm.isclite.`)과 권장 서버 `WebSphere`. 이전에는 WebSphere API로 만든 관리 콘솔까지 `Apache Tomcat`으로 판정했습니다(78개 중 52개). 이제 63개가 `WebSphere`, 11개가 `Apache Tomcat`, 4개가 `Java EE Compliant`입니다. Tomcat으로 남은 것은 Eclipse 도움말처럼 서버 클래스를 쓰지 않는 앱입니다.
- web.xml의 `servlet-class`, `filter-class`, `listener-class`가 서버 전용 패키지(WebLogic, WebSphere, JBoss)를 가리키면 전용 타입 참조로 남깁니다. 앱이 import하지 않고 서버가 클래스를 제공하는 경우라 이전에는 보이지 않았습니다. WebLogic 예제 중 `HttpClusterServlet`을 쓰는 프록시 앱 등 5개의 권장 서버가 `WebLogic`으로 바뀝니다.

### Fixed
- 클래스가 많은 앱의 디컴파일이 매우 느리던 문제. procyon이 찾을 수 없는 타입(`WEB-INF/lib` jar 안의 클래스 등)을 참조될 때마다 파일 시스템과 클래스패스에서 다시 찾았습니다. 찾지 못한 이름을 기억해 두도록 바꿔, WebSphere 관리 콘솔(클래스 351개)이 몇 시간 걸리던 것이 4분 안팎으로 줄었습니다. war 입력에서는 `WEB-INF/classes`의 클래스를 처음부터 제 이름으로 찾아, 디컴파일 결과가 이전과 같도록 했습니다.

### Tested
- WebSphere 8.5.5, 9.0.5 웹 모듈 78개: 모두 종료 코드 0.
- WebLogic 예제 123개: 클래스별 import 목록(`class.log`)이 v0.6.6과 모두 같고, 요약은 위 5개 앱의 판정만 바뀜.
- 기존 테스트 입력 23개: 요약, `class.log`, `issue.log`가 v0.6.6과 같음.

## v0.6.6 (2026-12-02)

외부 코드 검토에서 나온 분석 상태, 접속 정보 노출, JDBC 규칙, 옵션 처리 문제를 고치고, 분석 범위 표, 조치 완료 기준, `findings.csv`를 추가한 버전입니다. JDBC 규칙이 넓어져 같은 입력이라도 JDBC 이슈가 늘 수 있습니다.

### Added
- `findings.csv`. 이슈를 파일마다 한 행씩 규칙 ID, 유형, 신뢰도, 앱 기준 상대 경로, 줄 번호, 줄 번호 기준(원본 또는 디컴파일), 마스킹된 근거, 권장 조치로 내보냅니다. IP와 전용 타입 이슈처럼 여러 파일에 걸친 것도 파일마다 행이 나뉩니다. UTF-8(BOM)이고, `=`, `+`, `-`, `@`로 시작하는 값은 수식으로 실행되지 않게 막습니다.
- PDF 첫 장의 분석 범위 표. JSP, 클래스, 설정 파일, jar별로 찾은 수, 분석한 수, 생략한 수, 실패한 수와 무엇을 보는지를 적습니다(jar는 MANIFEST까지만). 요약 표에도 `File Count : Configuration`, `JSP : Failed`, `Configuration : Failed`를 넣었습니다.
- 이슈 유형별 권장 조치. "Review JSP file" 대신 끝나면 무엇을 확인할지 적습니다(예: JNDI lookup이면 대상 WAS에 같은 이름으로 리소스를 등록하고 배포 후 조회 성공 확인). 문자열 `EJB`만 일치한 경우는 신뢰도 `low`로 구분합니다.

### Fixed
- 읽을 수 없는 JSP나 설정 파일이 있어도 `Analysis: Complete`, 종료 코드 0으로 끝나던 문제. 이제 그 파일만 건너뛰고 경로와 사유를 `[Incomplete]`에 남기며 종료 코드 3으로 끝납니다. war 안의 항목을 읽지 못한 경우도 같습니다.
- 설정 파일의 비밀번호가 `issue.log`에 그대로 남던 문제. 검출은 원문으로 하고, `issue.log`, `findings.csv`, PDF, 디버그 출력에 쓰는 근거에서는 비밀번호, 토큰, URL 사용자 정보, Oracle thin URL의 비밀번호, `getConnection`의 비밀번호 인자를 `****`로 바꿉니다.
- `db.url=jdbc:mysql://...`처럼 따옴표 없는 프로퍼티 값의 JDBC URL을 `Protocol - Using [ etc ]`로 집계하던 문제. JDBC 규칙이 큰따옴표를 요구하지 않고 값의 시작에서 찾습니다. Oracle은 `jdbc:oracle:thin:user/password@`형도 잡습니다. Oracle, Derby 드라이버 패키지 규칙도 따옴표 없이 찾되 import 줄은 제외합니다.
- 모르는 옵션(`--unknown`)이나 `--skip:` 값(`--skip:classdecompil`)을 조용히 무시하고 종료 코드 0으로 끝나던 문제. 이제 종료 코드 2입니다.
- `-f shop/`처럼 경로 끝에 `/`가 있으면 결과 폴더가 `data/<시각>_`가 되던 문제. 앱 이름을 정규화한 경로의 마지막 요소에서 가져옵니다.

### Tested
- 검토 재현 입력(읽기 권한 없는 `.properties`, 여러 형태의 비밀번호, 따옴표 없는 JDBC URL)을 디렉터리와 war로 Java 17에서 실행: 디렉터리는 종료 코드 3, 콘솔(`-d -v 3` 포함), 로그, `findings.csv`, PDF 어디에도 비밀번호 원문이 남지 않음.
- 기존 테스트 입력 23개: 따옴표 없는 Oracle URL이 있는 2개(big.war 1건, stress 300건)만 JDBC 이슈가 늘고 나머지는 같음.
- WebLogic 예제 웹 앱 123개: 새 요약 행 외에는 v0.6.5와 같음.

## v0.6.5 (2026-12-02)

WebLogic 8.1, 9.2, 10.3.6 설치본에 들어 있는 예제 웹 앱 123개(MedRec, examples, SIP 예제 등)로 검증하면서 나온 문제를 고친 버전입니다. WebLogic 전용 API를 쓰는 앱의 권장 서버가 바뀌므로 같은 입력이라도 판정이 달라질 수 있습니다.

### Added
- 권장 서버 `WebLogic`, `JBoss`. WebLogic 전용 타입을 import하거나 WebLogic 전용 어노테이션(`@WLServlet` 등)을 쓰면 `WebLogic`으로 둡니다. 이전에는 이런 코드가 있어도 `Apache Tomcat`으로 판정했습니다(예제 123개 중 12개). Java EE 기능과 함께 쓰는 경우도 `Java EE Compliant` 대신 `WebLogic`이 됩니다(22개). JBoss 전용 타입이면 `JBoss`입니다.
- WebLogic이 미리 컴파일한 JSP 클래스(`WEB-INF/classes/jsp_servlet`)를 따로 셉니다. 요약 표에 `File Count : WebLogic precompiled JSP`를 넣고, 이슈 하나(`WebLogic precompiled JSP`)로 정리합니다. 이 클래스는 Java Class 수에 넣지 않고 디컴파일하지 않습니다. JSP 원본 없이 이 클래스만 있으면 권장 서버를 `WebLogic`으로 둡니다.

### Fixed
- 같은 앱을 디렉터리로 넣을 때와 war로 넣을 때 결과가 다르던 문제. 디렉터리는 procyon 기본 설정으로, war는 명시적 import 설정으로 디컴파일해서 import 개수(예: JSF 9개와 11개)와 줄 번호가 달랐고, 디렉터리에서는 내부 클래스를 따로 디컴파일했습니다. 이제 둘 다 같은 설정으로 디컴파일하고 내부 클래스는 바깥 클래스에 포함합니다. 예제의 디렉터리와 war 14쌍이 모두 같은 결과를 냅니다.
- WebLogic이 컴파일한 JSP 클래스에 들어 있는 WebLogic 버전 문자열(`10.3.6.0`, `8.1.6.0`)을 하드코딩된 IP로 잡던 문제(8개 앱).
- WebLogic이 컴파일한 JSP 클래스를 procyon이 디컴파일하지 못해 분석이 `Incomplete`, 종료 코드 3으로 끝나던 문제(MedRec 8.1 mainWebApp).
- WebLogic이 컴파일한 JSP 클래스의 `weblogic.servlet.jsp.*` 같은 참조를 앱 코드의 전용 타입 참조로 세던 문제.
- `--skip:jspworking`이 war 입력에서는 듣지 않던 문제.

### Tested
- WebLogic 8.1, 9.2, 10.3.6 예제 웹 앱 123개: 모두 종료 코드 0. Java 17에서도 같은 결과.
- 기존 테스트 입력 23개: 새 요약 행 외에는 v0.6.4와 같고, WebLogic 전용 API를 쓰는 4개(sessmigr, javaxwebapp의 디렉터리와 war)만 권장 서버가 `WebLogic`으로 바뀜.

### Known limitations
- SIP Servlet(`javax.servlet.sip`, `sip.xml`)은 따로 보지 않아 SIP 애플리케이션도 `Apache Tomcat`으로 판정될 수 있습니다.

## v0.6.4 (2026-12-01)

v0.6.3을 다시 검토해 나온 집계 오류, 판정 근거, 오류 처리, PDF 구성을 고친 버전입니다. 이슈 규칙과 IP 집계가 바뀌어 같은 입력이라도 이슈와 IP 수가 늘 수 있습니다.

### Added
- 권장 서버 `Review Needed`. Tomcat으로 판정될 상황인데 클래스를 `--skip:classdecompile`로 건너뛰었거나 디컴파일하지 못한 클래스가 있으면 이렇게 둡니다. 이전에는 클래스를 보지 않고도 `Apache Tomcat`, `Analysis: Complete`로 나왔습니다.
- `Analysis`에 `Partial (classes skipped)`를 추가하고, 요약 표에 `Java Class : Analyzed`, `Failed`, `Skipped`를 넣었습니다.
- 종료 코드 4. 로그나 `summary.pdf`를 쓰지 못하면 오류를 출력하고 4로 끝납니다. 이전에는 스택 트레이스만 찍고 0으로 끝났습니다.
- PDF 이슈 상세 표. 이슈마다 유형, 파일과 줄 번호, 근거, 조치를 싣습니다(최대 300건, 전체는 `issue.log`). `issue.log`에도 줄 번호가 붙습니다. IP와 전용 타입 이슈는 "1 JSP file(s)" 대신 실제 파일 이름을 적습니다.

### Fixed
- PDF 본문의 총 파일 수가 숫자를 더하지 않고 이어 붙여 나오던 문제(파일 12개, 링크 3개가 "123개").
- 하드코딩된 IP 수가 IP가 나온 파일 수였는데 "고유 IP 수"로 설명되던 문제. 파일 수, 서로 다른 IP 수, 출현 횟수를 나눠 표시하고, 한 줄에 IP가 여러 개 있으면 모두 셉니다.
- 이슈 규칙이 긴 `else if`로 묶여 한 줄에서 처음 걸린 규칙만 적용되던 문제. 예를 들어 JDBC 접속 문자열이 있는 줄의 JNDI lookup을 놓쳤습니다. 이제 규칙마다 따로 검사합니다. 외부 프로토콜 규칙만 JDBC 접속 문자열이 걸린 줄에는 적용하지 않습니다.
- 하드코딩된 파일 경로 규칙이 `.`이나 `:`이 있는 줄에는 닿지 않던 문제. 드라이브 경로와 `/home`, `/data`, `/u01` 같은 서버 디렉터리 경로는 어느 줄에서든 찾습니다.
- 분석 범위가 빠졌는데도 "IP address가 포함되어 있지 않습니다"처럼 단정하던 문장. 이제 "분석한 범위에서 발견되지 않았다"고 쓰고 빠진 클래스 수를 적습니다.
- PDF 작성 중 실패해도 저장을 시도해 불완전한 파일이 남을 수 있던 문제. 임시 파일에 쓴 뒤 다 쓰면 `summary.pdf`로 옮깁니다.
- war 분석에서 파일마다 war를 다시 열고 전체 목록을 훑던 것을, 열어 둔 war에서 바로 읽도록 바꿨습니다. 라이브러리 jar의 MANIFEST를 읽지 못하면 NullPointerException이 나던 문제, 스트림을 닫지 않던 문제, war를 열지 못했을 때 `close()`에서 NullPointerException이 나던 문제도 고쳤습니다.
- 결과 파일을 열지 못하면 `finally`의 `out.close()`에서 NullPointerException이 나던 문제.
- 콘솔에 `[348630.94 sec]`처럼 엉뚱한 경과 시간이 찍히던 문제.
- 오타: `javax.perststence.*`를 `javax.persistence.*`로, "불가늘할"을 "불가능할"로 고쳤습니다.

### Changed
- PDF 구성. 절마다 페이지를 넘기지 않고 이어 쓰며, WebLogic이 아니면 WebLogic 절을 빼고 번호를 실제 절 순서대로 매깁니다(이전에는 "4. WebLogic" 다음이 다시 "4. Issue"). 첫 장에 판정 표를 넣었습니다. 작은 입력이 7쪽에서 3~5쪽이 됩니다.
- PDF 표. 머리글에 배경색을 넣고, 표가 다음 쪽으로 넘어가면 머리글을 반복합니다. 숫자 열은 오른쪽 정렬하고, 한 쪽보다 긴 행은 잘리지 않고 다음 쪽으로 이어집니다. 절 제목은 크고 굵게 표시하고, 제목과 본문, 표 첫 줄이 같은 쪽에 놓이도록 했습니다.
- Java EE import 문장이 import 횟수를 "종류"라고 쓰던 것을 "번 Import"로 바로잡았습니다.

### Tested
- 테스트 입력 23개를 Java 8과 Java 17로 분석해 경과 시간 표기를 빼고 결과가 같은지, 디렉터리와 war 8쌍의 요약이 같은지 확인했습니다.
- v0.6.3과 비교해 이슈 수가 바뀐 입력은 둘입니다. JDBC 접속 문자열과 JNDI lookup이 한 줄에 있는 입력에서 lookup 1건이 늘었고, 한 줄에 IP가 60개 있는 입력에서 IP 이슈가 1건에서 60건이 되었습니다.
- `--skip:classdecompile`에서 `Review Needed`와 `Partial`, 폰트를 뺀 jar에서 종료 코드 4와 `summary.pdf` 미생성(임시 파일도 남지 않음), 이슈 662건 입력에서 19쪽에 걸친 표의 머리글 반복을 확인했습니다.

## v0.6.3 (2026-12-01)

분석하지 못한 부분을 "문제 없음"과 구분하고, JDK 9 이상에서도 클래스 디컴파일이 되게 한 버전입니다. 공개된 WebLogic 예제 앱으로 확인하다 나온 분석 오류도 고쳤습니다. 이 때문에 같은 입력이라도 이전 버전과 결과가 다를 수 있습니다.

### Added
- 요약 표에 `Analysis` 줄을 추가했습니다. 분석에 실패한 부분이 있으면 `Incomplete (n)`과 이유가 콘솔, `summary.log`, PDF 첫 장에 나오고 종료 코드 3으로 끝납니다.
- web.xml이나 weblogic.xml이 올바른 XML이 아니면 권장 서버를 `Undetermined`로 둡니다. weblogic.xml이면 Session Cluster도 `Unknown`입니다. 이전에는 오류만 출력하고 해당 설정이 없는 것처럼 판정했습니다.
- 디컴파일하지 못한 클래스 수를 표시합니다. web.xml이 없는 경우와 `--skip:classdecompile`을 쓴 경우는 `[Note]`로 표시합니다.

### Fixed
- JDK 9 이상에서 클래스 디컴파일이 `NoClassDefFoundError: sun/misc/URLClassPath`로 실패하던 문제. procyon을 0.6.0으로 올렸고, 디렉터리와 war 모두 Java 8과 Java 17의 결과가 같습니다.
- JSP 이슈 규칙(JNDI, JDBC 접속 문자열, 하드코딩된 경로 등)이 첫 `<%@ page %>` 지시자 아래 줄에는 적용되지 않던 문제. 지시자를 만난 뒤 플래그가 되돌려지지 않아 대부분의 JSP 본문이 검사되지 않았습니다. 이제 지시자 줄만 건너뜁니다.
- weblogic.xml이 `wls:` 같은 네임스페이스 접두사를 쓰면 요소를 읽지 못하던 문제. context-root가 `(X) N/A`로 나오고, 접두사가 붙은 `replicated_if_clustered`도 놓쳐 세션 복제를 없다고 판정할 수 있었습니다.
- 디렉터리 분석에서 XML 오류 위치가 줄바꿈 없이 계산되어 실제 줄, 열과 다르던 문제.
- XML 파서가 오류마다 자체 `[Fatal Error]` 줄과 문서 전체를 출력하던 것을 오류 위치와 이유 한 줄로 줄였습니다.

### Changed
- 콘솔 요약, `summary.log`, PDF 표가 같은 요약 데이터 하나에서 만들어지도록 정리했습니다. 출력 내용은 그대로입니다.
- Procyon 0.5.30(`procyon-decompiler`)을 0.6.0(`procyon-core`, `procyon-compilertools`)으로 바꿨습니다. 둘 다 Apache 2.0이고 Java 7 클래스 파일이라 최소 Java 버전은 그대로 7입니다.

### Tested
- GitHub에 공개된 WebLogic 예제 앱 6개(세션 복제 설정, `wls:` 접두사, JMS와 JNDI를 쓰는 JSP, web.xml 없음, XML 선언 앞에 주석이 있는 weblogic.xml 포함)를 디렉터리와 war로 분석해 두 결과가 같은지, 실제 파일 내용과 맞는지 확인했습니다. 예를 들어 JNDI lookup 8줄이 있는 JSP에서 8건을 찾습니다.
- 요약 정리 전후로 테스트 입력 23개의 콘솔, 오류 출력, 종료 코드, 모든 로그, PDF 텍스트가 경과 시간 표기를 빼고 같습니다.
- v0.6.2의 검토 항목 재현 테스트를 다시 통과했습니다.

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
