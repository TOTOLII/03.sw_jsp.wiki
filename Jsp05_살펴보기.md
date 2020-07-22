* 프로젝트 만들기     
  Servlet 클래스는 HttpServlet 클래스를 상속 받는다     
  Servlet(Interface) > GenericServlet(abstract) > Httpservlet   
     
* 요청처리 및 응답처리     
  요청 : Client > request(요청) > Web Aplication Server(Tomcat)      
  응답 : Web Aplication Server(Tomcat) > response > Client    
       
  예) 어느 홈페이지에서 로그인 페이지 > ID, PW입력 로그인 시도 (request 객체에 실어져 전달 됨) > 서버로 전달       
      서버에서는 DB를 조회하여 값을 내놓음 > 회원이 맞으면 로그인 후 페이지 산출 (response 객체에 실어 전달함) > 로그인 후 화면 출력    
          
      ``` HttpServletReques 요청처리변수명, HttpSErvletREsponse 응답처리변수명 ``` 으로 사용    
      응답처리변수명.setContentType("text/html"); 응답을 할때 컨텐츠 타입을 지정    
      Servlet의 경우 자바파일이므로 Html 코드가 없다.     
      따라서 Write라는 스트림을 만들어 준다. 형식은 아래와 같다.   
      PrintWriter 변수명 = 응답처리 변수명.getWriter();    
      Writer.println("<html>"); 등과 같은 html 옵션을 일일이 써줘야 한다.    
         
* Get & Post 방식    
  클라이언트 쪽에서 서버쪽으로 요청(request) 할때 사용하는 방식임.   
  두개중 어느것을 사용하는 가는 Html 안의 메소드 방식에 따라 달라짐.   
  만약 get방식으로 요청이 들어오면 웹 어플리케이션 서버에서는 doGet 메소드가 호출되면서 실행됨.     
  같은 방법으로 Post방식으로 요청이 들어오면 웹 어플리케이션 서버에서는 doPost 메소드가 호출되면서 실행됨.    
     
* get과 post의 차이     
  get : 주소창을 타고 데이터가 넘어가기 때문에 보안에 취약,     
        글자수에 제한이 있어 정상적으로 데이터가 넘어가지 않을 수 있음          
  post : 데이터가 html header를 타고 넘어가기에 주소창에 데이터가 보이지 않음.(보안에 강함)   
      
* doGet()    
  html내 form태그의 method속성이 get일 경우 호출된다.    
  웹브라우저의 주소창을 이용하여 servlet을 요청한 경우에도 호출된다.    
  HttpServletRequest > 클라이언트의 요청 처리 객체    
  HttpServletResponse > 클라이언트에게 응답 처리 객체     
  응답객체변수명.setContentType("text/html; charset=euc-kr); 에서     
  **charset = euc-kr 지정을 해줘야 한국어가 깨지지 않는다.**    
    
* doPost()     
  html내 form태그의 method 속성이 post일 경우 호출된다.      
     
* 컨텍스트 패스     
  WAS(Web Application Server)에서 웹 어플리케이션을 구분하기 위한 path 이다.    
  이클립스에서는 프로젝트를 생성하면 자동으로 server.xml에 추가된다.    