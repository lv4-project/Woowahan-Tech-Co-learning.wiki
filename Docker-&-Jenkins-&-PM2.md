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


---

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

---

# Jenkins

### 1. EC2 login

### 2. Install docker

### 3. Run image
```docker
  docker run -p 8000:8080 -v [HOST_DIRECTORY]:[CONTAINER_DIREcTORY] masloz/jenkins-npm
```
- 아래와 같은 문구와 함께 나오는 `password`를 복사
```
*************************************************************
*************************************************************

Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

43acaaaab07f4e809728d353feaf412f

This may also be found at: /var/jenkins_home/secrets/initialAdminPassword

*************************************************************
*************************************************************
```

### 4. Install Jenkins
- EC2주소의 8000 port로 접속 (ex. 13.125.247.36:8000)
- 위에서 복사한 `password`를 입력 후, plugin 설치 및 정보 기입


🐳's TIP) Jenkins 계정 생성을 skip했는데, ID, password를 요구한다?
- 미리 설정된 ID : admin / password : 위에서 발급받은 `password`

### 5. New Project
- 지금 당장 기억은 안나지만 아마 New Item 클릭 후, 프로젝트 정보 입력
- `Source Code Management` - `Git` 항목에 `Repositories`, `branches to build` 입력
- 하단에 있는 `Build` 항목에서 `Execute shell` 클릭 후, 원하는 script 작성
```bash
  # ex) Tecolearning proj.은 최상단에 deploy.sh로 script를 관리하므로, 실행만 시켜주면 된다.
  sh deploy.sh
```

### 6. Slack 연동
- `Slack Notification` plugin 설치
- Slack에서 App 권한 받기
- 위 권한을 기반으로 Credential 추가
- `Jenkins 관리` -> `시스템 설정` -> `Slack`에 항목 기입 (workspace, credential 등)
