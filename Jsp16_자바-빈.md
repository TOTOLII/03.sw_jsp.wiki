* 빈이란?     
  반복적인 작업을 효율적으로 하기 위해 사용하는 것.     
  데이터(속성)과 기능(메소드)로 이루어진 클래스이다.     
  페이지를 만들고 액션태그를 이용하여 사용한다.     
        
* 빈 만들기      
  빈을 만든다는 것은 데이터 객체를 만들기 위한 클래스를 만드는 것이다.    
  
* 빈 관련 액션 태그      
  useBean : 특정 빈을 사용한다고 명시하는 것.     
  <jsp:useBean id="빈이름"  class="패키지명을 포함한 클래스 이름" scope="스코프 범위"/>     
      
  scope 속성     
  page : 생성된 페이지 내에서만 사용 가능.    
  request : 요청된 페이지 내에서만 사용가능.    
  session : 웹브라우저의 생명주기와 동일하게 사용가능.    
  application : 웹 어플리케이션 생명주기와 동일하게 사용 가능.    
         
  setProperty : 데이터 값을 설정할 때 사용    
  <jsp:setProperty name="빈이름" property="속성이름" value="속성(데이터) 값"/>         
                
  getProperty : 데이터 값을 가지고 올떄 사용.     
  <jsp:getProperty name="빈이름" property="속성이름"/>      
     
      
  