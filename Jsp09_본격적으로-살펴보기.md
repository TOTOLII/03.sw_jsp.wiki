* 태그의 개념 이해    
  Servlet은 Java를 이용하여 문서를 작성하고 출력개체를 이용하여 HTML코드를 삽입.     
  JSP는 이와 반대로 HTML코드에 Java언어를 삽입하여 동적 문서를 만들수 있다.    
  HTML 코드안에 Java코드를 삽입하기 위해서는 태그를 이용해야 한다.     
      
* 태그 종류    
     
  지시자     : <%@    %> : 페이지 속성     
  주석       : <%-- --%>        
  선언       : <%!    %> : 변수, 메소드 선언     
  표현식     : <%=    %> : 결과값 출력     
  스크립트릿 : <%     %> : Java 코드     
  액션태그   : <jsp:action> </jsp:action> : 자바빈 연결     
        
  **Html의 주석은 소스코드 보기를 하면 보이는 반면,**      
  **Jsp는 서버에서 실행되기 떄문에 보이지 않는다.**       
       
* 동작 원리    
  클라이언트가 웹브라우져로 helloWorld.jsp를 요청 > Jsp컨테이너가 Jsp파일을 Serv1et(.java)파일로 변환       
  Servlet파일은 컴파일 된 후 클래스파일(.class)로 변환 > 요청한 클라이언트에게 Html파일 형태로 응답.    
     
  **클라이언트 > 요청 > JSP > Servlet 유무를 판단**     
  **없는 경우 Servlet.java(.class>를 이용하여 생성 > 메모리로 올림**    
  **두번째로 요청이 들어오면 만들어 두었던 Servlet을 사용**    
  **servlet보다는 약간 느리지만 다른 언어들 보다는 빠름**     
     
* 내부 객체     
  개발자가 객체를 생성하지 않고 바로 사용할 수 있는 객체.     
  JSP에서 제공되는 내부객체는 JSP컨테이너에 의해 Servlet으로 변화될 때 자동으로 생성됨.    

  입출력 : request, response, out     
  서블릿 : page, config    
  세션   : session     
  예외   : exception     
