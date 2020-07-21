웹프로그래밍
웹프로그래밍 : 웹어플리케이션을 구현하는 행위
웹어플리케이션 : 웹을 기반으로 작동하는 프로그램
웹 : 1개 이상의 사이트가 연결되어있는 인터넷 서비스의 한가지 형태
인터넷 : 1개 이상의 네트워크가 연결되어 있는 형태

- 프로토콜 : 네트워크상에서 약속한 통신규약 (http, FTP, SMTP, POP, DHCP)
- IP : 네트워크상에서 컴퓨터를 식별할 수 있는 주소
- DNS : IP주소를 인간이 쉽게 외우도록 맵핑한 문자열
- Port : IP주소가 컴퓨터를 식별할 수 있게 해준다면, Port번호는 해당 컴퓨터의 구동되고 있는 프로그램을 구분할 수 있는 번호

JSP(Java Server Page) : HTML 파일 내에 JAVA 언어를 삽입한 문서
Servlet(Server Applet) : JAVA 언어로 이루어진 웹프로그래밍 문서
컴포넌트 : JSP, Servlet, HTML 등의 웹어플리케이션을 구현하기 위한 구성요소

웹서버 : 클라이언트의 요청에의해 정보를 제공해주는 서버.   
           별도의 구현이 필요한 로직이 있을 경우 웹어플리케이션 서버에 요청.
웹브라우저 : 웹서버에 정보를 요청하고, 웹서버로부터 정보를 받는 매개체. 이때 HTTP 프로토콜을 사용함.

웹프로그램의 동작 순서 : 클라이언트 > 웹서버 > 웹어플리케이션 서버 > 데이터베이스 > 웹어플리케이션 서버 > 웹서버 > 클라이언트

JAVA, HTML, JavaScript, Jquery, CSS 언어들의 학습이 필요.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

JSP 특징
 - 동적 웹어플리케이션 컴포넌트
 - .jsp 확장자
 - 클라이언트의 요청에 동적으로 작동하고, 응답은 HTML을 이용
 - jsp는 서블릿으로 변환되어 실행.
 - MVC 패턴에서 View로 이용됨.

Servlet 특징
 - 동적 웹어플리케이션 컴포넌트
 - .java 확장자
 - 클라이언트의 요청에 동적으로 작동하고, 응답은 HTML을 이용
 - java thread 이용하여 동작
 - MVC 패턴에서 Controller로 이용됨

서블릿맵핑
주소 뒤에 입력하는 상세 주소를 설정하는 것.
서블릿맵핑을 하는 이유 : 너무 길고, 보안에 문제가 생길 수 있기 때문

web.xml에서 서블릿맵핑 방법
<servlet>   
  <servlet-name>helloworld</servlet-name>   
  <servelt-class>com.javalec.ex.HelloWorld</servlet-class>   
</servlet>   
<servlet-mapping>   
  <servlet-name>helloworld</servlet-name>   
  <url-pattern>/hw</url-pattern>   
</servlet-mapping>   

어노테이션을 이용한 서블릿맵핑
java 파일 내에서 
@WebServlet("/HWorld")

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Servlet
- Servlet 클래스는 HttpServlet 클래스를 상속 받음

protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {   
HttpServletRequest : 클라이언트의 요청처리객체   
HttpServletResponse : 클라이언트의 응답처리객체

Get 방식 : URL 값으로 정보가 전송되어 보안에 약함. // doGet() 메소드   
Post 방식 : header를 이용해 정보가 전송되어 보안에 강함. // doPost() 메소드   

doGet()
 - html 내 form 태그의 method 속성이 get일 경우 호출된다.
 - 웹 브라우저의 주소창을 이용하여 servlet을 요청한 경우에도 호출된다.

response.setContentType("text/html; charset=euc-kr");   // html, 인코딩 방식 : euc-kr 로 응답하겠다.    
PrintWriter writer = response.getWriter();   

doPost()
 - html 내 form 태그의 method 속성이 post일 경우 호출된다.

Context Path (컨텍스트 패스)   
WAS(Web Application Server)에서 웹 어플리케이션을 구분하기 위한 path이다.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Servlet 작동 순서
클라이언트에서 servlet 요청이 들어오면 서버에서는 servlet 컨테이너를 만들고, 요청이 있을 때마다 스레드가 생성된다.

Servlet 라이프사이클(생명주기)
Servlet의 사용도가 높은 이유는 빠른 응답 속도 때문이다.
Servlet은 최초 요청 시 객체가 만들어져 메모리에 로딩되고, 이후 요청 시에는 기존의 객체를 재활용하게 된다. 따라서 동작 속도가 빠르다.
  Servlet 객체 생성 > Init() 호출 > service(), doGet(), doPost() 호출 >> destroy() 호출
최초 한번 > 최초 한번 > 요청 시 매번 > 마지막 한번

Servlet 선처리, 후처리   
선처리(Init() 전) : @PostConstruct   
후처리(destroy() 후) : @PreDestroy   
@Override와 같이 메소드 위에 적어준다. 그러나 선처리, 후처리 메소드는 오버라이드와는 달리 있는 것을 고쳐쓰는 것이 아닌 새로운 메소드를 생성하는 것이다.   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

HTML Form 태그   
 - 서버 쪽으로 정보를 전달할 때 사용하는 태그

input    
속성(type, name, value)    
 - type : 태그 종류 지정(ex. text, password, submit, checkbox, radio, reset)
 - name : input 태그 이름
 - value : name에 해당하는 값(ex. name = value)

<form action="FormEx" method="post">   
 - FormEx : 요청하는 컴포턴트 이름 (서블릿맵핑 이름)
 - post : 요청을 처리하는 방식 

Servlet Parameter   
Form 태그의 submit 버튼을 클릭하여 데이터를 서버로 전송하면, 해당 파일(Servlet)에서는 HttpServletRequest 객체를 이용하여 Parameter 값을 얻을 수 있다.

Servlet 파일 - 관련 메소드   
 - getParameter("name") : name에 들어있는 value 값을 반환
 - getParameterValue("name") : 체크박스처럼 value 값이 여러개일 때 사용(배열)
 - getParameterNames() : HTML에서 넘어온 name들 보여주기

한글 처리
 - Get 방식 : <Connector URIEncoding="EUC-KR", port=   
                 'server.xml'에서 'Connector'를 찾아서 'URIEncoding="EUC-KR"'을 입력한다.   
 - Post 방식 : request.setCharacterEncoding("EUC-KR");   
                  doPost 메소드 내에 위 메소드를 삽입.   

---


