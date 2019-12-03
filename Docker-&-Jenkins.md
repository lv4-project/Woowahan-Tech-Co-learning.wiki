#### Official Jenkins Docker image 사용 guide
https://github.com/jenkinsci/docker/blob/master/README.md

#### Jenkins에 다른 package를 설치할 때

```shell
#Dockerfile - docker, docker-compose based on jenkins image
## docker jenkins image 만들기
vi Dockerfile

FROM jenkins/jenkins:lts
USER root
RUN apt-get update
RUN apt-get -y install curl
RUN curl -sL https://deb.nodesource.com/setup_12.x | bash -
RUN apt install nodejs
RUN apt-get update
FROM jenkins

docker build -t [tag] .
# 현재 폴더에 있는 DockerFile을 이름을 tag로 하는 image를 생성한다.
```

#### docker build 시 

```
debconf: delaying package configuration, since apt-utils is not installed
```

## docker 실행 방법

```shell
docker run -i -t --name [container name] [image name | id]
docker run -p 8080:8080 -p 50000:50000 [docker image]
```

출처: https://smjeon.dev/web/deploy-with-jenkins-4/