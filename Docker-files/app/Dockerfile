FROM tomcat:10-jdk21
LABEL "Project"="Vprofile"
<<<<<<< HEAD
LABEL "Author"="michael"
=======
LABEL "Author"="Imran"
>>>>>>> 006066eeb416eb9369f07da19f527cbdb94ff72b

RUN rm -rf /usr/local/tomcat/webapps/*
COPY target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
CMD ["catalina.sh", "run"]
WORKDIR /usr/local/tomcat/
VOLUME /usr/local/tomcat/webapps
