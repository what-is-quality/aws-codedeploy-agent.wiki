### CodeDeployAgent란?
AWS 인스턴스를 AWS CodeDeploy 배포에서 사용할 수 있게 해주는 소프트웨어 패키지이다. 

### 설치 방법
#### 순서
* AWS 인스턴스 접속 후 [AWS CLI 설치](https://docs.aws.amazon.com/ko_kr/cli/latest/userguide/awscli-install-linux.html#awscli-install-linux-path)
  * ``pip install awscli --upgrade --user``
* aws configure 설정
  * ``sudo aws configure``
  * AWS Access Key, Secret Access Key, Default Region name, output format 설정
* 루비 설치
* AWS 설치파일 다운로드
  * ``wget https://aws-codedeploy-ap-northeast-2.s3.amazonaws.com/latest/install``
* codedeploy install 파일에 실행권한 추가
  * ``chmod +x ./install``
* codedeploy install 실행 
  * ``sudo ./install auto``
* codedeploy 실행 상태 확인
  * ``sudo service codedeploy-agent status``
#### 참고 링크
* [(블로그) AWS로 배포하기 시리즈 - 1. Code Deploy 사용하기 ](https://jojoldu.tistory.com/281) 

### CodeDeployAgent 설정 파일
#### 소개 
* codedeploy agent 설치가 완료되면, 에이전트 설정 파일이 자동으로 만들어진다. 
 * Amazon Linux, Ubuntu Server인 경우, /etc/codedeploy-agent/conf 폴더에 codedeployagent.yml 파일이 생긴다. 
 * Windows Server인 경우, C:\ProgramData\Amazon\CodeDeploy 폴더에 conf.yml 파일이 생긴다. 
* 로그 관리 방식, 에이전트에서 보관할 최대 애플리케이션 수 등을 지정할 수 있다.
#### 설치 참고 링크 
* https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/reference-agent-configuration.html