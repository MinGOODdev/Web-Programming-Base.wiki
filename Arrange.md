### JSP / Servlet Container 란
- ..

### JSP 의 풀네임
- Java Server Pages

### JSP 문서의 구성 요소 3가지
- 지시자
- 스크립팅
- 액션 태그

### 디렉티브의 종류 3가지
- page
- taglib
- include

### Tomcat에서 어플리케이션을 Deploy하는 방법 3가지
- Tomcat 화면 상에서 manager 창 이동
- webapps 폴더로 대상 폴더 복사
- server.xml 파일 수정 <Context path="/jsp" docBase="d:\jsp" reloadable="true"/>

### page directive 속성 중 페이지를 실행하는 도중 에러가 발생할 때 보여줄 페이지를 지정하는 속성
- errorPage

### jsp 페이지에서 다른 내장 객체를 얻거나 하나의 페이지에서 다른 페이지로 제어권 등을 넘겨줄 때 사용하는 내장 객체
- pageContext

### 서블릿이 초기화될 때, JSP 컨테이너가 환경 정보를 서블릿으로 전달하기 위해 사용하는 내장 객체
- config

### tomcat에서 jsp 파일이 위치하는 폴더
- webapps

### jsp의 내장 객체 중 scope와 관련 있는 내장 객체를 언급하고 scope가 짧은 순으로 나열
- pageContext
- request
- session
- application

### jsp에서 사용하는 page directive 속성
- contentType
- import
- session
- buffer
- autoFlush
- info
- errorPage
- isErrorPage
- pageEncoding
- isELIgnored
- deferredSyntaxAllowedAsLiteral
- trimDirectiveWhitespaces

### 지정한 페이지로 웹 문서를 이동시키는 response 객체의 메소드
- sendRedirect(String location)

### JSP 에서 사용하는 내장 객체
- request, response
- out
- pageContext
- application
- session
- config
- page
- exception

### JSP action tag 의 include 와 directive tag 의 include 의 차이
- directive tag 는 페이지의 특정 영역에 다른 문서를 포함
- jsp action tag 는 현재 페이지에 다른 페이지를 포함
