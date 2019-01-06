# 분석 과정
[#133 문제 재현 방법](https://github.com/what-is-quality/aws-codedeploy-agent/wiki/%23133-%EB%AC%B8%EC%A0%9C-%EC%9E%AC%ED%98%84-%EB%B0%A9%EB%B2%95)
## 원인 추정
> booting child: error during start or run: NoMethodError - undefined method `underscore' for Seahorse::Util:Module - /opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:51:in `command'
* 로그를 보면 `Seahorse::Util::Module 의 underscore` 를 호출했지만 underscore 라는 메서드가 없어서 에러가 나는 상황이다.
* Seahorse::Util::Module 의 최신버전에서는 underscore 메서드가 없다. (버전 몇부터 빠졌는지는 아직 확인 못함)
## 조사 내용
[#133 문제 분석 내용](https://github.com/what-is-quality/aws-codedeploy-agent/wiki/%23133-%EB%AC%B8%EC%A0%9C-%EB%B6%84%EC%84%9D-%EB%82%B4%EC%9A%A9)

## 해결 방법
[#133 문제 해결 방법](https://github.com/what-is-quality/aws-codedeploy-agent/wiki/%23133-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95)

## 의문점
* codedeploy-agent 는 gem 이 아닌데, 왜 gemspec 이 있을까?
  * https://www.rubydoc.info/gems/aws-codedeploy-agent/0.1.0#Install_and_Run
  * https://rubygems.org/gems/aws-codedeploy-agent/versions/0.1.0
  * 지민님임 찾아준 링크를 보니 gem으로 설치 후 agent를 실행하는 방법이 존재하는 것 같다
