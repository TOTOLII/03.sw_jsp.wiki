* Servlet 특징    
  동적 웹어플리케이션 컴포넌트.    
  .java 확장자     
  클라이언트의 요청에 동적으로 작동하고, 응답은 html을 이용.     
  java thread 이용하여 동작(다른 언어에 비해 한번에 몰려서 많이 들어올 때도 서버에 부하가 적게 걸린다.)     
  MVC패턴에서 Controller로 이용이 된다.     
      
*MVC패턴에서 Controller의 역활    
 웹 페이지에서 요청 > Controller에서 요청을 확인 후 필요한 대처를 판단 > Model로 넘어감 > DB에서 처리     
 DB에서 처리된 데이터를 Controller로 넘김 > Controller 에서 View(JSP)로 넘김.     
     
* web.xml에 서블릿 맵핑     
  너무 길고, 보안에 노출되어 있는 경로를 간단하게 맵핑하는 것.      
       
  예) 기존 경로 : http://localhost:8181/helloworld/servlet/com.javalec.ex.HelloWorld //경로 위치가 훤히 나옴.(보안에 문제)     
    URL맵핑경로 : http://localhost:8181/helloWorld/HWorld //컨텐츠명/간단한 위치설정    
      
* 맵핑의 방법     
    
  1. web.xml사용    
     
     WebContent > WEB-INF > lib > web.xml에서 편집     
     <servlet> 밑 부분이 해당되는 내용임.       
     <servlet-name>  : 임의의 이름을 만들어 줌.     
     <servlet-class> : 매핑할 클래스 파일명을 패키지명을 포함하여 정확하게 입력 한다.    
     <url-pattern> : servlet-cass의 클래스를 매핑할 임의의 이름을 입력한다.      
                     **"/"로 시작해야 한다는 점을 주의 해야 한다.**    

  2. 어노테이션을 이용    
     @WebServlet("/이름")으로 사용       
        
   **두 방법 모두 매핑으로 인하여 http://localhost:8181/helloWorld/Hworld 로 바뀌었다.**        
