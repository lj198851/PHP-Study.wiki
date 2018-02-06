**## 配置Docker Alpine用到的参数**

docker run -it -p 80:80 alpine
apk add  --no-cache --virtual .build-deps \
coreutils \
gcc \
linux-headers \
make \
pcre-dev\
zlib-dev\
musl-dev \
libxslt \
gd \
gd-dev \
openssl-dev \
libxml2-dev \
autoconf
;
 apk add alpine-sdk automake m4 autoconf libtool fuse fuse-dev linux-vanilla-dev linux-headers libnih-dev linux-pam-dev
wget https://nginx.org/download/nginx-1.13.8.tar.gz
tar -zxvf nginx-1.13.8.tar.gz
cd nginx-1.13.8
./configure
make test
make -j4 && make install
edit nginx.conf


install php

wget http://cn2.php.net/distributions/php-5.6.32.tar.gz
tar -zxvf php-5.6.32.tar.gz
rm -rf php-5.6.32.tar.gz
cd php-5.6.32
./configure --prefix=/data/app/php --enable-fpm 
cp php.ini-production /data/app/php/lib/php.ini 
cp /data/app/php/php-fpm.conf.default /opt/php7/etc/php-fpm.conf
vi /data/app/php/
make -j4 && make install


redis install

wget http://download.redis.io/releases/redis-4.0.6.tar.gz
mkdir -p /usr/src/redis; \
tar -xzf redis-4.0.6.tar.gz -C /usr/src/redis --strip-components=1; \
rm redis-4.0.6.tar.gz; \

grep -q '^#define CONFIG_DEFAULT_PROTECTED_MODE 1$' /usr/src/redis/src/server.h; \
sed -ri 's!^(#define CONFIG_DEFAULT_PROTECTED_MODE) 1$!\1 0!' /usr/src/redis/src/server.h; \
grep -q '^#define CONFIG_DEFAULT_PROTECTED_MODE 0$' /usr/src/redis/src/server.h; \

cd /usr/locs/redis/
make -j4 &&   make install

/usr/local/reddis/src/redis-server &


install php-redis

wget http://pecl.php.net/get/redis-3.1.6.tgz
tar -zxvf redis-3.1.6.tgz
cd redis-3.1.6
phpize
./configure --with-php-config = /data/app/php/bin/php-config

ERROR::::
Cannot find autoconf. Please check your autoconf installation and the


apk add  --no-cache --virtual .build-deps \
automake \
m4 \
autoconf \
;
`