커넥션풀
DAO(Data Access Object)   
데이터베이스에 접속해서 데이터 추가, 삭제, 수정 등의 작업을 하는 클래스이다.
일반적인 JSP 혹은 Servlet 페이지 내에 위의 로직을 함께 기술할 수도 있지만 유지보수 및 코드의 모듈화를 위해 별도의 DAO 클래스를 만들어 사용한다.

DTO(Data Transfer Object)   
DAO 클래스를 이용하여 데이터베이스에서 데이터를 관리할 때 데이터를 일반적인 변수에 할당하여 작업할 수도 있지만 해당 데이터의 클래스를 만들어 사용한다.

Class.forName(driver);   
connection = DriverManager.getConnection(url, uid, upw);   
int n;   
String query = "insert into memberforpre(id, pw, name, phone) values (?, ?, ?, ?)";   
preparedStatement = connection.preparedStatement(query);   

preparedStatement.setString(1, "abc");   
preparedStatement.setString(2, "123");   
preparedStatement.setString(3, "홍길동");   
preparedStatement.setString(4, "010-1234-5678");  
n = preparedStatement.executeUpdate();   

커넥션풀(DBCP : DataBase Connection Pool)
  : 클라이언트에서 다수의 요청이 발생할 경우 데이터베이스에 부하가 발생한다. 이 문제를 해결하기 위해 커넥션풀 기법을 이용한다.

try {   
  Context context = new InitialContext();   
  dataSource = (DataSource)context.lookup("java:comp/env/jdbc/Oracle11g");    


---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

로그인을 한 상태이면 main.jsp 페이지로 보내기   
<% if(session.getAttribute("ValidMem") != null) { %>   
  <jsp:forward page="main.jsp" />   
<% } %>   

forward와 Redirect의 차이   
forward : 웹 브라우저에는 최초에 호출한 URL이 표시되고, 이동한 페이지의 URL 정보는 확인 불가.   
            또는 현재 실행 중인 페이지와 FORWARD에 의해 호출될 페이지는 Request 객체와 Response 객체를 공유한다.   

Redirect : URL을 지시된 주소로 바꾸고 해당 주소로 이동한다. 다른 웹 컨테이너에 있는 주소로 이동하며 새로운 페이지에서는 Request와 Response 객체가 새롭게 생성된다.   
            ★ 시스템에 변화가 생기는 요청(회원가입, 글쓰기 등)의 경우에는 redirection을 사용하는 것이 바람직하다.   

버튼 클릭 시 join.jsp 페이지 열기
<input type="button" value="회원가입" onclick="javascript:window.location='join.jsp'">   

자바 스크립트 연동   
<script type="text/javascript" src="members.js"></script>   