# Air Monitoring HAT

SB Components developed the Air Monitor HAT for Raspberry Pi an open-source portable sensor that has the ability to provide the level of quantity of the suspended particulates with their mass.

## Pinout (Internally connected via header)

| Peripheral Pins  | Raspberry Pi Pins |
| ---------------- | ----------------- |
| 5V     	| 5V       |
| GND     	| GND      |
| PMS RX    | GPIO14   |
| PMS TX    | GPIO15   |
| PMS SET   | GPIO27   |
| PMS RESET | GPIO17   |
| Oled SDA  | GPIO2    |
| Oled SCL  | GPIO3    |


### Enable I2C and Serial Interface

 Open a terminal and run the following commands to enable I2C and Serial：


* ``` sudo raspi-config ```

Choose Interfacing Options -> I2C ->yes 

![](https://github.com/sbcshop/Air-Monitoring-HAT/blob/main/Images/en_i2c_all.png)

* ``` sudo raspi-config ```

Choose Interfacing Options -> Serial -> No -> Yes

https://github.com/sbcshop/Air-Monitoring-HAT/blob/main/Images/en_serial_full.png

## Testing

### Clone Repository

``` git clone https://github.com/sbcshop/Air-Monitoring-HAT.git ```

``` cd Air-Monitoring-HAT ```

Run GUI by running below command:

``` python3 Air_Monitoring_GUI.py ```

Select <b>COM port</b> from above GUI ("/dev/ttyS0" in case of default connection), 
and click on the start button to start Real-Time data from the sensor.

You can also use these two examples and modify it easily :

 1.) display_on_oled_example.py  :- To print the sensor data on Oled Display.
 
 2.) read_example.py : To print the sensor data on Python shell or Terminal.

### API DOCUMENTATION

#### How to guide to print data on python shell or terminal

Import required dependancy by adding below lines

```python
from pms_a003 import Sensor
```
Now create sensor class object

```python
air_mon = Sensor()
```

Now initialize serial connection
 
```python
air_mon.connect_hat(port="/dev/ttyS0", baudrate=9600)
```

Read and print sensor data on python shell/terminal

```python
values = air_mon.read()
print("PMS 1 value is {}".format(values.pm10_cf1))
print("PMS 2.5 value is {}".format(values.pm25_cf1))
print("PMS 10 value is {}".format(values.pm100_cf1))
```
To disconnect or drop serial connection, use below function

```python
air_mon.disconnect_hat()
```
#### How to guide to print data on Oled Display

Import required dependancy by adding below lines

```python
from pms_a003 import Sensor
from oled_091 import SSD1306
from time import sleep
```
Now create class object for oled and sensor

```python
oled_display = SSD1306()
air_mon = Sensor()
```
Now initialize serial connection
 
```python
air_mon.connect_hat(port="/dev/ttyS0", baudrate=9600)
```

Read and print sensor data on Oled Display

```python
values = air_mon.read()
oled_display.PrintText("PM1.0= {:2d}".format(values.pm10_cf1),
                               cords=(2, 2), FontSize=10)
oled_display.PrintText("PM2.5= {:2d}".format(values.pm25_cf1),
                               cords=(65, 2), FontSize=10)
oled_display.PrintText("PM10= {:2d}".format(values.pm100_cf1),
                               cords=(25, 20), FontSize=13)
oled_display.ShowImage()
sleep(1)
```

 


