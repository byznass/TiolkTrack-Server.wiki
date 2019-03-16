* Configure backup
  1. `wget https://raw.githubusercontent.com/byznass/TiolkTrack/master/scripts/sonarqubeBackup.sh`
  2. edit the script by adding values to variables
  3. `chmod +x sonarqubeBackup.sh`
  3. `sudo cp sonarqubeBackup.sh /etc/cron.daily/sonarqubeBackup`

* SonarQube configuration
    1. Generate a token for admin and add credentials to Jenkins (this will be used as sonar.login in gradle)
    2. Install github plugin:
        1. `docker exec -it <container_id> bash`
        2. `cd /opt/sonarqube/extensions/plugins`
        1. `sudo wget http://central.maven.org/maven2/org/sonarsource/github/sonar-github-plugin/1.4.2.1027/sonar-github-plugin-1.4.2.1027.jar`  
        2. `sudo chown 999:docker sonar-github-plugin-1.4.2.1027.jar`