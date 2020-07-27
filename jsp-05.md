<jsp:useBean id="dto" class="com.javalec.ex.MemberDto" />   
<jsp:setProperty name="dto" property="*" />   
전 페이지 form에서 dto의 변수명과 같은 name을 갖는 value 값들을 자동으로 넣어준다.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

파일 업로드
<form action="fileFormOk.jsp" method="post" enctype="multipart/form-data">   
  파일 : <input type="file" name="file"><br />   
  <input type="submit" value="FileUpload">   
</form>    

fileFormOk.jsp
String path=request.getRealPath("fileFolder");    
int size = 1024 * 1024 * 10; // 10mb(용량)    
String file="";   
String orifile="";   

try {   
  MultipartRequest multi = new MultipartRequest(request, path, size, "EUC-KR", new DefaultFileRenamePolicy());   
  Enumeration files = multi.getFileNames();   
  String str = (String)files.nextElement();   

  file = multi.getFilesystemName(str);   
  oriFile = multi.getOriginalFileName(str);    
} catch (Exception e) {}    
}    

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

EL (Expression Language)
표현식 또는 액션 태그를 대신해서 값을 표현하는 언어이다.
<% =value %>  -------->  ${value}   
    표현식     -------->                 EL

<jsp:getProperty name="member" property="name" />  -------->  ${member.name}   
액션 태그                                           -------->                             EL

내장 객체
pageScope : page 객체를 참조하는 객체  ${pageScope.page_name}   
requestScope : request 객체를 참조하는 객체   
sessionScope : session 객체를 참조하는 객체   
applicationScope : applicationScope 객체를 참조하는 객체   

param : 요청 파라미터를 참조하는 객체   
paramValues : 요청 파라미터(배열)를 참조하는 객체   
initParam : 초기화 파라미터를 참조하는 객체   
cookie : cookie 객체를 참조하는 객체   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

JSTL (JSP Standard Tag Library)   
JSP의 경우 HTML 태그와 같이 사용되어 전체적인 코드의 가독성이 떨어진다. 이런 단점을 보완하고자 만들어진 태그 라이브러리가 JSTL이다.

JSTL에서 제공하는 라이브러리 (Core, XML Processing, I18N formatting, SQL, Functions)
Core 라이브러리
  : 기본적인 라이브러리로 출력, 제어문, 반복문 같은 기능이 포함돼있다.
<%@ taglib uri=http://java.sun.com/jsp/jstl/core prefix="c" %>

출력 태그
  <c:out value="출력값" default="기본값" escapeXml="true or false">   

변수 설정 태그
  <c:set var="변수명" value="설정값" target="객체" property="값" scope="범위">   

변수 제거 태그
  <c:remove var="변수명" scope="범위">

예외 처리 태그
  <c:catch var="변수명">   

제어문(if) 태그
  <c:if test="조건" var="조건 처리 변수명" scope="범위">   

제어문(swich) 태그   
  <c:choose>   
  <c:when test="조건">처리 내용</c:when>   
  <c:otherwise>처리 내용</c:otherwise>   
  </c:choose>   

반복문(for) 태그   
  <c:forEach items="객체명" begin="시작 인덱스" end="끝 인덱스" step="증감식" var="변수명" varStatus="상태변수">

페이지 이동 태그
  <c:redirect url="url">

파라미터 전달 태그
  <c:param name="파라미터명" value="값">

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

FrontController 패턴
  : 클라이언트의 다양한 요청을 한 곳으로 집중시켜 개발 및 유지보수에 효율성을 극대화한다. (요청 받은 서블릿이 직접 처리)

Command 패턴
  : 클라이언트들로부터 받은 요청들에 대해서 서블릿이 직접 처리하지 않고, 해당 클래스가 처리.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

포워딩
  : 서블릿 또는 JSP에서 요청을 받은 후 다른 컴포넌트로 요청을 위임할 수 있다.

RequestDispatcher 클래스
  : 요청 받은 요청객체(request)를 위임하는 컴포넌트에 동일하게 전달할 수 있다.
RequestDispatcher dispatcher = request.getRequestDispatcher("/dispatcherJsp.jsp");   // "/dispatcherJsp.jsp" : 파일 경로    
dispatcher.forward(request, response);   

HttpServletRespose 클래스
  : 위 클래스와 동일하게 요청을 위임하는 클래스이다. 차이점은 요청 받은 요청 객체를 위임 받은 컴포넌트에 전달하는 것이 아닌, 새로운 요청 객체를 생성한다.

