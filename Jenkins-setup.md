
### BUILD
    1. cd /home/byznass_group/byznass/TiolkTrack/jenkinsci-byznass
    2. git clone https://byznass_dev@bitbucket.org/qilz7rrshf4zbuhu5nhs/jenkinsci-byznass.git
    3. sudo docker build -t jenkinsci/byznass -f Dockerfile .
### RUN
    1. sudo docker run -d --rm -u root -p 8080:8080 -p 50000:50000 -v /home/byznass_group/byznass/TiolkTrack/jenkinsci-byznass/data:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkinsci/byznass