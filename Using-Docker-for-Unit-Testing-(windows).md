1. Install WSL2
   1. Open PowerShell as administrator
   1. `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
   1. `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
   1. restart
   1. Download https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi and install it
   1. Again in powershell as administrator `wsl --set-default-version 2`
   1. Install Linux distribution following instructions from https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-6---install-your-linux-distribution-of-choice, choose `Ubuntu 20.04 LTS`

1. Visit https://docs.docker.com/docker-for-windows/wsl/
   1. You've done the prerequisites, so start at Download
   1. Follow the installation instructions on that page

1. Have the code for ExpressLRS checked out in a directory on windows (e.g. `c:\ExpressLRS`)
1. In the git checkout directory, execute
   ```docker run -it -v /ExpressLRS:/data shaguarger/platformio /bin/bash```
   using a linux shell
1. Now you are in the linux container with platformio and ExpressLRS mounted under `/data`
1. install the platformio native toolchain `pio platform install native`
1. `cd /data/src`
1. `pio test -e native` to run the unit tests

Now you can leave the container running and edit the code in platformio ide as before and run the tests in the container.

