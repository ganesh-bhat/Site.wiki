# Installation
## Docker installation of jenkins
ensure docker is installed before hand.

Basic command to run docker, this will run it win interactive console
```
docker run -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts
```

run docker with mapped drive

```
docker run \
  --rm \
  -d \
  -p 8080:8080 \
  -p 50000:50000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /Users/<username>/jenkins:/var/jenkins_home \
  jenkins/jenkins:lts
``` 

# Reference
[Jenkins docker docs](https://hub.docker.com/_/jenkins/)