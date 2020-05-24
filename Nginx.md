# Nginx aka Reverse Proxy Server
 - High Performance
 - High Concurrency
 - Low Resource Usage
# Installation guide of Nginx in ubuntu and centos distro systems
## Installation from ubuntu package manager
```
$ apt-get update
$ apt-get install nginx -y
```
- If it's not available in ubuntu package list then visit official site of [Nginx](#http://nginx.org/).
- You can download nginx source code from right side of download section.
- Basically there is a multiple options to download different source code.
  * Mainline Version
  * Stable Version
  * Legacy Version
- We will download the Mainline Version source code
- After copy the link address, you can download the source code with two methods.
  * wget
  * curl 
```
$ wget http://nginx.org/download/nginx-1.17.10.tar.gz
```
```
$ curl http://nginx.org/download/nginx-1.17.10.tar.gz --output nginx.tar.gz
```
- In curl command, we have to store that output in some file so provide a name.
- After download completed, extract it with tar command.
```
$ tar -xvf nginx-1.17.10.tar.gz  --> wget command
$ tar -xvf nginx.tar.gz --> curl command
```
- Move into the directory, and check the list's of nginx source files.
```
$ ls -l $HOME/nginx/
```
- In the directory configuration file `configure` is available. Run that file and check the details of nginx configuration.
```
$ ./configure
```
- It will validate/checking the OS & Configuration for availability in the system.
```
$ ./configure
checking for OS
...
./configure: error: C compiler cc is not found 
```
- If you will face this error, then you have to download compiler packages.
```
$ apt-get install build-essential
           or
- For centos distro
$ yum groupinstall "Development Tools"
```
-
```
$ ./configure
...
 ./configure: error: the HTTP rewrite module requires the PCRE library.
You can either disable the module by using --without-http_rewrite_module
option, or install the PCRE library into the system, or build the PCRE library
statically from the source with nginx by using --with-pcre=<path> option.
```
- If you will get this error, that means some libraries is missing so we have to download that libraries.
- We will install libssl-dev package, for SSL and HTTPS support. 
```
$ apt-get install libpcre3 libpcre3-dev zlib1g zlib1g-dev libssl-dev
                       or
- For centos distro
$ yum install pcre pcre-devel zlib zlib-devel openssl openssl-devel
```
- Before compile the source code, we have to added some custom configuration flags. To check that flags 
```
$ ./configure --help
```
- You will not get much more details to read about each flags working process.
- So you have to move into official page of nginx documentation section.
- In the nginx documentation page, you will see [Building nginx from Sources](#http://nginx.org/en/docs/configure.html).
- There is detail explained about each flags what is the workflow of that options. We are going to add some flags.
```
$ ./configure --conf-path=/etc/nginx/nginx.conf --sbin-path=/usr/bin/nginx --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --with-pcre --pid-path=/var/run/nginx.pid--with-http_ssl_module

nginx path prefix: "/usr/local/nginx"
  nginx binary file: "/usr/bin/nginx"
  nginx modules path: "/usr/local/nginx/modules"
  nginx configuration prefix: "/etc/nginx"
  nginx configuration file: "/etc/nginx/nginx.conf"
  nginx pid file: "/var/run/nginx.pid--with-http_ssl_module"
  nginx error log file: "/var/log/nginx/error.log"
  nginx http access log file: "/var/log/nginx/access.log"
  nginx http client request body temporary files: "client_body_temp"
  nginx http proxy temporary files: "proxy_temp"
  nginx http fastcgi temporary files: "fastcgi_temp"
  nginx http uwsgi temporary files: "uwsgi_temp"
  nginx http scgi temporary files: "scgi_temp"
```
- We are customizing nginx installation, actual benefits to build nginx from source code is that increasing page speed, ssl, extending nginx functionality and can add custom modules. So that one is not possible from package manager. 
- It will take time to validate and configure.
- Nginx modules exists in two forms : 1. Bundle Modules(GZIP, SPDY, SSL, GEOIP) 2. 3rd Party Modules
- [Nginx docs](#http://nginx.org/en/docs/).
- After successfully complete custom configuration, we can compile this configuration source code by running `make` command.
``` 
$ make
```
- It will take a bit time to configured.
- After successfully complete process of `make` command. To install this configure.
```
$ make install
```
- To check the configuration file exists in that location which we configured.
```
$ ls -l /etc/nginx/
```
- To check the nginx version
```
$ nginx -V
$ nginx -h (help)
```
- To run the nginx and check process 
```
$ nginx
$ ps -aux | grep nginx
```
- You can check into the default browser as well.




