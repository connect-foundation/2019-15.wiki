## Travis CI&CD 구현 방법

catch-my-mind 프로젝트의 CI/CD 구현 방법입니다.

![image](https://user-images.githubusercontent.com/42175543/68568230-612e7580-049e-11ea-98c5-63647750120c.png)

수정 일자 : 2019-11-11    
dev front ip : 101.101.163.9  
dev back ip : 106.10.44.74  
dev db ip : 106.10.32.21  

모든 서버 user는 `developer`로 접속 가능

이를 수행하는 .travis.yml 파일 코드 URL입니다.  https://github.com/connect-foundation/2019-15/blob/develop/.travis.yml

### TEST
```yml
 - stage: "TEST"
      name: "FRONT TEST"
      before_install:
        - cd ./front
      install:
        - npm install
      script:
        - |
          if [ $TRAVIS_BRANCH == "master" ]; then
            npm run test:prod
          else
            npm run test:dev
          fi
```
`./front`로 이동하여 `npm install`을 수행합니다.  
branch를 확인하여 그에 따라 npm test를 진행합니다.  
이와 똑같이 `back`에서도 진행합니다.  

### DEPLOY
```yml
- stage: "DEV DEPLOY"
      name: "DEPLOY FRONT"
      if: type = push AND branch = develop
      before_install:
        - sudo apt-get install sshpass
      before_script:
        - echo "$DOCKER_PASSWORD" | docker login -u "${DOCKER_USERNAME}" --password-stdin
      script:
        - docker build -f ./front/Dockerfile.dev -t "$DOCKER_USERNAME"/"$DOCKER_FRONT_DEV_REPO":latest ./front
        - docker push "$DOCKER_USERNAME"/"$DOCKER_FRONT_DEV_REPO":latest
        - sshpass -p "$DEVELOPER_PASSWORD" ssh -o StrictHostKeyChecking=no developer@"$DEV_FRONT_IP" "/home/execute.sh" 
```

deploy같은 경우에는 ```push```일 때만 수행되어야 하기 때문에 if문을 추가하여 줍니다.  
docker hub에 로그인합니다.  
해당 이미지를 build하여 docker hub에 업로드합니다.  
sshpass를 통해 물리적인 서버에 접속하여 해당 서버에 있는 쉘 스크립트인`/home/execute.sh`를 실행합니다.  

#### execute.sh
```shell
#!/bin/sh

docker pull minyoung403/catch-my-mind-front
docker stop catch-my-mind-front
docker rm catch-my-mind-front
docker run --name=catch-my-mind-front  -d -p 80:80 minyoung403/catch-my-mind-front
```

execute.sh는 새로운 이미지를 받아와 실행중인 컨테이너를 종료한 후, 새로운 컨테이너를 실행합니다.  

### Travis environments

Travis접속하여 `connect-foundation/2019-15` repo에 접속하여도 확인 가능합니다  

- BACK_IP ???
- FRONT_IP ???

- DEV_BACK_IP 101.101.163.9
- DEV_FRONT_IP 106.10.44.74

- DOCKER_FRONT_DEV_REPO catch-my-mind-dev-front
- DOCKER_BACK_DEV_REPO catch-my-mind-dev-back

- DOCKER_FRONT_REPO catch-my-mind-front
- DOCKER_BACK_REPO catch-my-mind-back

- DOCKER_PASSWORD alsdud4347!
- DOCKER_USERNAME minyoung403

- DEVELOPER_PASSWORD qwer1234