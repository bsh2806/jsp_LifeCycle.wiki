예외 페이지
에러가 발생한 페이지를 그대로 노출하지 않기 위해서 예외 페이지를 만들어 보여준다.

page 지시자를 이용한 예외처리
<%@ page errorPage="errorPage.jsp"%>  // 에러가 발생할 수 있는 jsp 파일에 이 문구를 넣어놓는다.   

errorPage.jsp   
<%@ page isErrorPage="true"%>   // 예외 페이지임을 명시   
<% response.setStatus(200); %>   // 정상 페이지임을 알리기 위해 Status 값을 200으로 설정   
<%= exception.getMessage() %>   // 에러 발생 이유 나타내기   (exception 객체는 isErropage="true" 로 설정한 jsp에서만 사용할 수 있는 객체이다.)

web.xml 파일을 이용한 예외처리
<error-page>   
  <error-code>404</error-code>   
  <location>/error404.jsp</location>   
</error-page>   
// 404 에러가 발생하면 error404.jsp 실행

<error-page>   
  <error-code>500</error-code>   
  <location>/error500.jsp</location>   
</error-page>   
// 500 에러가 발생하면 error500.jsp 실행

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

자바 빈   
반복적인 작업을 효율적으로 하기 위해 빈을 사용한다. 빈이란, JAVA 언어의 데이터(속성)와 기능(메소드)으로 이루어진 클래스이다.
jsp 페이지를 만들고 액션태그를 이용하여 빈을 사용한다. 그리고 빈의 내부 데이터를 처리한다.

빈 관련 액션태그 (useBean, setProperty, getProperty)   
useBean : 특정 Bean을 사용한다고 명시할 때 사용   
  <jsp:useBean id="student" class="com.javalec.ex.Student" scope="page" />   
id : 빈 이름  //  class : 클래스 이름 (패키지명까지)   
scope    
 page : 생성된 페이지 내에서만 사용 가능.   
 request : 요청된 페이지 내에서만 사용 가능.   
 session : 웹브라우저의 생명주기와 동일하게 사용 가능.   
 application : 웹 어플리케이션의 생명주기와 동일하게 사용 가능.   

setProperty   
  <jsp:setProperty name="student" property="name" value="홍길동" />   
name : 빈 이름  //  property : 속성 이름  //  value : 속성 값   

getProperty   
  <jsp:getProperty name="student" property="name" />   
name : 빈 이름  //  property : 속성 이름  // 반환값 = '홍길동'   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

데이터 베이스   

테이블 생성 : create table member(id varchar2(20) primary key, pw varchar2(20));   
member : 테이블명  //  varchar2 : 자료형  //  20 : 사이즈  //  primary key : 중복 허용 X

테이블 검색 : select * from tab;   
테이블 삭제 : drop table member;   

레코드 추가 : insert into member(id, pw) values('abc', '123');   
member : 테이블명  //  id, pw : 칼럼명  //  values('abc', '123') : 앞에 있는 칼럼에 들어갈 값 (앞에 칼럼 나열 순으로 데이터가 입력됨)

레코드 검색 : select * from member;   
* : 칼럼명 (*는 모든 칼럼을 의미)  //  member : 테이블명

레코드 수정 : update member set pw='000' where id='abc';   
member : 테이블명  //  set pw='000' : 칼럼명='값' 으로 수정  //  where id='abc' : 조건(id가 abc인 데이터를 찾아서 수정해라)   

레코드 삭제 : delete from member where id='abc';   
member : 테이블명  //  where ~ : 조건(id가 abc인 데이터를 member 테이블에서 찾아서 삭제해라)

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------