
# Host System Requirements
Host machine running a GNU/Linux OS preferably Ubuntu 20.04.4 LTS

> Please ensure you have git installed in your host machine

    $ sudo apt-get install git

> Clone the nxp-linux 
   
    $ cd /home/{USER}/                                    #USER -- User name of the Host machine

    $ mkdir calixto_nxp_workdir

    $ cd calixto_nxp_workdir

    $ git clone https://github.com/eaglelinuxplatform/calixto-nxp-linux.git

    $ cd calixto-nxp-linux

> Clone the nxp-toolchain 

    $ cd ../

    $ git clone https://github.com/eaglelinuxplatform/calixto-nxp-toolchain.git

    $ cd calixto-nxp-toolchain

> Source the Cross compiler settings from the calixto-nxp-toolchain directory.

    $ source compiler_settings

