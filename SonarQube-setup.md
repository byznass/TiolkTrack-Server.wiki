* Configure backup
  1. `wget https://raw.githubusercontent.com/byznass/TiolkTrack/master/scripts/sonarqubeBackup.sh`
  2. edit the script by adding values to variables
  3. `chmod +x sonarqubeBackup.sh`
  3. `sudo cp sonarqubeBackup.sh /etc/cron.daily/sonarqubeBackup`

* PostgreSQL installation (docker)
  1. `sudo docker run --name postgres-byznass -e POSTGRES_PASSWORD=POSTGRES_PASSWORD -p 5432:5432 -d postgres`
  2. Allow connections for docker interface (`ip a` command) by appending to `/var/lib/postgresql/data/pg_hba.conf` inside of container
     
     `host    sonar           sonar           172.17.0.1/16           trust`
  3. Need to create a database and user for SonarQube (named both as sonar)
     * Enter in postgres-byznass container  `sudo docker exec -it postgres-byznass bash`
     * Maybe will appear need for 'postgres' user `su postgres`
     * enter  `psql`
     * Create a database named `sonar`  ---- `create database sonar;`
     * Create user `sonar`  ---- `create user sonar with encrypted password 'sonar';`
     * Grant privileges on `sonar` database  `grant all privileges on database sonar to sonar;`

* SonarQube installation (docker)
  1. Make sure not to connect to `localhost` (not known reason yet!!!!) but use `internal ip` instead.
  2. `sudo docker run -d --name sonarqube-byznass \
    -p 9000:9000 \
    -e sonar.jdbc.username=sonar \
    -e sonar.jdbc.password={sonar_pass} \
    -e sonar.jdbc.url=jdbc:postgresql://{internal_ip}/sonar \
    -v {sonarQubeDataFolder}/TiolkTrack/sonarqube-byznass/conf:/opt/sonarqube/conf \
    -v {sonarQubeDataFolder}/TiolkTrack/sonarqube-byznass/data:/opt/sonarqube/data \
    -v {sonarQubeDataFolder}/TiolkTrack/sonarqube-byznass/logs:/opt/sonarqube/logs \
    -v {sonarQubeDataFolder}/TiolkTrack/sonarqube-byznass/extensions:/opt/sonarqube/extensions \
    sonarqube:6.7-community`
* SonarQube configuration
    1. Generate a token for admin and add credentials to Jenkins (this will be used as sonar.login in gradle)
    2. Install github plugin:  
        1. `sudo wget http://central.maven.org/maven2/org/sonarsource/github/sonar-github-plugin/1.4.2
.1027/sonar-github-plugin-1.4.2.1027.jar`  
        2. `sudo chown 999:docker sonar-github-plugin-1.4.2.1027.jar`