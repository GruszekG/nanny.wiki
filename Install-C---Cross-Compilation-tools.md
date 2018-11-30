## Build Debian host
For compilation I use a PC with Debian
## 1. Install development packages (g++ etc.)
> sudo apt-get install build-essential

## 2. Install cross-compiler toolchain

### 2.1. Open source list
> cd /etc/apt<BR>
> sudo nano source.list

### 2.2. Add repositories to source list
> \# emdebian entries<BR>
> deb http://www.emdebian.org/debian unstable main<BR>
> deb http://ftp.us.debian.org/debian unstable main contrib non-free<BR>

### 2.3. Install packages
> sudo apt-get install emdebian-archive-keyring<BR>
> sudo apt-get update<BR>
> sudo apt-get install libc6-dev-armhf-cross binutils-arm-linux-armgnueabihf linux-libc-dev-armhf-cross libstdc++6-armhf-cross<BR>
> sudo apt-get install g++-8-arm-linux-gnueabihf

## 3. Create symbolic link to cross compiler
> sudo cd /usr/bin<BR>
> sudo ln -s arm-linux-gnueabihf-g++-8 arm-linux-gnueabihf-g++<BR>
> sudo ln -s arm-linux-gnueabihf-gcc-8 arm-linux-gnueabihf-gcc

#### Useful commands:
Find all gnuabihf tools : > apt-cache search gnueabihf<BR>
Find all arm related tools : > apt-cache search armhf

### References:
http://exploringbeaglebone.com/chapter7/


