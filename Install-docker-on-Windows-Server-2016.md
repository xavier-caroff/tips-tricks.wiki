Using PowerShell:
```
Install-WindowsFeature -Name Containers
Restart-Computer -Force
Install-Module -Name DockerMsftProvider -Repository PSGallery -Force
Install-Package -Name docker -ProviderName DockerMsftProvider -Force -RequiredVersion 19.03
Start-Service docker
```

Copied from https://blog.sixeyed.com/getting-started-with-docker-on-windows-server-2019/