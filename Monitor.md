![Water Monitor](https://github.com/UedaTakeyuki/monitor/raw/master/doc/monitor.jpg)
"Monitor" is a Web application which show current data and pictures posted from the "[Slider](https://github.com/UedaTakeyuki/slider/wiki)".

# install
## dependency
- php
- composer

## steps
1. git clone https://github.com/UedaTakeyuki/monitor.git
2. sudo chown -R www-data monitor  
   (or appropriate user running as Web server process)
3. cd monitor
4. composer install
5. ./setup.js.sh

# prepare data folder for "[Slider](https://github.com/UedaTakeyuki/slider/wiki)"
make data folder of your slider with same name of your slider's serial_id.

## steps
1. get your slider's serial_id. on ``slider`` as:  
```
$ python -m piserialnumber
000000000abcdefgh
```  
in this case, serial_id is 000000000abcdefgh.

2. return back to ``monitor``, cd uploads
3. cp -rf org YOUR-SERIAL-ID   
for example:  
```
cp -rf org 000000000abcdefgh
```
4. grant write permission to the Web Server on this folder, for example:  
```
sudo chmod -R www-data 000000000abcdefgh
```  
remark: DON'T grant write permission to "USER", like ```sudo chmod a+w ``` because the file with USER write permission is cause of taking over!



## sensor and image setting files.
