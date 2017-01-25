Installing a Zeidon application on Ubuntu Linux - some things to be aware of:
-Server Ubuntu 16.x
-install tomcat (using apt-get)
-the directories will be 
4096 Dec 22  2015 common
  12 Jun 19  2015 conf -> /etc/tomcat7
  17 Jun 19  2015 logs -> ../../log/tomcat7
4096 Dec 22  2015 server
4096 Dec 22  2015 shared
4096 Jan  6 15:46 webapps
  19 Jun 19  2015 work -> ../../cache/tomcat7

-put zeidon.ini in the conf directory (note case will matter)
-alter conf/catalina.properties and append ${catalina.base}/conf  to  shared.loader= 
(ie. shared.loader=${catalina.base}/conf )
-put the .war file in webapps
- if your app is named MyApp and the first screen is StartUp, there will be a directory created called webapps/MyApp
- the url will be http://<server>:8080/MyApp/StartUp.jsp
- Also note if you are connecting to MS SQL server the sqljdbc4.jar file is not installed by default. 

