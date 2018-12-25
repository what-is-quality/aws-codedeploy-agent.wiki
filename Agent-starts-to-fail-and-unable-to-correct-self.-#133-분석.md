# 분석 과정
[#133 문제 재현 방법](https://github.com/what-is-quality/aws-codedeploy-agent/wiki/%23133-%EB%AC%B8%EC%A0%9C-%EC%9E%AC%ED%98%84-%EB%B0%A9%EB%B2%95)
## 원인 추정
> booting child: error during start or run: NoMethodError - undefined method `underscore' for Seahorse::Util:Module - /opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:51:in `command'
* 로그를 보면 `Seahorse::Util::Module 의 underscore` 를 호출했지만 underscore 라는 메서드가 없어서 에러가 나는 상황이다.
* Seahorse::Util::Module 의 최신버전에서는 underscore 메서드가 없다. (버전 몇부터 빠졌는지는 아직 확인 못함)
## 조사 내용
[#133 문제 분석 내용](https://github.com/what-is-quality/aws-codedeploy-agent/wiki/%23133-%EB%AC%B8%EC%A0%9C-%EB%B6%84%EC%84%9D-%EB%82%B4%EC%9A%A9)

## 해결 방법
> /opt/codedeploy-agent/vendor/gems 에 보면 codedeploy-agent에서 필요한 gem 들이 있는 것으로 보인다. 에이전트 실행 시 이 경로에 있는 gem 들을 로드하도록 수정하면 될 것 같다.
### 시도 내용
* root 계정으로 전환 후 `/opt/codedeploy-agent` 에서 `bundle install` 을 실행함.(bundler 가 설치되어 있지 않아 bundler로 설치함)
* `/opt/codedeploy-agent/lib/codedeploy-agent.rb` 의 24번쨰 라인에 다음과 같은 코드를 추가함
```
require 'bundler/setup'
Bundle.setup
```
* 문제없이 실행되는 것을 확인하였다. 하지만 기존 다른 PR 과 같이 사이드 이펙트는 없는지, 어떤 식의 PR을 만들어야할지 고민이 필요하다
* 수동으로 bundle install 을 하지 않고 vender 경로 하위에 있는 gem 을 로드하도록 하는 방식으로 만들어야할 것 같다.


## 의문점
* codedeploy-agent 는 gem 이 아닌데, 왜 gemspec 이 있을까?
  * https://www.rubydoc.info/gems/aws-codedeploy-agent/0.1.0#Install_and_Run
  * https://rubygems.org/gems/aws-codedeploy-agent/versions/0.1.0
  * 지민님임 찾아준 링크를 보니 gem으로 설치 후 agent를 실행하는 방법이 존재하는 것 같다
