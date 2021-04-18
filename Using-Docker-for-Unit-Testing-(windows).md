1. Install docker for windows https://docs.docker.com/docker-for-windows/install/ using the WSL2 method is recommended
1. Have the code for ExpressLRS checked out in a directory on windows (e.g. `c:\ExpressLRS`)
1. In the git checkout directory, execute
   ```docker run -it -v /ExpressLRS:/data shaguarger/platformio /bin/bash```
   using a linux shell
1. Now you are in the linux container with platformio and ExpressLRS mounted under `/data`
1. install the platformio native toolchain `pio platform install native`
1. `cd /data/src`
1. `pio test -e native` to run the unit tests

Now you can leave the container running and edit the code in platformio ide as before and run the tests in the container.

