1) open link;
             https://kubernetes.io/releases/download/

2)  click on install Kubernetes; 
             https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/#install-kubectl-binary-on-windows-via-direct-download-or-curl

3) past commands in cmd;
             curl.exe -LO "https://dl.k8s.io/release/v1.33.0/bin/windows/amd64/kubectl.exe"
             curl.exe -LO "https://dl.k8s.io/v1.33.0/bin/windows/amd64/kubectl.exe.sha256"

4)open power shell administrator and past commands;
             CertUtil -hashfile kubectl.exe SHA256
             type kubectl.exe.sha256

              $(Get-FileHash -Algorithm SHA256 .\kubectl.exe).Hash -eq $(Get-Content .\kubectl.exe.sha256)


5)Download a chocolatey in cmd;

open link;  https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey

choose;  Basic Chocolatey Install

cope one link like dis and past in administrator cmd;@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
 


 **************

1)open docker hub in google and sing up
2)open ngrok in google and sing up


     
****************

1)open play with docker in Google
2)open  a new instance 
3)Enter cmds like this;
  
[node2] (local) root@192.168.0.62

$ docker pull hello-world

Using default tag: lates

latest: Pulling from library/hello-world

e6590344b1a5: Pull complete

Digest: sha256:940c619fbd418f9b2b1b63e25d8861f9cc1b46e3fc8b018ccfe8b78f19b8cc

Status: Downloaded newer image for hello-world:latest

docker.io/library/hello-world:latest

[node2] (local) root@192.168.0.62~

$ docker images

REPOSITORY

TAG

IMAGE ID

CREATED

SIZE

hello-world

latest

74cc54e27dc4

5 months ago

10.1kB

[node2] (local) root@192.168.0.62 ~

$ docker run hello-world

Hello from Docker!

This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:

1. The Docker client contacted the Docker daemon.

2. The Docker daemon pulled the "hello-world" image from the Docker Hub. (amd64)

3. The Docker daemon created a new container from that image which runs theexecutable that produces the output you are currently reading.

4. The Docker daemon streamed that output to the Docker client, which sent it to your terminal.

To try something more ambitious, you can run an Ubuntu container with:

docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:

https://hub.docker.com/

For more examples and ideas, visit: https://docs.docker.com/get-started/

[node2) (local) root@192.168.0.62 -

$ docker pull busybox:1.32.0

1.32.0: Pulling from library/busybox

ea97eb0eb3ec: Pull complete

Digest: sha256:bde48e17511736709090c2539fdf12d6ba64e88ec7a4301591227ce925f3c67b

Status: Downloaded never image for busybox:1.32.0

docker.io/library/busybox:1.32.0

[node2] (local) root@192.168.0.62

$ docker images

REPOSITORY TAG

hello-world

latest

IMAGE ID

74cc54e27dc4

CREATED

SIZE

busybox

1.32.0

219ee5171f80

5 months ago

10.1kB

[node2] (local) root@192.168.0.62 ~

4 years ago

1.23MB

$ docker run busybox:latest

Unable to find image 'busybox:latest' locally

latest: Pulling from library/busybox

90b9666d4aed: Pull complete

Digest: sha256:f85340bf132ae937d2c2a763b8335c9bab35d6e8293f70f606b9c6178d84f42b

Status: Downloaded never image for busybox:latest

(local) root@192.168.0.62->

docker images

REPOSITORY

TAG

IMAGE ID

CREATED

SIZE

hello-world

latest

74cc54e27dc4

5 months ago

10.1kB

busybox

latest

6d304108a38a

9 months ago

4.28MB

busybox

1.32.0

21905171580

4 years ago

1.23MB

(ned21 (local) root@192.168.0.62-

(node) (local) root@192.168.0.62

[node] (local) root@192.168.0.62

[node] (local) root@192.168.0.62-

docker pull elmsin/haneIN

Using default tag: latest

latest: Pulling from elesin/hances

33847568063: Pull complete

ba03c99d34ed: Pull complete

5f637ed06ela: Pull complete

acfd84713df3: Pull complete 75835d9b04b3: Pull complete

8514983ec064: Pull complete

ec742b42e20a: Pull complete

8764502f1c5f: Pull complete

Bacd213464: Pull complete

731089e158e: Pull complete

968b8c543625: Pull complete

bble68da18ad: Pull complete

007593678865: Pull complete

bed41378d323: Pull complete

6e133b68381f: Pull complete

df85b3ef0cb7: Pull complete

c5b9e4c57fbb: Pull complete

abeaad404871: Pull complete

c92d848280f9: Pull complete

Digest: sha256:b9398ea30103f3b8e4e1bbe9feb881d1eda5387ce3fd060467fd7858edf8ab24

Status: Downloaded never image for elesin/haxcms: latest

docker.io/elmsln/haxcms:latest

[node2] (local) root@192.168.0.62-

$ docker run -p 80:80 elnsin/haxce

updating permissions

AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'Serverllane' directive globally to suppress this message AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'Serverilame' directive globally to suppress this nassage

[Fri

Jul 04 07:50:40.523350 2025] [mpm_prefork:notice] [pid 1] AH00163: Apache/2.4.38 (Debian) PHP/7.4.21 configured resuming normal operations

07:50:40.523439 2025] [core:notice] [pid 1] AH00094: Command line: 'apache2-D FOREGROUND

[Fri Jul 04 172.16.0.1

[04/Jul/2025:07:52:23 +0000] "GET / HTTP/1.1" 302 6933 "-" "Mozilla/5.0 (Windows NT 10.0, Win64; x64) AppleWebKit/537.36 (10ML, like Gecko) Chrome/109.0.0.0 Safari/537.

36 172.18.0.1 [04/Jul/2025:07:52:23 +0000] "GET /install.php HTTP/1.1" 200 3549"-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHDL, like Gecko) Chrome/109.0.0.0

Safari/537.36"

DEV

C++

Σ

**********************************

1)docker network create --driver overlay vote ev72g@dinyhl

2)docker network 1s

3)docker node 1s

4)docker service ls

5)docker service ps voteapp 

6)docker run --net host -ti ...............                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   

7)docker run --name superok  -d jpetazz0/...........



cat <<EOF > ngrok.yml
authtoken: (2zOhFR8laHQQzaaxP3go8PNQH77_4t1uaMbudh3teYd2cZvNS)
tunnels:
  myapp:
    proto: http
    addr: 192.168.0.63
EOF





Day 4 After creating Swarm:

docker network create --driver overlay vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 



docker run --name supergrok -d jpetazzo/supergrok 


docker logs supergrok



docker service create --name redis --network vote redis 

docker service ls
docker network create --driver overlay vote

docker network 1s

docker node 1s

docker service create--network vote --name voteapp replicas 6 -p 8080:80 docker/example-voting-app-vote

docker service 1s

docker service ps voteapp


