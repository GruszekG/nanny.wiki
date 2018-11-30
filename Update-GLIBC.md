## Error message
"version 'GLIBC_2.27' not found"

## Problem
A cross-compiling problem caused by different versions of glibc between the platform where you compiled and the BBB where you copied the executable and tried to run.
Check if this is your case in each platform with:
`ldd --version`

## Solution 
To upgrade glibc I followed one of this solutions:
1. Open sources.list
> `nano /etc/apt/sources.list`
2. Add the following line:
> deb http://ftp.debian.org/debian sid main
3. Update and install
> `sudo apt-get update`<BR>
> `sudo apt-get -t sid install libc6 libc6-dev libc6-dbg`
4. Remove the line added in sources.list
5. Check installed version with:
> `ldd --version`

## References:
https://debihiga.wordpress.com/beaglebone-black-troubleshooting/