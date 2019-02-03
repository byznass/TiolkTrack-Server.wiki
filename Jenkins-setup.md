# Setup Jenkins server

### INSTALL (once)
1. create a new VM and install docker
2. create a storage bucket
3. `wget https://raw.githubusercontent.com/byznass/TiolkTrack/master/scripts/jenkinsInstallation.sh`
4. add proper values to variables from the script
5. `./jenkinsInstallation.sh`
6. `sudo docker logs jenkinsci-byznass` and look for password

### RESTORE (once)
1. create a new VM and install docker
2. `wget https://raw.githubusercontent.com/byznass/TiolkTrack/master/scripts/jenkinsInstallation.sh`
3. add proper values to variables from the script
4. `./jenkinsInstallation.sh`
5. `sudo docker logs jenkinsci-byznass` and look for password

### RUN (every time)
`sudo docker run -d --name jenkinsci-byznass -u root -p 8080:8080 -p 50000:50000 -v {jenkinsDataFolder}/data:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkinsci/byznass`

`sudo docker container start jenkinsci-byznass`