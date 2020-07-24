* 예외처리의 필요성     
  톰캣에서 제공되는 기본적인 예외 페이지가 보여진다면      
  불쾌감을 일으킬수 있어 UI적으로 예쁘고 좀 더 친절한 페이지로 유도하기 위해 필요하다.      
       
* 예외처리      
  1. page 지시자를 이용한 예외 처리      
     <%@ page errorPage="페이지 주소" %>로 사용하며 에러가 발생하면 ""안의 페이지로 넘어간다.      
     ""안의 페이지에서는 <%@ page isErrorPage="true"%>로 받는다.       
     기본은 false로 되어 있으므로 꼭 true로 지정을 해줘야함.        
     <% exception.getMessage() %>를 참조할 수 있다.
     <% response.setStatus(200); %>으로 꼭 명시 해줘야 함.    
     명시를 하지 않으면 500로 설정 될 수가 있는데, 500으로 설정 될 경우 웹 브라우져 자체 에러 메세지를 송출하기 때문이다.      
       
  2. web.xml 파일 이용     
       
  ``` 
     <error-page>      
       <error-code> 404 </error-code>      
        <location> /error404.jsp </location>      
     </error-page>       
           
     <error-page>      
       <error-code> 500 </error-code>     
       <location> /error500.jsp </location>      
     </error-page>      
  ```