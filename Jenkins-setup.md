# Setup Jenkins server

### INSTALL (once)
1. create a new VM and install docker
2. create a storage bucket
3. `wget https://github.com/byznass/TiolkTrack/blob/master/scripts/jenkinsInstallation.sh`
4. add proper values to variables from the script
5. `./jenkinsInstallation.sh`
6. `sudo docker log jenkinsci/byznass` and look for password

### RUN (every time)
`sudo docker run -d --rm -u root -p 8080:8080 -p 50000:50000 -v /home/byznass_group/byznass/TiolkTrack/jenkinsci-byznass/data:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkinsci/byznass`