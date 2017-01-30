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
* Pull [the project](https://github.com/CloudCluster/iot-scheduled-thermostat) from GitHub, build it using maven:
```
mvn clean install
```
* Copy **scheduled-thermostat.jar** from target folder to **/home/pi** on your Raspberry Pi.
* Copy **rpi-sth-logback.xml** and **rules.json** files to **/opt/ccio-rpi-sth** folder on your Raspberry Pi.
* Edit **rules.json** to set time and temperature you desire.
* Add this line to **/etc/rc.local** to make sure the program runs when Raspberry PI is restarted:
```
nohup sudo java -jar /home/pi/scheduled-thermostat.jar > /dev/null 2>&1 &
```
* Restart the Pi.
* See logs:
```
tail -f /opt/ccio-rpi-sth/logs/ccio.log
```

# Connecting to a cloud

The software could pull the **rules.json** from Amazon S3 bucket. If you don't have Amazon AWS account yet, just [register here](https://aws.amazon.com/free/), it is free.

* Sign in to AWS Console
* Go to **My Security Credentials**
* Create an Access Key. An Access Key consist from 2 parts: Access Key ID and Secret Access Key, copy both of them.
* Create a file on your Raspberry PI: **/opt/ccio-rpi-sth/aws.credentials**:
```
[default]
aws_access_key_id={put your Access Key ID here}
aws_secret_access_key={put your Secret Access Key here}
```
* Create AWS S3 bucket named **iot-scheduled-thermostat**
* Upload your **rules.json** files into the bucket. Now you can change the rules from any location outside of you house, and the program pick up the changes automatically.

![Opened box](https://github.com/CloudCluster/iot-scheduled-thermostat/blob/master/src/test/resources/20170129_165846.jpg)

Double check if everything works, put everything together into a nice case, make sure you exposed the temperature sensor outside the case, plug in your heater and enjoy the comfort of your room.

![In a box](https://github.com/CloudCluster/iot-scheduled-thermostat/blob/master/src/test/resources/20170129_165905.jpg)