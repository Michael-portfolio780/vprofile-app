FROM mysql:8.0.33
LABEL "Project"="Vprofile"
<<<<<<< HEAD
LABEL "Author"="michael"
=======
LABEL "Author"="Imran"
>>>>>>> 006066eeb416eb9369f07da19f527cbdb94ff72b

ENV MYSQL_ROOT_PASSWORD="vprodbpass"
ENV MYSQL_DATABASE="accounts"


ADD db_backup.sql docker-entrypoint-initdb.d/db_backup.sql
