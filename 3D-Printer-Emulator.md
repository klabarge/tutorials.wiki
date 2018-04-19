### Background

Install a virtual reprap 3D printer running Marlin

### Linux

sudo apt-get install libdevil-dev libtool-bin libtool clang build-all libelf-dev freeglut3 freeglut-dev gcc-avr avr-libc gcc make

### simreprap

1. Install dependencies

   ```bash
   sudo apt-get install libdevil-dev libtool-bin libtool libfontconfig1-dev clang libelf-dev freeglut3 freeglut3-dev gcc-avr avr-libc gcc make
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

   
