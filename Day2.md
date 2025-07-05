1) In DevOps, Docker is a platform that utilizes containerization to package and deploy applications. It allows developers to bundle their ap-plication code, runtime, system tools, libraries, and dependencies into a single unit called a container. 


2) docker in commands;

[nodel] (local) root@192.168.0.68-

$ mkdir myapp

[nodel] (local) root@192.168.0.68~

$ ls

myapp

[nodel] (local) root@192168.0.68~

$ cd myapp

[nodel] (local) root@192.168.0.68~/myapp

$ touch Dockerfile

(FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"])


[nodel] (local) root@192.168.0.68 ~/myapp

$ docker build -t my-alpine-app

[+] Building 4.7s (6/6) FINISHED

[nodel] (local) root@192.168.0.68~/myapp

$ docker run my-alpine-app

Hello from Docker!

[nodel] (local) root@192.168.0.68~/myapp





********************

[nodel] (local) root@192.168.0.68-

$ mkdir myapp 66 cd myapp

[nodel] (local) root@192.168.0.68 -/myapp

$ touch Dockerfile
(FROM python:3
WORKDIR /app
COPY . /app
RUN pip install flask
CMD ["python", "app.py"])


[nodel] (local) root@192.168.0.68-/myapp

$ cat Dockerfile

PROM python:3

WORKDIR /app

COPY/app
RUN pip install flask

CMD ["python", "app.py"]

[nodel](local) ro168.668

$ touch app.py

[nodel] (local) root@192.168.0.68/myapp

$ ls

Dockerfile

app.py

[nodel] (local) root@192.168.0.68~/myapp

$ docker build -t flask-app
(from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, Web from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0"))
[+] Building 44.43 (9/9) FINISHED
nodel] (local) root@192.168.0.68~/myapp

$ docker run -p 5000:5000 flask-app

Serving Flask app 'app'

* Debug mode: off

WARNING: This is a development server. Do

Lead.

Running on all addresses (0.0.0.0)

Running on http://127.0.0.1:5000

Running on http://172.17.0.2:5000

Press CTRL+C to quit

172.18.0.1 172.18.0.1 [01/Jul/2025 06:58:36] "GET / HTTP/1.1" 200 [01/Jul/2025 06:58:36] "GET /favicon.ico HTTP/1.1" 404

C[nodel] (local) root@192.168.0.68~/myapp


