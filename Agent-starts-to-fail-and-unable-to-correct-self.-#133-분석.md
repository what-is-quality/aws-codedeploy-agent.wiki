# 분석 과정
## 문제 재현
* ec2 instance 에서 aws-sdk-core 를 설치
* sudo su 로 root 계정으로 전환 후 codedeplay-agent restart
* 상황이 재현되지 않아 gem list 를 확인했더니 root 계정 상태에서는 aws-sdk-core 가 설치되지 않은 것으로 나와 다시 설치
  * gem 은 계정 별로 관리되는 것 같다
* codedeplay-agent restart 를 다시 했더니 상황이 바로 재현되었음

```
2018-12-15 13:23:52 INFO  [codedeploy-agent(16477)]: master 16477: Spawned child 1/1
2018-12-15 13:23:52 INFO  [codedeploy-agent(16477)]: master 16477: Spawned child 1/1
2018-12-15 13:23:52 ERROR [codedeploy-agent(16481)]: booting child: error during start or run: NoMethodError - undefined method `underscore' for Seahorse::Util:Module - /opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:51:in `command'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:76:in `<class:CommandExecutor>'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:20:in `<module:CodeDeployPlugin>'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:18:in `<module:Plugins>'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:17:in `<module:InstanceAgent>'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:16:in `<top (required)>'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/register_plugin.rb:2:in `require_relative'
/opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/register_plugin.rb:2:in `<top (required)>'
/usr/share/ruby/vendor_ruby/2.0/rubygems/core_ext/kernel_require.rb:55:in `require'
/usr/share/ruby/vendor_ruby/2.0/rubygems/core_ext/kernel_require.rb:55:in `require'
/opt/codedeploy-agent/lib/instance_agent/runner/child.rb:17:in `block in load_plugins'
/opt/codedeploy-agent/lib/instance_agent/runner/child.rb:13:in `each'
/opt/codedeploy-agent/lib/instance_agent/runner/child.rb:13:in `load_plugins'
/opt/codedeploy-agent/lib/instance_agent/runner/child.rb:29:in `prepare_run'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/child.rb:64:in `block in prepare_run_with_error_handling'
/opt/codedeploy-agent/lib/instance_agent/runner/child.rb:78:in `with_error_handling'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/child.rb:63:in `prepare_run_with_error_handling'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/child.rb:20:in `start'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:206:in `block in spawn_child'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:204:in `fork'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:204:in `spawn_child'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:196:in `block in spawn_children'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:195:in `times'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:195:in `spawn_children'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:134:in `start'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:37:in `block in start'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:36:in `fork'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:36:in `start'
/opt/codedeploy-agent/vendor/gems/process_manager-0.0.13/lib/process_manager/master.rb:49:in `restart'
/opt/codedeploy-agent/bin/../lib/codedeploy-agent.rb:60:in `block (2 levels) in <main>'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/command_support.rb:126:in `call'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/command_support.rb:126:in `execute'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/app_support.rb:284:in `block in call_command'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/app_support.rb:297:in `call'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/app_support.rb:297:in `call_command'
/opt/codedeploy-agent/vendor/gems/gli-2.11.0/lib/gli/app_support.rb:79:in `run'
```

## 원인 추정
> booting child: error during start or run: NoMethodError - undefined method `underscore' for Seahorse::Util:Module - /opt/codedeploy-agent/lib/instance_agent/plugins/codedeploy/command_executor.rb:51:in `command'
* 로그를 보면 `Seahorse::Util::Module 의 underscore` 를 호출했지만 underscore 라는 메서드가 없어서 에러가 나는 상황이다.
* Seahorse::Util::Module 의 최신버전에서는 underscore 메서드가 없다. (버전 몇부터 빠졌는지는 아직 확인 못함)

## 조사 내용
### Rails 에서는 어떤 식으로 gem 을 로드하는지 분석
* https://anti-pattern.com/bundler-setup-vs-bundler-require 에 있는 내용과 같이 `Bundler.setup` 을 이용하여 로드하고 있었음
### require 를 할 때 특정 경로에 있는 gem을 로드할 수 있는지 검색
* https://medium.com/@aayushsharda/why-to-use-load-path-in-ruby-ce971bc1d864 에 있는 내용을 보면 $LOAD_PATH 라는 전역변수에 지정된 패스에서 읽어들이는 듯 했다.
* `/opt/codedeploay-agent/vendor/gems` 경로를 $LOAD_PATH에 추가해봤지만 제대로 읽어들이질 못했다.
* 그래서 정확하게 `/opt/codedeploy-agent/vendor/gems/aws-sdk-core-2.10.104/lib` 를 추가해보았더니 해당 경로의 gem 을 로드하였다
* recursive하게 특정 경로 하위의 gem들을 추가할 수 있는 방법을 찾아보았다.  https://stackoverflow.com/questions/2587128/what-is-the-quickest-way-to-recursively-add-directories-onto-the-load-path-in-r 의 내용대로 적용해보니 제대로 동작되는 것을 확인하였다.
### 기존 코드에서 load_path 를 추가하는 부분을 발견하게 됨
해당 내용에 대해 분석을 하다보니 다음과 같은 코드가 관련된 작업을 하기 위한 코드였음을 알게 되었음
$:는 $LOAD_PATH 를 의미하는 alias 이었고 거기에 lib를 추가하는 코드가 있었음.
하지만 위에 서술한대로 lib를 추가한다고해서 recursive하게 경로들을 추가해주는게 아니라 각각 gem의 경로안에 있는 lib들을 추가해줘야 한다
```
# Set the environment variables for ruby libs and vendor provided gems
# This is required so that the agent can run without requiring an init script
# if installed as a gem

agent_dir = "/opt/codedeploy-agent"
$:.unshift "#{agent_dir}/lib"
# Required for integration tests to run correctly
$:.unshift File.join(File.dirname(File.expand_path('..', __FILE__)), 'lib')
```
해당 코드 밑에 아래와 같은 코드를 추가해보았다. 
```
libs = File.expand_path("/opt/codedeploy-agent/vendor/gems/**/lib", __FILE__)
$:.unshift *Dir.glob(libs) 
```
irb에서 실행할 떄는 잘 적용이 되는 것처럼 보이는데 실코드에 넣으니 다음과 같은 에러가 난다.
`error: undefined method 'symbolize_keys' for #<Hash:0x00000001d06f50>`

원인은 lib/core.ext.rb 에서 Hash 클래스에 symbolize_keys를 정의해주는 부분이 있는데 이것이 제대로 호출이 안된 것 같다.
core_ext는 lib/instance_agent.rb에서 require해주고 있는데 여기 보면 
```
Gem.use_paths(nil, Gem.path << "/opt/codedeploy-agent/vendor")
```
라는 코드가 있다. GEM_PATH에 PATH를 추가해주는 것 같다. 근데 문제는 이 PATH는 LOAD_PATH와는 다르게 배열 순서의 영향을 받지 않는 것같다. GEM_PATH 보다는 LOAD_PATH 가 더 우선순위가 있는 것 같다. 아마 core_ext가 LOAD_PATH의 어딘가에서 이미 로드되고 그 이후 불려서 그런 것이 아닐까?

core_ext.rb로 vendor하위를 검색해보니 simple_pid라는 gem 에 core_ext가 또 있었다.

```
[root@ip-172-31-27-89 lib]# find ../vendor/ -name 'core_ext.rb'
../vendor/gems/simple_pid-0.2.1/lib/core_ext.rb
../vendor/gems/process_manager-0.0.13/lib/core_ext.rb
```

load_path에 추가할 때 lib를 최우선 순위, 그다음 vendor로 지정하면 해결될 것으로 보인다. 다만 simple-pid가 제대로 돌아갈 것인지에 대한 검토가 필요하다.(다만 이 부분은 문제가 있다면 원래도 그러할 것으로 추정됨)

검토해보니 simple_pid.rb 에 다음과 같이 경로를 명시적으로 지정해서 로드해주고 있었다. 그로 인해 문제는 없을 것으로 판단된다.
```
require File.dirname(__FILE__) + '/core_ext'
```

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
