# Setting up Raspberry Pi

* Start by adding the following line to **/boot/config.txt**
```
dtoverlay=w1-gpio
```
* Restart the Pi.
* Run these commands:
```
sudo modprobe w1-gpio
sudo modprobe w1-therm
```
* Copy **scheduled-thermostat.jar** from target folder to **/home/pi** on your Raspberry Pi.
* Copy **rpi-sth-logback.xml** and **rules.json** files to **/opt/ccio-rpi-sth** folder on your Raspberry Pi.
* Edit **rules.json** to set time and temperature you desire.
* Add this line to **/etc/rc.local**:
```
nohup sudo java -jar scheduled-thermostat.jar > /dev/null 2>&1 &
```
* Restart the Pi.
* See logs:
```
tail -f /opt/ccio-rpi-sth/logs/ccio.log
```
