* Jsp 특징    
  동적 웹 어플리케이션 컴포넌트    
  Jsp 확장자    
  클라이언트의 요청에 동적으로 작동하고, 응답은 html을 이용.    
  jsp는 서블릿으로 변환되어 실행.   
  MVC패턴에서 View로 이용됨      
      
* MVC 패턴
  홈페이지 주소를 입력함 > 요청 > Controller(servlet)가 판단 > 홈페이지를 열어 달라는 요청임으로 > model로 들어감 >     
  모델에서 데이터베이스 처리를 실시 > Controller 전송 > 데이터 가공이 완료 > View로 전송 > 사용자의 요청에 응답하여 페이지 출력     
        
* 
  홈페이지 주소를 입력함 > 요청 > Controller(servlet)가 판단 > 홈페이지를 열어 달라는 요청임으로 > model로 들어감 >     
  모델에서 데이터베이스 처리를 실시 > Controller 전송 > 데이터 가공이 완료 > View로 전송 > 사용자의 요청에 응답하여 페이지 출력     
        
* 프로젝트 생성     
  new > project > Dynamic Web Project > project 이름 설정 앞글자 소문자 > next > next > Generate ~ 체크박스 체크 후 생성 // 각 프로젝트를 구분해 주는 이름      
  webContent > new > JSP File 생성 
     
* JSP 아키텍처    
  1. 아키텍처     
     .jsp file(helloworld.jsp) > java 파일로 변환 > java file(helloworld_jsp.java) > 컴파일 > class file(hellow_jsp.class)    
      
  2. 생성 파일 위치        
     아파치 폴더 > work > Catalina > localhost > 생성한 프로젝트명 폴더 > org > apache > jsp