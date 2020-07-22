서블릿 초기화 파라미터 : ServletConfig
특정 Servlet이 생성될 때 초기에 필요한 데이터들이 있다. 예를 들어 특정 경로 및 아이디 정보 등..
이러한 데이터들을 초기화 파라미터라고 하며, web.xml에 기술하고 Servlet파일에서는 ServletConfig 클래스를 이용해서 접근(사용)한다.
또한 초기화 파라미터를 web.xml이 아닌 Servlet파일에 직접 기술하는 방법도 살펴보자.

web.xml파일에 초기화 파라미터 기술
<servlet>   
  <servlet-name>ServletInitParam</servlet-name>   
  <servlet-class>com.javalec.ex.ServletInitParam</servlet-class>   

  <init-param>   
    <param-name>id</param-name>   
    <param-value>abcdef</param-value>   
  </init-param>   
  <init-param>   
    <param-name>pw</param-name>   
    <param-value>1234</param-value>   
  </init-param>   
  <init-param>   
    <param-name>path</param-name>   
    <param-value>C:\\javalec\\workspace</param-value>   
  </init-param>   
</servlet>   

~~~~~~~~~~~~~~~~~~~
String id = getInitParameter("id");   
String pw = getInitParameter("pw");   
String path = getInitParameter("path");   


Servlet파일에 초기화 파라미터 기술   
@WebServlet(urlPatterns={"/InitP"}, initParams={@WebInitParam(name="id", value="aaaaa"), @WebInitParam(name="pw", value="99999")})   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

데이터 공유 : ServletContext
여러 Servlet에서 특정 데이터를 공유해야할 경우 context parameter를 이용해서 web.xml에 데이터를 기술하고 Servlet에서 공유하면서 사용할 수 있다.

web.xml파일에 context parameter 기술
Servlet 클래스 제작
public class InitParam extends HttpServlet {   

<context-param>   
  <param-name>id</param-name>    
  <param-value>abc</param-value>   
</context-param>   

String id = getServletContext().getInitParameter("id");   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

웹어플리케이션 감시 : ServletContextListener
웹어플리케이션의 생명주기를 감시하는 리스너가 있습니다. 바로 ServletContextListener입니다.
리스너의 해당 메소드가 웹 어플리케이션의 시작과 종료 시 호출됩니다. (contextDestroyed(), contextInitialized())

web.xml파일에 리스너 클래스 기술
리스너 클래스 제작
public class ServletL implements ServletContextListener{   

<listener>   
  <listener-class>com.javalec.ex.ServletL</listener-class>   
</listener>   

리스너 클래스에 기술(@WebListener)
리스너 클래스 제작
@WebListener // 어노테이션 추가    
public class ServletL implements ServletContextListener{   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Servlet은 JAVA언어를 이용하여 문서를 작성하고, 출력객체를 이용하여 HTML코드를 삽입하였습니다.
JSP는 Servlet과 반대로 HTML코드에 JAVA언어를 삽입하여 동적 문서를 만들 수 있습니다.
HTML코드 안에 JAVA코드를 삽입하기 위해서는 태그를 이용해야한다.

JSP태그 종류
 - 지시자 : <%@ %> : 페이지 속성
 - 주석   : <%-- --%>
 - 선언   : <%! %> : 변수, 메소드 선언
 - 표현식 : <%= %> : 결과값 출력
 - 스크립트릿 : <% %> : JAVA 코드
 - 액션태그 : <jsp:action> </jsp:action> : 자바빈 연결

JSP 동작 원리
  1. 웹브라우저 요청
  2. JSP >> Servlet
  3. Servlet >> class
  4. 웹브라우저 응답

JSP 내부 객체
 : 개발자가 객체를 생성하지 않고 바로 사용할 수 있는 객체
   JSP에서 제공되는 내부 객체는 JSP 컨테이너에 의해 Servlet으로 변화될 때 자동으로 객체 생성

내부 객체 종류
 - 입출력 객체 : request, respons, out
 - 서블릿 객체 : page, config
 - 세션 객체 : session
 - 예외 객체 : exception

스크립트릿 : <% java 코드 %>
선언 : <%! java 코드 %>
표현식 : <%= java 코드 %>

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

지시자
 - page : 해당 페이지의 전체적인 속성 지정
            <%@ page import="java.util.Arrays" %>   
 - include : 별도의 페이지를 현재 페이지에 삽입
               <%@ include file="include01.jsp" %>   
 - taglib : 태그라이브러리의 태그 사용
             
request 객체   
웹브라우저를 통해 서버에 어떤 정보를 요청하는 것을 request라고 한다.   

관련 메소드   
 - getContextPath() : 웹 어플리케이션의 컨텍스트 패스를 얻는다.
 - getMethod() : get 방식과 post 방식을 구분할 수 있다.
 - getSession() : 세션 객체를 얻는다.
 - getProtocol() : 해당 프로토콜을 얻는다.
 - getRequestURL() : 요청 URL을 얻는다.
 - getRequestURI() : 요청 URI를 얻는다.
 - getQueryString() :쿼리스트링을 얻는다.

Parameter 메소드   
 - getParameter(String name)  // name의 value 값을 반환
 - getParameterNames()   // 받아온 값이 있는 name을 반환
 - getParameterValues(String name)  // value 값이 여러개(배열)일 때 사용

response 객체   
웹브라우저의 요청에 응답하는 것을 response라 한다.

request 객체 관련 메소드
 - getCharacterEncoding() : 응답할 때 문자의 인코딩 형태를 구한다.
 - addCookie(Cookie) : 쿠키를 지정한다.
 - sendRedirect(URL) : 지정한 URL으로 이동.  // 예) response.sendRedirect("good.jsp")   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

액션 태그   
JSP 페이지 내에서 어떤 동작을 하도록 지시하는 태그. (페이지 이동, 페이지 include 등)

forward : 현재의 페이지에서 다른 특정 페이지로 전활할 때 사용.    
            <jsp:forward page="sub.jsp" />   

include : 현재 페이지에 다른 페이지를 삽입할 때 사용.    
            <jsp:include page="include02.jsp" flush="false" />   

param : forward 및 include 태그에 데이터 전달을 목적으로 사용되는 태그이다. 이름과 값으로 이루어져있다.   
          <jsp:forward page="forward_param.jsp">   
              <jsp:param name="id" value="abcdef" />   
              <jsp:param name="pw" value="1234" />   
          <jsp:forward>   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

쿠키    
웹브라우저에서 서버로 어떤 데이터를 요청하면 서버측에서는 알맞은 로직을 수행한 후 데이터를 웹브라우저에 응답합니다.   
그리고 서버는 웹브라우저와의 관계를 종료합니다. 이렇게 웹브라우저에 응답 후 관계를 끊는 것은 http 프로토콜의 특징입니다.   
연결이 끊겼을 때 어떤 정보를 지속적으로 유지하기 위한 수단으로 쿠키라는 방식을 사용합니다.   
쿠키는 서버에서 생성하여 서버가 아닌 클라이언트측에 특정 정보를 저장합니다. 그리고 서버에 요청할 때마다 쿠키의 속성값을 참조 또는 변경할 수 있습니다.

쿠키 관련 메소드
 - setMaxAge() : 쿠키의 유효 기간을 설정
 - setPath() : 쿠키 사용의 유효 디렉토리를 설정 (잘 사용하지 않음)
 - setValue() : 쿠키의 값을 설정
 - setVersion() : 쿠키 버전을 설정
 - getName() : 쿠키의 이름을 얻는다.

response.addCookie() 를 이용하여 response객체에 쿠키를 싣는다.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

세션   
서버와의 관계를 유지하기 위한 수단   
쿠키와 달리 클라이언트의 특정 위치에 저장되는 것이 아니라 서버상에 객체로 존재.   
세션은 서버에서만 접근이 가능하여 보안이 좋고, 저장할 수 있는 데이터에 한계가 없다.   

세션 문법   
클라이언트 요청 >> session 자동 생성 >> Session 속성 설정    

세션 관련 메소드
 - setAttribute() : 세션에 데이터 저장
 - getAttribute() : 세션에서 데이터를 얻는다.
 - getAttributeNames() : 세션에 저장되어 있는 모든 데이터의 이름을 얻는다.
 - getId() : 자동 생성된 세션의 유니크한 아이디를 얻는다.
 - isNew() : 세션이 최초 생성되었는지, 이전에 생성된 세션인지 구분 (true or false 반환)
 - getMaxInactiveInterval() : 세션의 유효 기간을 얻는다. (가장 최근 요청 시점을 기준으로 카운트)
 - removeAttribute() : 세션에서 특정 데이터를 제거
 - Invalidate() : 세션의 모든 데이터 삭제

Object obj1 = session.getAttribute("mySessionName");   

Enumeration enumeration1 = session.getAttributNames();   


