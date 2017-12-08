## Compile Tengine with :
lua-nginx-module

memc-nginx-module

nginx-rtmp-module-master

nginx-upload-progress-module-master

ngx_devel_kit

ngx_pagespeed

Typing: `export PATH="/usr/bin:$PATH"` in the terminal before executing ./configure [...]

    `cd /usr/local/src/tengine-master/tengine`
    `./configure \`
    `--prefix=/etc/nginx \`
    `--conf-path=/etc/nginx/nginx.conf \`
    `--sbin-path=/usr/sbin/nginx \`
    `--lock-path=/var/lock/nginx.lock \`
    `--pid-path=/var/run/nginx.pid \`
    `--user=nobody \`
    `--group=nobody \`
    `--http-log-path=/var/log/nginx/access.log \`
    `--error-log-path=/var/log/nginx/error.log \`
    `--http-client-body-temp-path=/var/lib/nginx/body \`
    `--http-fastcgi-temp-path=/var/lib/nginx/fastcgi \`
    `--http-log-path=/var/log/nginx/access.log \`
    `--http-proxy-temp-path=/var/lib/nginx/proxy \`
    `--http-scgi-temp-path=/var/lib/nginx/scgi \`
    `--http-uwsgi-temp-path=/var/lib/nginx/uwsgi \`
    `--with-pcre=/usr/local/src/pcre-8.34 \`
    `--with-debug \`
    `--with-http_addition_module \`
    `--with-http_dav_module \`
    `--with-http_geoip_module \`
    `--with-http_gzip_static_module \`
    `--with-http_image_filter_module \`
    `--with-http_realip_module \`
    `--with-http_stub_status_module \`
    `--with-http_ssl_module \`
    `--with-http_sub_module \`
    `--with-http_xslt_module \`
    `--with-ipv6 \`
    `--with-sha1=/usr/include/openssl \`
    `--with-md5=/usr/include/openssl \`
    `--with-mail \`
    `--with-file-aio \`
    `--with-mail_ssl_module \`
    `--with-http_perl_module \`
    `--with-http_flv_module \`
    `--with-http_gunzip_module \`
    `--with-http_image_filter_module \`
    `--with-http_mp4_module \`
    `--with-http_random_index_module \`
    `--with-http_secure_link_module \`
    `--with-http_stub_status_module \`
    `--with-http_sub_module \`
    `--with-http_dav_module \`
    `--with-http_xslt_module \`
    `--with-mail \`
    `--without-mail_pop3_module \`
    `--without-mail_imap_module \`
    `--without-mail_smtp_module \`
    `--with-mail_ssl_module \`
    `--add-module=/usr/local/src/nginx-modules/lua-nginx-module \`
    `--add-module=/usr/local/src/nginx-modules/memc-nginx-module \`
    `--add-module=/usr/local/src/nginx-modules/nginx-rtmp-module \`
    `--add-module=/usr/local/src/nginx-modules/nginx-upload-progress-module \`
    `--add-module=/usr/local/src/nginx-modules/ngx_pagespeed \`
    `--add-module=/usr/local/src/nginx-modules/ngx_devel_kit`
    make
    make install