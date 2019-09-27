Using PowerShell:
```
Install-WindowsFeature -Name Containers
Restart-Computer -Force
Install-Module -Name DockerMsftProvider -Repository PSGallery -Force
Install-Package -Name docker -ProviderName DockerMsftProvider -Force -RequiredVersion 19.03
Start-Service docker
```

To get the latest version number of the docker engine, go to https://docs.docker.com/engine/release-notes/

Copied from https://blog.sixeyed.com/getting-started-with-docker-on-windows-server-2019/