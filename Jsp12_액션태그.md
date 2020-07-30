* 액션 태그     
  JSP페이지 내에서 어떤 동작을 하도록 지시하는 태그      
  페이지 이동, 페이지 include등     
  forward, include, param 등이 있음.      
        
  forward       
  현재 페이지에서 다른 특정 페이지로 전환할 때 사용한다.       
  <jsp:forward page="sub.jsp"/> 으로 사용      
  **URL은 변하지 않지만 소스코드는 괄호안의 jsp의 소스 코드로 출력된다.**     
      
* include     
  현재 페이지에 다른 페이지를 삽입.     
     
* param
  forward 및 include 태그에 데이터 전달을 목적으로 사용되는 태그     
  이름과 값으로 이루어져 있다.