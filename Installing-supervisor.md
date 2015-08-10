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







**TIP:** You can view available options by entering command:

```
echo_supervisord_conf
```

