# Docker

### Docker 설치

- Docker 효능~

```bash
...
```

### Docker Image Pull

- Git의 pull 기능과 유사
- Container의 기반이 되는 image를 가져옴

```bash
docker pull [ID]/[IMAGE_NAME]:[TAG]
# ex) docker pull jenkins/jenkins:lts
# tag는 생략 가능 (생략 시 latest version으로 pull)
```

### Docker Image Build

- 가져온 image를 기반으로 container 생성
- 새로운 EC2에서 시작할 경우, 아래와 같이 vi로 `Dockerfile`을 작성하고 `nodejs`를 설치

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
USER jenkins

docker build -t [tag] .
# 현재 폴더에 있는 DockerFile을 이름을 tag로 하는 image를 생성한다.
```

#### Official Jenkins Docker image 사용 guide
https://github.com/jenkinsci/docker/blob/master/README.md

### Docker Image push

- Docker push 기능 역시 git의 push 기능과 유사
- 작업한 container의 상태를 commit&push를 통해 저장

```bash
# 원하는 이미지를 통해 container를 만들어 사용중인 상황...
  
# 현재 container commit -> image화
docker commit [CONTAINER_ID] [DOCKER_ID]/[WANTED_IMAGE_NAME]
# ex) docker commit 6c832he6 masloz/jenkins-with-npm

# 만들어진 image 확인
docker images
    
# 업로드할 repository의 계정으로 login
docker login
# id, password 입력
    
docker push [DOCKER_ID]/[WANTED_IMAGE_NAME]
```

```bash
docker run -p [$HOST_PORT_NUM:$CONTAINER_PORT_NUM] -v [host_dir_path:container_dir_path] [image_id or image_name]
# ex) docker run -p 8080:8080 -p 50000:50000 -v /home/ubuntu/mount-volume:/var/jenkins_home/workspace [IMAGE_REPOSITORY]
# -p port forwarding -> HOST_PORT:CONTAINER_PORT
# -v mount할 경로 -> HOST_DIRECTORY:CONTAINER_DIRECTORY
```
- **host_dir_path는 반드시 절대 경로로 해야 합니다!!**

  - 상대 경로로 넣으면 실행이 안 되거나, 실행 되더라도 permission 문제가 생길 수 있음

- 위에서 만든 `image`를 사용하기 때문에, `image repository`를 이미지 빌드 시 설정한 이름으로 사용해야 함

# PM2

- PM2는 특정한 경로에 변경을 감지하여, 원하는 동작을 수행

  - (우리의 경우)jenkins에서 빌드한 프로젝트를 PM2가 감지하고, 변경된 프로젝트(jar)를 실행

- [ZZinBros PM2글 참고](https://github.com/ZZinBros/miniprojects-2019/wiki/PM2%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%9C%EB%B2%84-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EA%B4%80%EB%A6%AC)

- Host server에 npm 설치 (PM2)
```bash
sudo apt-get update
sudo apt-get install nodejs

sudo npm install pm2 --global
```
  ```javascript
  // colearning.config.js

  module.exports = {
    apps: [{
      name: "colearning",
      cwd: ".",
      interpreter: "/usr/bin/java",
      interpreter_args: "-jar",
      script: "/home/ubuntu/[mount-volume]/colearning/build/libs/tecolearning-0.0.1-SNAPSHOT.jar",
      args: [],
      env: {
        PORT: 8080,
      },
      watch: ["/home/ubuntu/[mount-volume]/colearning/"], // 뒤에 '/'를 붙여 디렉토리임을 알려줘야 함
      restart_delay: 10000,
      max_restarts: 10,
      kill_retry_time: 10000,
      max_memory_restart: "2G",
    }]
  };
  ```

- 간단한 명령어
```bash
  pm2 list
  pm2 start [CONFIG_FILE] # ~~~.config.js
  pm2 stop [PM2_NAME]
  pm2 delete [PM2_NAME]
```
