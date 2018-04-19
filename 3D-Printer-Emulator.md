### Background

Install a virtual reprap 3D printer running Marlin

### Linux

### simreprap

1. Install dependencies

   ```bash
   sudo apt-get install libdevil-dev libtool-bin libtool libfontconfig1-dev clang libelf-dev freeglut3 freeglut3-dev gcc-avr avr-libc gcc make git
   ```
1. Clone repository and compile

   ```bash
   git clone https://github.com/buserror/simreprap
   ```
1. Compile

   ```bash
   cd simreprap/libc3 && make
   cd ../libfreetype-gl && make
   cd ../simavr && make
   ```
### Pronterface

1. Install Dependencies

Install `python-wxgtk2.8`

   ```bash
   sudo add-apt-repository "deb http://us.archive.ubuntu.com/ubuntu/ trusty universe"
   sudo sh -c 'echo  "Package: python-wxgtk2.8\nPin: release n=trusty\nPin-Priority: 999\n" > /etc/apt/preferences.d/ubuntu-trusty-pin-999'
   sudo apt-get update
   sudo apt-get install python-wxgtk2.8
   ```

Install `wxPython`

   ```bash
   sudo apt-get install python-pip python3-venv libgtk-3-dev
   mkdir tmp && cd tmp
   sudo python3 -m venv builder_py

   #You should now be in a virtual Python environment
   (builder_py) parallels@parallels-vm:~/temp$

   sudo pip install -U pip
   sudo pip install -U six wheel setuptools
 
   sudo pip wheel -v wxPython-4.0.1.tar.gz  2>&1 | tee build.log

   ```