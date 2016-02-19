* Undeploy current server:   
    go to https://monteverdi.informatik.uni-freiburg.de/tomcat/ -> Manager App  
    Click "undeploy" for the rows "Website" and "WebsiteEclipseBridge"
* Build the packages:  
    * build warproduct for WebsiteEclipseBridge:  
      WebEcliseBridge/WebsiteEclipseBridge.warproduct -> "Use the Eclipse WAR product export wizard ..."  
      (choose some temporary destination for the file, the file must be named "WebsiteEclipseBridge.war")  
    * build Website:  
       Right-click on project Website -> Export.. -> Web/WAR file  
       (choose some temporary destination for the file, the file must be named "Website.war")  
* Deploy the packages:   
    scp both files to the tomcat webapps folder: (overwriting the old ones)
    monteverdi.informatik.uni-freiburg.de:/var/lib/tomcat-7-ultimate/webapps

Troubleshooting:
view /var/log/tomcat-7-ultimate/catalina.out
