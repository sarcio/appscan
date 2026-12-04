# 서드파티 고지

appscan은 Apache License 2.0(`LICENSE`)으로 배포됩니다. 아래 구성 요소는 각자의 라이선스를 따르며, 모두 상업적 사용과 재배포가 가능한 라이선스입니다.

| 구성 요소 | 버전 | 용도 | 라이선스 | 소스 저장소 위치 (모두 `appscan.jar`에 합쳐져 있음) |
|---|---|---|---|---|
| Apache PDFBox | 2.0.31 | PDF 보고서 생성 | Apache 2.0 | `lib/pdfbox-2.0.31.jar` |
| Apache FontBox | 2.0.31 | 폰트 읽기 (PDFBox 의존) | Apache 2.0 | `lib/fontbox-2.0.31.jar` |
| Apache Commons Logging | 1.2 | 로깅 (PDFBox 의존) | Apache 2.0 | `lib/commons-logging-1.2.jar` |
| Procyon | 0.6.0 | 클래스 파일 디컴파일 | Apache 2.0 | `lib/procyon-core-0.6.0.jar`, `lib/procyon-compilertools-0.6.0.jar` |
| SLF4J | 1.7.25 | 로깅 (Procyon 의존) | MIT | `lib/slf4j-api-1.7.25.jar`, `lib/slf4j-nop-1.7.25.jar` |
| Noto Sans KR | Regular, 부분 추출본 | PDF에 임베딩하는 한글 폰트 | SIL OFL 1.1 | `src/main/java/io/sarc/appscan/result/NotoSansKR-Regular.ttf` |
| GitHub Advisory Database (OSV 형식) | 2026-12-02 스냅샷 | 라이브러리 취약점 대조 | CC-BY 4.0 | `src/main/java/io/sarc/appscan/security/vulndb.tsv.gz` |
| CISA Known Exploited Vulnerabilities | 2026.11.30 | 실제 공격에 쓰인 취약점 표시 | CC0 1.0 (미국 정부 저작물) | `src/main/java/io/sarc/appscan/security/kev.tsv.gz` |
| endoflife.date | 2026-12-03 스냅샷 | 지원이 끝난 프레임워크 버전 표시 | MIT | `src/main/java/io/sarc/appscan/security/eol.tsv.gz` |
| Retire.js 저장소 데이터 (`jsrepository.json`) | 2026-12-04 받음 | JavaScript 라이브러리 식별과 취약점 대조 | Apache 2.0 | `src/main/java/io/sarc/appscan/security/jsrepo.json.gz` |

라이선스 전문은 `licenses/` 폴더에 있습니다: `Apache-2.0.txt`, `slf4j-MIT.txt`, `OFL-NotoSansKR.txt`.

## Noto Sans KR

Copyright 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'. SIL Open Font License 1.1로 배포됩니다.

번들한 파일은 Google Fonts의 가변 폰트 `NotoSansKR[wght].ttf`에서 굵기 400(Regular) 인스턴스를 뽑고 다음 글자만 남긴 수정본입니다. 글리프 모양은 바꾸지 않았고 가족 이름은 `Noto Sans KR` 그대로입니다.

- 기본 라틴, 라틴 확장, 일반 구두점, 원화 기호
- 한글 음절 전체(U+AC00 - U+D7A3), 한글 자모
- KS X 1001의 한자와 기호

가변 축, 힌팅, 레이아웃 테이블(GSUB, GPOS 등)은 제거했습니다. 이 폰트는 단독으로 판매하지 않습니다.

## GitHub Advisory Database

라이브러리 취약점 대조에 쓰는 `vulndb.tsv.gz`는 GitHub Advisory Database(https://github.com/github/advisory-database)의 Maven 권고를 OSV(https://osv.dev)가 배포하는 형식(https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip)으로 받아 가공한 것입니다. Copyright GitHub, Inc. Creative Commons Attribution 4.0 International(CC-BY 4.0, https://creativecommons.org/licenses/by/4.0/)로 배포됩니다.

바꾼 점: 철회된 권고를 빼고, 권고마다 ID, CVE, 심각도, Maven 좌표, 영향 버전 범위, 요약 160자만 남겨 한 줄씩 적었습니다. 만드는 방법은 소스 저장소의 `tools/update-vulndb.py`에 있습니다.

## Retire.js

JavaScript 라이브러리 식별과 취약점 대조에 쓰는 `jsrepo.json.gz`는 Retire.js 프로젝트(https://github.com/RetireJS/retire.js)의 저장소 데이터 `repository/jsrepository.json`(https://raw.githubusercontent.com/RetireJS/retire.js/master/repository/jsrepository.json)을 그대로 담은 것입니다. Apache License 2.0으로 배포됩니다(`licenses/Apache-2.0.txt`).

바꾼 점: 내용은 바꾸지 않고, 받은 곳과 받은 날짜를 함께 적어 gzip으로 묶었습니다. 만드는 방법은 소스 저장소의 `tools/update-jsrepo.py`에 있습니다. appscan은 이 데이터의 식별 규칙 중 JavaScript를 실행해야 하는 방식(`func`)은 쓰지 않습니다.

## CISA Known Exploited Vulnerabilities

`kev.tsv.gz`는 미국 CISA의 Known Exploited Vulnerabilities 카탈로그(https://www.cisa.gov/known-exploited-vulnerabilities-catalog, https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)에서 CVE, 등록일, 랜섬웨어 사용 여부만 남긴 것입니다. CC0 1.0으로 배포됩니다.

## endoflife.date

`eol.tsv.gz`는 endoflife.date(https://endoflife.date, https://github.com/endoflife-date/endoflife.date)의 제품별 지원 주기 중 appscan이 Maven 패키지와 연결하는 제품(Spring Boot, Spring Framework, Spring Security, Log4j, Hibernate ORM, Struts, Tomcat, Jetty, Camel, Quarkus)의 주기, 지원 종료일, 최신 버전만 남긴 것입니다. Copyright endoflife.date contributors. MIT License로 배포됩니다.

## Apache PDFBox 고지문

```
Apache PDFBox
Copyright 2002-2024 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (http://www.apache.org/).

Based on source code contributed to the original PDFBox project.
Copyright (c) 2002-2007, www.pdfbox.org

Includes the Adobe Glyph List
Copyright 1997, 1998, 2002, 2007, 2010 Adobe Systems Incorporated.

Includes the Zapf Dingbats Glyph List
Copyright 2002, 2010 Adobe Systems Incorporated.

Includes the Bidi Mirroring Glyph Property (BidiMirroring-8.0.0.txt)
Copyright 1991-2015 Unicode, Inc.

Includes parts of TwelveMonkeys ImageIO
Copyright 2008-2016 Harald Kuhr
```

## Apache FontBox 고지문

```
Apache FontBox
Copyright 2008-2024 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (http://www.apache.org/).

Based on source code contributed to the original FontBox project.
Copyright (c) 2006-2007, www.fontbox.org

Includes the Script Property (Scripts-10.0.0.txt)
Copyright 2017 Unicode, Inc.
```

## Apache Commons Logging 고지문

```
Apache Commons Logging
Copyright 2003-2014 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (http://www.apache.org/).
```
