Readme에서 CodeDeploy Agent를 로컬에서 매뉴얼 테스팅하기 위해 실행하려면 이렇게 하라고 한다: `bin/codedeploy-agent start`

이를 실행했을 때 무슨 일이 일어나는지 알아보자.

실행하면 내 로컬에서는 이런 메시지가 나타나기에, 정확히 무슨 일이 일어나는지는 알 수 없는 상태다.
```
error: The config file /opt/codedeploy-agent/conf/codedeployagent.yml does not exist or is not readable
```

---

`bin/codedeploy-agent`
- 실행 가능한 루비 버전을 찾아서 그걸로 `../lib/codedeploy-agent.rb`를 실행시키면서 argv를 넘겨준다.

`lib/codedeploy-agent.rb`
- `$:.unshift`라는 생소한 문법이 있어서 [검색](https://stackoverflow.com/questions/5155995/what-is-unshift-file-dirname-file-doing)해봤다. 
  - `$:`는 `$LOAD_PATH`의 alias고, `unshift`를 하면 $LOAD_PATH array의 맨 앞에 값을 넣는다. (prepend)
  - > The reason it's there (and at the top) is so that all those requires needn't worry about the path.
- `gli`라는 gem을 사용한다. http://davetron5000.github.io/gli/
  - `git`처럼, command 를 받을 수 있는 CLI app을 만드는 도구라고 한다.
- `gli`를 이용하여 여러가지 configuration을 설정한 다음, `start` command는 아래와 같이 실행된다.

실행되기 전에 이렇게 config가 load되고, `InstanceAgent::Runner::Master.start`를 호출한다.
```ruby
pre do |global,command,options,args|
  InstanceAgent::Config.config.keys.each do |config_key|
    InstanceAgent::Config.config(config_key => global[config_key]) if global[config_key].present?
  end

  InstanceAgent::Platform.util = InstanceAgent::LinuxUtil

  InstanceAgent::Config.load_config
  true
end
```
```ruby
desc 'start the AWS CodeDeploy agent'
command :start do |c|
  c.action do |global_options,options,args|
    InstanceAgent::Runner::Master.start
  end
end
```

`InstanceAgent::Runner::Master < ProcessManager::Daemon::Master`
- 들어가봤는데 `start` 메서드가 없다. 상속받은듯.

`ProcessManager::Daemon::Master`
- instantiate해서 다시 start로 넘긴다. 새 프로세스로 fork해서.
```ruby
def self.start
  pid = fork do
    new.start
  end
  Process.detach pid
end
```
- 아래쪽 loop는 kill signal을 받아서 child를 죽이는 일만 한다. ~(뭔가 OS 수업 다시 듣는 느낌)~
- 그렇다면 무언가가 "시작"되는 부분은 위의 네 개 메서드 중 무언가라는 뜻인데.. 메서드명만으로는 유추하기 어렵다.
```ruby
def start
  @kill_signal_received=0;
  handle_pid_file
  validate_ssl_config
  trap_signals

  spawn_children
  puts "Started #{description} with #{ProcessManager::Config.config[:children]} children"
  ProcessManager::Log.info("Started #{description} with #{ProcessManager::Config.config[:children]} children")

  loop do
    # master does nothing apart from replacing dead children
    # and forwarding signals
    # To do that, it observes a kill_sig_received flag in every loop iteration
    if @kill_signal_received != 0
      ProcessManager::Log.info "#{description}: Received #{@kill_signal_received} - stopping children and shutting down"
      kill_children(@kill_signal_received)
      @kill_signal_received=0
      cleanup_and_exit
    end
    sleep 1
  end
end
```
- `handle_pid_file`은 lock을 얻어오는 메서드.
- `validate_ssl_config`는 비어있다. 오버라이드하라고.
- `trap_signals`는 kill signal 캐치하는 것이다.
- 따라서 `spawn_children`이 범인이다.
```ruby
def spawn_children
  ProcessManager::Config.config[:children].times do |i|
    spawn_child(i)
    sleep ProcessManager::Config.config[:wait_between_spawning_children].to_i
  end
end

# spawn a new child and pass down out PID so that it can check if we are alive
def spawn_child(index)
  master_pid = $$ # need to store in order to pass down to child
  child_pid = fork do
    @file_lock.close
    child_class.new(index, master_pid).start
  end
  children[index] = child_pid
  ProcessManager::Log.info "#{description}: Spawned child #{index + 1}/#{ProcessManager::Config.config[:children]}"
end
```
- 이건 결국 다시 `child_class`를 instantiate 시켜서 `start`를 한다.
- 이 `child_class`는 다시 `ProcessManager::Daemon::Master`에서 정의되는데, `::InstanceAgent::Runner::Child`를 뜻한다.

`InstanceAgent::Runner::Child < ProcessManager::Daemon::Child`
- Master와 동일한 로직으로, start는 `ProcessManager::Damon::Child`에 정의되어 있다.
- 그리고 그 start를 파고들어가면 다시 `InstanceAgent::Runner::Child`에 정의된 `run`을 부른다.
```ruby
def run
  with_error_handling do
    runner.run
  end
end
```
- 그럼 이 `runner`는 뭔가?
- `ProcessManager::Damon::Child.start`에서 run 하기 전에 `prepare_run`를 호출한다.
```ruby
def prepare_run
  @plugins ||= load_plugins(ProcessManager::Config.config[:plugins] || ["codedeploy"])
  validate_index
  with_error_handling do
    @runner = @plugins[index].runner
    ProcessManager.set_program_name(description)
  end
end
```
- runner는 attr_accessor로 선언되어있기 때문에 우리가 알고싶은 `runner == @runner`다.
- 그런데 `@plugins[index].runner`가 뭔지 알기 어렵다. 

확실하게 어떻게 연결되는지는 모르겠지만, `runner`로 코드 검색해보니 `/lib/instance_agent/agent/base.rb`가 있다.
```ruby
def self.runner
  instance = self.new
  instance.validate if instance.respond_to?('validate')
  instance
end
```

그리고 여기서 드디어 대망의 `run`을 만났는데, 이것도 결국 하는 일은 `perform`이었다.
```ruby
def run
  start_time = Time.now

  begin
    perform
    @error_count = 0
...
```

여기서 막혔다. `perform`이라는 메서드가 정의된 모듈이 있긴 한데 이 perform이 저 perform인지 확실치 않다.

결국 `run`이 뭘 하는지 실체를 확인하지는 못했다. 더 알아봐야 할듯.