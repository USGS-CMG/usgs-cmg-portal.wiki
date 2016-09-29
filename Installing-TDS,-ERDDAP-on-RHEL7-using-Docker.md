On fresh Red Hat Enterprise Linux 7 VM

Followed instructions here to install Docker Service:
https://docs.docker.com/engine/installation/linux/rhel/
and here
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-centos-7
```
$ sudo tee /etc/yum.repos.d/docker.repo <<-EOF
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

$sudo yum install docker-engine
$sudo service docker start
$sudo systemctl enable docker  #enable on reboot
```