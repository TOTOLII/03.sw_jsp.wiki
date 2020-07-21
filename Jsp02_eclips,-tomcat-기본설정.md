* 다운로드 주소     
      
  eclips     
  https://www.eclipse.org/downloads/packages/release/2020-06/r/eclipse-ide-enterprise-java-developers    
      
  tomcat(7.0)     
  http://apache.tt.co.kr/tomcat/tomcat-7/v7.0.105/bin/apache-tomcat-7.0.105.zip     
      
* 설정   
  eclips : workspace 설정     
           console > Servers > new Server > tomcat파일 위치 지정 > 생성된 서버 더블 클릭     
           > Use Tomcat ~ 선택 > Http/1.1 port = 8181로 변경 > publish module context~ 설정    
           **port를 8181로 변경하는 이유 : 오라클 서버를 사용시 port 번호가 8080으로 지정 되어 있기 때문.**    
