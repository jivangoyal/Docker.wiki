https://training.play-with-docker.com/windows-containers-setup/
https://docs.docker.com/install/windows/docker-ee/
Install Docker Engine - Enterprise
To install the Docker Engine - Enterprise on your hosts, Docker provides a OneGet PowerShell Module.

1. Open an elevated PowerShell command prompt, and type the following commands.

` Install-Module DockerMsftProvider -Force`

` Install-Package Docker -ProviderName DockerMsftProvider -Force`

2. Check if a reboot is required, and if yes, restart your instance:

(Install-WindowsFeature Containers).RestartNeeded
If the output of this command is Yes, then restart the server with:

`Restart-Computer`

3. Test your Docker Engine - Enterprise installation by running the hello-world container.

Windows Server 2019

`docker run hello-world:nanoserver`

Windows Server 2016

`docker run hello-world:nanoserver-sac2016`

The container starts, prints the hello message, and then exits.

Unable to find image 'hello-world:nanoserver' locally
nanoserver: Pulling from library/hello-world
bce2fbc256ea: Pull complete
3ac17e2e6106: Pull complete
8cac44e17f16: Pull complete
5e160e4d8db3: Pull complete
Digest: sha256:25eac12ba40f7591969085ab3fb9772e8a4307553c14ea72d0e6f98b2c8ced9d
Status: Downloaded newer image for hello-world:nanoserver

Hello from Docker!
This message shows that your installation appears to be working correctly.
