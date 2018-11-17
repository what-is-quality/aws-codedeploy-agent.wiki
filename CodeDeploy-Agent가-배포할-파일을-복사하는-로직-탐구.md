##### 1. CodeDeploy에서 배포를 하면, CodeployAgent의 Install command가 실행된다.
_앞단에 다른 함수들도 호출하지만, 일단 여기서부터 분석을 시작한다_
###### command_executor.rb
```ruby

        command "Install" do |cmd, deployment_spec|
          # cmd.deployment_execution_id (ex. CodeDeploy/ap-northeast-2/Prod/arn:aws:sds:ap-northeast-2:663420822149:deployment/d-8ESX830XU)
          log(:debug, "Executing Install command for execution #{cmd.deployment_execution_id}")

          if !File.directory?(deployment_instructions_dir)
            FileUtils.mkdir_p(deployment_instructions_dir)
            log(:debug, "Instructions directory created at #{deployment_instructions_dir}")
          end

          installer = InstanceAgent::Plugins::CodeDeployPlugin::Installer.new(:deployment_instructions_dir => deployment_instructions_dir,
          :deployment_archive_dir => archive_root_dir(deployment_spec),
          :file_exists_behavior => deployment_spec.file_exists_behavior)

          # deployment_spec.revision 
          # (ex. {"Bucket"=>"angel-salvia", "BundleType"=>"zip", "ETag"=>nil, "Key"=>"test-app-with-symlik.zip", "Version"=>nil} )
          # deployment_spec.deployment_group_id (배포 그룹 아이디) (ex. 0fdac339-53b0-43d4-809a-26851ab1531f)
          # deployment_spec.deployment_id (배포 인스턴스 아이디) (ex. d-JJO3DV3XU)
          log(:debug, "Installing revision #{deployment_spec.revision} in "+
          "instance group #{deployment_spec.deployment_group_id}")
          installer.install(deployment_spec.deployment_group_id, default_app_spec(deployment_spec))

          update_last_successful_install(deployment_spec)
          nil
        end

```

installer.install 함수 안에서 CommandCopy 함수의 execute를 실행한다.
이 함수가 호출될 때, 배포할 파일들을 지정한 경로로 복사한다. 