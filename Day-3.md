
1)ssh-keygen
2) Enter a Name for the SSH KEY and skip the password
3)3) ssh i sshkey1 ip172-18-0-16-d1ibsac69q1000ctomcg@direct.labs.play-with-docker.com

*GIT Definition:
Git is a free and open-source distributed version control system used for tracking changes in source code during soft-ware development. It allows developers to collaborate on projects, manage different versions of their code, and easily revert to previous states. Git is the most popular version control system and is considered the standard for software development.

Download git

cmd commands
1) mkdir gitdemo
2) cd gitdemo
3) touch index.html app.css
4) git init
5) git add index.html or git add .
6) git commit -m 'Adding html and css'
7) rm index.html, touch app.js ans ls
8) git add .
9) git commit -m 'delete and update'
10) git log
11) git checkout "hash"
12) git branch

git config --list  git config --global user.name "My github username"

git config --global user.email "My github Email"


*******************
*)swarm
docker container run -d-name nginx-1 -p 80:80 nginx

docker container 1s

docker swarm init --advertise-addr=192.168.0.13

docker swarm join-token

SWMTKN-1-621hdy7u66x81s8nnvq45ce7hv665sdntyr5mhv6apsw7t

b2tt-626ezmw641rg04hr67cgoqjk0

192.168.0.13:2377

ssh-keygen