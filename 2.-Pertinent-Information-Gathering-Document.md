#  Information gathered from various sources
|SI.NO| Components or Parts used (ELECTRONIC/MECHANICAL) | Mechanism/working principle identified| Links |
|-----|--------------------------------------------------|---------------------------------------|-------|
|1| Arduino Uno /Wheels Chassis| Gesture controlled robot works on the principle of accelerometer which records hand movements and sends that data to the comparator which assigns proper voltage levels to the recorded movements. That information is then transferred to an encoder which makes it ready for RF transmission.|https://www.electronicshub.org/hand-gesture-controlled-robot/ 
|2| Accelerometer/Sensors| For designing of an accelerometer-based hand gesture-controlled robot the AVR ATmega16 microcontroller is used. In this we use our hand gestures as input signals for driving the robot in various direction and the direction of movement of the robot is display on 16X2 alphanumeric LCD.|https://www.ijrte.org/wp-content/uploads/papers/v8i1s4/A10140681S419.pdf 
|3| RF module/Controllers| According to hand gesture, the ATmega16 microcontroller will send a required signal to DC motor driver (L293D) of the robot for driving the robot in desired direction|https://create.arduino.cc/projecthub/357221/gesture-controlled-robot-74c5a5 
|4| Battery power supply/Soldering machine||https://maker.pro/arduino/projects/hand-gesture-controlled-robotic-arm-arduino 
|5| Motor driver||https://www.youtube.com/watch?v=rejZmqRrKMc 
|6| DC motor||https://www.youtube.com/watch?v=svJwmjplm4c 

***
##  Components Details

### Arduino Uno- 
Arduino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator (CSTCE16M0V53-R0), a USB connection, a power jack, an ICSP header and a reset button.

![Arduino](https://www.electrokit.com/uploads/productimage/12200/12200026.jpg)
### Accelerometer
By measuring the amount of acceleration due to gravity, an accelerometer can figure out the angle it is tilted at with respect to the earth.ADXL335 is 3 axis accelerometer with on board voltage regulator IC and signal conditioned Analog voltage output. 

![Accelerometer](https://5.imimg.com/data5/WH/XQ/GLADMIN-23108818/gy-521-mpu6050-accelerometer-and-gyroscope-sensor-500x500.png)

### 433 MHz RF transmitter
The 433 MHz RF transmitter and receiver module is a pair of small RF (i.e. radio-frequency) electronic modules used to send and receive radio signals between any two devices. The transmitter module sends the data from the transmitter end and the Receiver module receives that data at the receiver's end.

![Transmitter](https://www.electrokit.com/uploads/productimage/41004/41004048-768x576.jpg)

### Breadboard
A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. To assemble the electronic components breadboard is used.

![Breadboard](https://www.electrokit.com/uploads/productimage/41003/41003658-1-1-768x576.jpg)

### L293D motor driver IC
The L293D IC receives signals from the microprocessor and transmits the relative signal to the motors. It has two voltage pins, one of which is used to draw current for the working of the L293D and the other is used to apply voltage to the motors.

![Motor driver IC](https://www.electrokit.com/uploads/productimage/40354/40354205.jpg)

### Chassis and wheels
chassis contains the body of bot. Wheeled robots are generally simple and cheap mechanisms.

![Chassis and Wheels](https://atlas-content-cdn.pixelsquid.com/stock-images/suv-chassis-frame-L63EML1-600.jpg)

### DC motors
 DC motor converts direct current electrical energy into mechanical energy. At the most basic level, DC motors work well in robotics because they allow the robot to be battery powered, which offers great advantages for a variety of robotic applications, particularly mobile and collaborative robots.

![DC motor](https://www.electrokit.com/uploads/productimage/41018/WG25R-40K-800x800-1-600x600.jpg)

### JUMPER WIRES
Jump wires are used for making connections between items on your breadboard and your Arduino's header pins.

### 9V battery
These batteries can be used to power up certain electronic components of the robots like the microcontroller and other low power drawing electronics in the robot like sensors.

***

## Direct Solutions
### 1.Accelerometer based Gesture Control Robot.
This project includes transmitter section and receiver section. The required components to build this project are Ht12e, Ht12d, L293D, AT89S52, 7805, capacitor, crystal, PBT connector, single pole antenna, resistor, LED, accelerometer and battery. The accelerometer is an essential device in this project.
Applications
These robots are used in military applications to operate robots
These robots are used in medical applications for the purpose of surgery
These robotics are used in the construction field
These robotics are used in industries to control trolley and lift.

![Hand gesture control bot](https://hackster.imgix.net/uploads/attachments/1157123/_oUtHfdqFcv.blob?auto=compress%2Cformat&w=600&h=450&fit=min)

https://www.elprocus.com/accelerometer-based-gesture-control-robot/

### 2.	Arduino Based Gesture Controlled Car
This is kind of car that can be controlled by just hand gestures. This project has tremendous applications especially in health domain. For example, a person who is disabled and is on wheelchair can control his wheelchair just by using hand gestures. We know how dangerous it can be to meet a covid-19 positive patient. This project can be used there as well to open doors wirelessly, to supply food to patients through robot or robotic car just by using hand gestures.
Applications
Wireless Controlled Robots are very useful in many applications like Remote Surveillance military applications, Bomb Diffusion Robots, etc.
Hand Gestures controlled robots can be used by Physically challenged in wheelchairs
Hand Gesture controlled industrial grade robotic arms can be developed.
These robots can also be used on construction Fields and civil works.

![Arduino](http://blog.arduino.cc/wp-content/uploads/2014/10/handgesture-robot.jpg.jpg)

https://create.arduino.cc/projecthub/Varun2905/gesture-controlled-car-60d084
 
### 3. DIY Arduino Robot Arm – Controlled by Hand Gestures
A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement. The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.

![DIY Robotic arm bot](https://images-na.ssl-images-amazon.com/images/I/71HeHNLF%2BXL._SX355_.jpg)

https://create.arduino.cc/projecthub/eben-kouao/diy-arduino-robot-arm-controlled-by-hand-gestures-6525e7

### 4.	Arduino based Hand Gesture Control of Your Computer
Simple Arduino based hand gesture control where you can control few functions of your web browser like switching between tabs, scrolling up and down in web pages, shift between tasks (applications), play or pause a video and increase or decrease the volume (in VLC Player) with the help of hand gestures.

![Hand Gesture Control of Computer](https://i.pinimg.com/564x/d2/94/29/d294293fd7b46329ede693dc163483b3.jpg)

https://www.electronicshub.org/arduino-based-hand-gesture-control-computer/


***
#  References
1.(December 14 2017). Hand Gesture Controlled Robot using Arduino. Retrieved from   https://www.electronicshub.org/hand-gesture-controlled-robot/

2.(June 2019). Narsingoju Adithya, Sridevi Chitti. Hand Gesture Controlled Robot. Retrieved from 
https://www.ijrte.org/wp-content/uploads/papers/v8i1s4/A10140681S419.pdf

3.Reginald Watson. (May 25 2017). Build a Hand-Gesture-Controlled Robotic Arm with Arduino. Retrieved from https://maker.pro/arduino/projects/hand-gesture-controlled-robotic-arm-arduino

4.Tapendra Mandal. (August 26 2017). How to Make a Gesture Control Robot at Home. Retrieved from
https://www.youtube.com/watch?v=rejZmqRrKMc

5.DIY Builder. (December 9 2019). How To Make DIY Arduino Gesture Control Robot At Home. Retrieved From https://www.youtube.com/watch?v=svJwmjplm4c
