### Background

Install a virtual reprap 3D printer running Marlin

http://linuxaleph.blogspot.com/2017/03/3d-printing-software-cura-slic3r.html


### Linux

### simreprap

1. Install dependencies

   ```bash
   sudo apt-get install libdevil-dev libtool-bin libtool libfontconfig1-dev clang libelf-dev freeglut3 freeglut3-dev gcc-avr avr-libc gcc make git libcairo2-dev

   ```
1. Clone repository

   ```bash
   git clone https://github.com/buserror/simreprap
   ```
1. Compile

   ```bash
   cd simreprap/shared/libc3 && make && cd ../libfreetype-gl && make && cd ../simavr && make
   cd simreprap
   sudo make clean all
   ```

1. Run

   ```bash
   cd /simreprap/obj-x86_64-linux-gnu
   ./reprap.elf
   ```

######### TODO ##########

We are having issues getting simreprap to run. Below is the error

![image](https://user-images.githubusercontent.com/12505463/39031391-d80a1af4-4435-11e8-9480-6195a59b195b.png)


### Pronterface

1. Install dependencies

   `python-wxgtk2.8` is required and is not available in the Ubuntu 16.0.4 repositories.

   ```
   sudo add-apt-repository ppa:nilarimogard/webupd8
   sudo apt update
   sudo apt install python-serial python-wxgtk2.8 python-pyglet python-numpy cython python-libxml2 python-gobject python-dbus python-psutil python-cairosvg
   ```

1. Clone the stable branch for `Printrun`

   ```bash
   git clone -b stable https://github.com/kliment/Printrun
   ```

1. Run

   ```bash
   cd Printrun
   python pronterface.py
   ```

### simavr


1. Build

   `simavr`

   ```bash
   git clone https://github.com/buserror/simavr.git
   cd simavr
   git checkout tags/v1.4
   ```
1. Run

   ######### TODO ########
   We need to add steps for running and opening a virtual com port

### simutron

######### TODO #########
######### DOES NOT WORK #########

 simutron is not required. It only provides a GUI around `simavr`

1. Download and extract

   ```bash
   # download
   wget https://sourceforge.net/projects/simutron/files/Simutron-1.0.1/Linux/simutron-1.0.1-SR1-Linux-x86_64.tar.gz
   
   # extract
   tar -xvzf simutron-1.0.1-SR1-Linux-x86_64.tar.gz
   ```
