# Docker and Docker Compose Install on CentOS 8
## Docker Install (from [Official Site](https://docs.docker.com/engine/install/centos/))
 - Update & Upgrade OS
````dash
yum update && yum upgrade
````
 - Install Nano (Text Editor)
````dash
yum install -y yum-utils nano
````
 - Add Docker Respository
````dash
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
````
 - Install Docker
````dash
yum install -y docker-ce docker-ce-cli containerd.io
````
 - Starts Docker service and enable auto-run on system reboot
````dash
systemctl start docker && systemctl enable docker
````
 - Setup overlay2 storage driver
````dash
nano /etc/docker/daemon.json
````
Enter below info:
>	{ \
>	  "storage-driver": "overlay2" \
>	}
````dash
systemctl start docker
````
 - Check installed Docker Version
````dash
docker --version
````
## Docker Compose Install (from [Official Site](https://docs.docker.com/compose/install/))
 - Download Docker Compose files
````dash
curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
````
 - Grant execute access
````dash
chmod +x /usr/local/bin/docker-compose
````
 - Check installed Docker Compose Version
````dash
docker-compose --version
````