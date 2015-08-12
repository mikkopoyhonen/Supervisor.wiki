## Installing supervisor with setuptools

* Step 1. make sure you have setuptools installed

* Step 2. execute:

```
easy_install supervisor
```

## You can also install supervisor with pyhton

* Step 1. Make sure you have python installed

* Step 2. Download [latest version of supervisor](https://pypi.python.org/pypi/supervisor)

* Step 3. Unpack the supervisor package

* Step 4. Navigate to unpacked folder and execute: 

```
python setup.py install
```

## Configuring supervisor

* Step 1. Write your configuration file and save it to _/etc/supervisor/conf.d_

Supervisor primary configuration file is located in:

```
/etc/supervisor/
```
User specified configuration files are located in(this is where you save your configuration files):

```
/etc/supervisor/conf.d
```







**Note:** There is some versions that don't have configuration file in it by default. Those versions search for configuration file as default from /etc/ with name supervisord.conf To create configuration file with base setup done enter command:

```
echo_supervisord_conf > /etc/supervisord.conf
```


***


**Example configuration**

In our example configuration supervisor monitors docker container _Noise-container_ status and restarts it when terminated. Also stdouts and stderrors are logged in specified logfile.

```
[supervisord]
nodaemon=true


[program:Noise-container]
command=sudo docker run -i -a=STDERR -a=STDIN -p 5300:5300 mikkopoyhonen/hessuprkl
autostart=true
autorestart=true
stdout_logfile=/home/mike/testi.log
redirect_stderr=true
numprocs=1

[program:apache2]
command=/bin/bash -c "source /etc/apache2/envvars && exec /usr/sbin/apache2 -DFOREGROUND"

```

## Running supervisor
 
 * Step 1. Navigate to _/usr/local/bin_

 * Step 2. Execute command:

 ```
sudo ./supervisord
 ```

Now you can use web interface through your browser in address _localhost:9001_

To change port assigned to Supervisor webui, change port setting in configuration file _supervisord.conf_ located at _/etc/supervisor/_

