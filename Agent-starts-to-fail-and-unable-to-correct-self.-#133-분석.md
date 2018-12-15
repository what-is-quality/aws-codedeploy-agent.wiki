# 분석 과정
## 문제 재현
* ec2 instance 에서 aws-sdk-core 를 설치
* sudo su 로 root 계정으로 전환 후 codedeplay-agent restart
* 상황이 재현되지 않아 gem list 를 확인했더니 root 계정 상태에서는 aws-sdk-core 가 설치되지 않은 것으로 나와 다시 설치
  * gem 은 계정 별로 관리되는 것 같다
* codedeplay-agent restart 를 다시 했더니 상황이 바로 재현되었음

