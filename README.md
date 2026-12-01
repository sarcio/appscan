# appscan

Java 웹 애플리케이션 분석기 (v0.5.1)

war 파일이나 웹 애플리케이션 디렉터리를 분석해 web.xml, weblogic.xml, JSP, 클래스, 라이브러리, 프로퍼티에서 다른 WAS(특히 Apache Tomcat)로 옮길 때 확인할 항목을 PDF와 로그로 정리하는 도구입니다.

실행 파일은 아직 올리지 않았습니다. 라이브러리 라이선스를 정리한 뒤 올릴 예정입니다. 사용법과 분석 항목은 소스 저장소의 README를 기준으로 하며, 요약은 다음과 같습니다.

- 요구사항: Java 7 이상 (Java 8에서 확인)
- 실행: `java -jar appscan.jar -f <war 파일 또는 디렉터리>`
- 결과: `data/<시각>_<이름>/summary.pdf` 등
