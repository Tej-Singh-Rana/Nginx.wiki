# Systemd
- Systemd is not available in Ubuntu and CentOS as of now But It's available in :-
  * `> Ubuntu 15.0.4`
  * `> CentOS 7.0.0`
- Systemd is not allow us to use start, stop, restart & reload(configuration) of nginx in standardize way.
- So as of now we use nginx standard command line tool to execute service signals.
```
$ nginx -h
nginx version: nginx/1.17.10
Usage: nginx [-?hvVtTq] [-s signal] [-c filename] [-p prefix] [-g directives]

Options:
  -?,-h         : this help
  -v            : show version and exit
  -V            : show version and configure options then exit
  -t            : test configuration and exit
  -T            : test configuration, dump it and exit
  -q            : suppress non-error messages during configuration testing
  -s signal     : send signal to a master process: stop, quit, reopen, reload
  -p prefix     : set prefix path (default: /usr/local/nginx/)
  -c filename   : set configuration file (default: /etc/nginx/nginx.conf)
  -g directives : set global directives out of configuration file
```
- To stop the nginx service.
```
$ nginx -s stop
```
- To check the service is active or not.
```
$ ps -aux | grep nginx
```
- To start the service of nginx.
```
$ nginx -s start
```
- Again to check the service is active or not.
```
$ ps -aux | grep nginx
```
- Adding systemd service, so we are going to add shell scripts.
- It's available in official site of nginx [www.nginx.com](https://www.nginx.com/resources/wiki/start/topics/examples/initscripts/).
- We have to click on Systemd > [NGINX systemd service file](https://www.nginx.com/resources/wiki/start/topics/examples/systemd/).
- Standard location of service file in the system is /lib/systemd/system.
- Save this file as /lib/systemd/system/nginx.service.
- Creating a file of nginx.service into the given location.
```
$ touch /lib/systemd/system/nginx.service
```
- Copying that script into the nginx.service file and done a few changes.
```
$ cat /lib/systemd/system/nginx.service

[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network-online.target remote-fs.target nss-lookup.target
Wants=network-online.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid           # changed
ExecStartPre=/usr/bin/nginx -t       # changed
ExecStart=/usr/bin/nginx             # changed
ExecReload=/usr/bin/nginx -s reload  # changed
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```
- We are going to use `systemctl` upgraded version of `systemd`.
- With help of this command, we are going to start nginx service.
```
$ systemctl start nginx
```
- You have to reload the daemon as well to make it enable in the system process.
```
$ systemctl daemon-reload
``` 
- If you see an error, then kill that pre-generated PID by `kill` command.
- It will kill that process within seconds.
```
$ kill -9 <PID-number>
```
- You can see that nginx service is on.
```
$ ps -aux | grep nginx
```
- You can do enable, stop & reload with `systemctl` command. In the backend it's used `systemd`.
```
$ systemctl status nginx

$ systemctl stop nginx

$ systemctl start nginx

$ systemctl reload nginx
```
- If the system shutdown and rebooted, nginx will be no longer running. That's not good for web server.
- To make it live nginx service in next bootup, we have to enable the service.
- After running this command, It will create a symlink.
```
$ systemctl enable nginx
```
- To make a service start and enable at one line command.
```
$ systemctl enable --now nginx
```
