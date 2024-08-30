## 1. Host System Requirements
>
> **Host machine running a GNU/Linux OS preferably Ubuntu 18.04**
> 
> >Ensuring the git installed in your host machine
>    
>     sudo apt-get install git
>       
> **Create work directory** 
> >
> >      
>     mkdir calixto_workdir 
> >
>     cd calixto_workdir
>
> >      
> >      
> **Clone Linux Sources**
> >
>     git clone -b 6.1.1 https://github.com/eaglelinuxplatform/calixto-nxp-linux.git
> >       
> **Clone toolchain and compiler**
> >   
>     git clone https://github.com/eaglelinuxplatform/calixto-nxp-toolchain.git
>
## 2. Toolchain Settings
>
> **Setting up toolchain and compiler for the build**
>    
>     cd calixto-nxp-toolchain
> >
>     source compiler_settings
>    
## 3. Build Kernel
>
> **Select the Kernel configuration**
>    
>     cd ../calixto-nxp-linux
> >
>     make imx6ull_calixto_default_defconfig
>   
> **Initiate build process**
>    
>     make
> 
## 4. Build Outputs
> >
> >  Kernel Image and DTB files are available on respective locations.
>  
>   | File | Location | Description |
>   | :--- | :--- | :--- |
>   | zImage| `arch/arm/boot/` | Kernel image |
>   | imx6ull-calixto-versa256.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-VERSA-SOM, 256MB DDR3 |
>   | imx6ull-calixto-versa512.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-VERSA-SOM, 512MB DDR3 |
>   | imx6ull-calixto-versa1024.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-VERSA-SOM, 1024MB DDR3 |
>   | imx6ull-calixto-tiny256.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-TINY-SOM, 256MB DDR3 |
>   | imx6ull-calixto-tiny512.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-TINY-SOM, 512MB DDR3 |
>   | imx6ull-calixto-tiny1024.dtb | `arch/arm/boot/dts/` | dtb file for IMX6ULL-TINY-SOM, 1024MB DDR3 |
>  