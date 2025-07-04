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

    open link:  https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey

    choose:  Basic Chocolatey Install

    cope one link like dis and past in administrator cmd : @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None - 
                                                           ExecutionPolicy Bypass -Command "iex ((New-Object 
                                                           System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))" && SET 
                                                           "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"



