## You need to separately download the pagespeed library:
Ubuntu or Debian

`sudo apt-get install build-essential zlib1g-dev libpcre3 libpcre3-dev unzip uuid-dev`

## Building PSOL From Source
`cd /usr/local/src`

`wget http://ftp.gnu.org/gnu/binutils/binutils-2.25.tar.gz`

`tar xvf binutils-2.25.tar.gz`

`cd binutils-2.25`

`./configure`

`make`

`$ sudo make install`