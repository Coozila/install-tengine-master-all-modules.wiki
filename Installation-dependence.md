# Download latest stable Luajit

    cd /usr/local/src
    git clone https://github.com/LuaJIT/LuaJIT.git

##  Update luajit

    cd luajit-2.0/
    git pull

## Install

    cd /usr/local/src/luajit-2.0/
    make
    make install
    lua
    ln -sf luajit-2.0.0-beta10 /usr/local/bin/luajit
    export LUA_LIB=/usr/local/lib/
    export LUA_INC=/usr/local/include/luajit-2.0/
    ln -s /usr/local/lib/libluajit-5.1.so.2.0.0 /usr/local/lib/liblua.so


# You need to separately download the pagespeed library:
Ubuntu or Debian

`sudo apt-get install build-essential zlib1g-dev libpcre3 libpcre3-dev unzip uuid-dev`

# Building PSOL From Source
`cd /usr/local/src`

`wget http://ftp.gnu.org/gnu/binutils/binutils-2.25.tar.gz`

`tar xvf binutils-2.25.tar.gz`

`cd binutils-2.25`

`./configure`

`make`

`sudo make install`