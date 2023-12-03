# Setting up the environment:
## In Linux:
1. Downloading what you need
   1. Download the [ps3toolchain](http://github.com/ps3dev/ps3toolchain) repository via git `git clone http://github.com/ps3dev/ps3toolchain` or by clicking `Code` then `Download as ZIP` then extract it where you want it.
   2. Do the same thing for the [ps3libraries](http://github.com/ps3dev/ps3libraries) repository.
   3. Do the same thing for the [PSL1GHT](https://github.com/ps3dev/PSL1GHT/tree/master) repository.
   4. Download and install Nvidia's [Cg Toolkit](http://developer.nvidia.com/object/cg_toolkit.html), download instructions on the download page.
   5. You will need the following libraries `autoconf, automake, bison, flex, gcc, libelf, make, makeinfo, ncurses, patch, python, subversion, wget, zlib, libtool, python, bzip2, gmp, pkg-config, g++, libssl-dev, clang`.

      For Debian based distros:
      ```bash 
      sudo apt-get install autoconf automake bison bzip2 clang flex g++ gcc libelf-dev libgmp3-dev libncurses5-dev libssl-dev libtool libtool-bin make patch pkg-config python python-dev subversion texinfo wget zlib1g-dev
       ```

      For RedHat distros:
      ```bash 
       sudo dnf install bison bzip2 elfutils-libelf-devel flex gcc gmp-devel libtool make ncurses-devel openssl-devel path pkg-config python python3-devel texinfo wget zlib-devel
       ```

2. Compiling the repositories
   1. For the compilation of the [ps3toolchain](http://github.com/ps3dev/ps3toolchain) first add the following variables to your bash config:
      ```bash 
      export PS3DEV=/usr/local/ps3dev

      export PSL1GHT=$PS3DEV

      export PATH=$PATH:$PS3DEV/bin

      export PATH=$PATH:$PS3DEV/ppu/bin

      export PATH=$PATH:$PS3DEV/spu/bin
       ```