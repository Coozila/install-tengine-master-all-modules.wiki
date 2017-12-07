## Create master nginx-master directory and nginx-modules

    mkdir /usr/local/src/nginx-master
    mkdir /usr/local/src/nginx-master/nginx-modules
    
## Git latest nginx-master

    cd /usr/local/src/nginx-master
    git clone --depth 1 https://github.com/nginx/nginx
    
Update nginx-master

    cd /usr/local/src/nginx-master/nginx
    git pull

## Download latest stable Luajit

    cd /usr/local/src
    git clone http://luajit.org/git/luajit-2.0.git

Install

    cd /usr/local/src/luajit-2.0/
    make
    make install
    lua
    ln -sf luajit-2.0.0-beta10 /usr/local/bin/luajit
    export LUA_LIB=/usr/local/lib/
    export LUA_INC=/usr/local/include/luajit-2.0/
    ln -s /usr/local/lib/libluajit-5.1.so.2.0.0 /usr/local/lib/liblua.so

Update luajit

    cd luajit-2.0/
    git pull
## Git memc-nginx-module

    cd /usr/local/src/nginx-master/nginx-modules
    git clone --depth 1 https://github.com/agentzh/memc-nginx-module
    
Update memc-nginx-module

    cd /usr/local/src/nginx-master/nginx-modules/memc-nginx-module
    git pull

## Git nginx-rtmp-module

    cd /usr/local/src/nginx-master/nginx-modules/
    git clone --depth 1 https://github.com/arut/nginx-rtmp-module
    
Update nginx-rtmp-module

    cd /usr/local/src/nginx-master/nginx-modules/nginx-rtmp-module
    git pull

## Git ngx_devel_kit

    cd /usr/local/src/nginx-master/nginx-modules
    git clone --depth 1 https://github.com/simpl/ngx_devel_kit
    
Update ngx_devel_kit

    cd /usr/local/src/nginx-master/nginx-modules/ngx_devel_kit
    git pull

## Git nginx-upload-progress-module

    cd /usr/local/src/nginx-master/nginx-modules
    git clone --depth 1 https://github.com/masterzen/nginx-upload-progress-module
    
Update nginx-upload-progress-module

    cd /usr/local/src/nginx-master/nginx-modules/nginx-upload-progress-module
    git pull

## Git lua-nginx-module

    cd /usr/local/src/nginx-master/nginx-modules
    git clone --depth 1 https://github.com/chaoslawful/lua-nginx-module
    
Update lua-nginx-module

    cd /usr/local/src/nginx-master/nginx-modules/lua-nginx-module
    git pull
    
## Git latest ngx_pagespeed

https://github.com/pagespeed/ngx_pagespeed

    cd /usr/local/src/nginx-master/nginx-modules
    git clone --depth 1  https://github.com/pagespeed/ngx_pagespeed
    
Update ngx_pagespeed

    cd /usr/local/src/nginx-master/nginx-modules/ngx_pagespeed
    git pull
    wget https://dl.google.com/dl/page-speed/psol/1.7.30.3.tar.gz
    tar -xzvf 1.7.30.3.tar.gz # expands to psol/