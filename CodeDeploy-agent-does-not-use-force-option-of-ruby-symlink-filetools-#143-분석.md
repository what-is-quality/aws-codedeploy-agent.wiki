# 분석 과정
## 문제 재현
### 로컬에서 AWS CLI으로 배포하기 
```
aws deploy create-deployment 
--application-name what-is-quality-symbolic-test 
--deployment-config-name CodeDeployDefault.AllAtOnce 
--deployment-group-name what-is-quality-symbolic-test 
--description "배포 설명" 
--s3-location bucket=배포할파일버킷위치,bundleType=zip,eTag=배포파일eTag,key=배포파일명
```
[AWS CLI - Deploy Create Deployment](https://docs.aws.amazon.com/cli/latest/reference/deploy/create-deployment.html#create-deployment)
