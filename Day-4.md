* GitHub
GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration, version control, and project management. It supports features like pull requests, issues, and GitHub Actions for CI/CD.

* Docker
Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc.).

* Virtualization 
Virtualization is the process of creating virtual instances of computing resources, such as operating systems, servers, or storage, on a single physical hardware system using a hypervisor. 

* Container
A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making them faster and more resource-efficient.
Hypervisor

*A hypervisor (also called a Virtual Machine Monitor or VMM) is a software layer that enables the creation and management of virtual machines (VMS) by allocating physical resources to each VM.













***
1)make new file
2)file name
3).github/workflow/superlinter.yml


4)past the code;

name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov)
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}






5)past a code in file....; 

name: Super-Linter

on: push

permissions:
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: true



6)past a code in file....; 

past the code in........
name: Super-Linter

on: push

permissions:
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: true




7)create index html file:

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Welcome</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
  </html>


************************************
how to host file to appache 


1)change directory

  *cd /var/www/html
  
  *Add an index.html file in this directory

  *systemctl start apache2

  *ifconfig

  

  *systemctl stop appache2

  *service appace2 start

   *service appace2 status
 
   *ghyservice appace2 stop
  

/bit: contains essential command binaries.

/boot: Consists of the static boot loader, kernel executable, and files required to boot the Linux OS.

/dev: Contains device files to facilitate access to every hardware device attached to the system. 

/etc:Local system configuration files. Configuration files for installed applications may be saved here as well.

/home:Each user on the system has a sub directory here for storage.

/lib:Shared library files that  are required for system boot.

/mnt: Temporary mount point for regular file systems.

/opt:Optional files such as third-party tools can be saved here.

/root:The home directory for the root user.

/sbin: This directory contains executable used for system administration (binary system files).

/tmp: The operating system and many programs use this directory to store temporary files.This directory is generally cleared upon system boot and may be deleted at other times without any warning. 
