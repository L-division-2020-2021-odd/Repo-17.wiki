## Motor Sizing

1.Weight of the bot= 5kg
* F=m*g
* 5*9.8= 49N 

## Torque applied to the Bot

*Radius(r)=11.2cm
* Torque for motor required is :T=F*r/9.8
* T=49*11.2/9.8
* T=55kg-cm

 **FOS=1.2**

 * Total Torque= 66kg-cm
 * We are using 4 motors so we divide the torque by 4
 * torque for one motor= 16.5kg-cm
* Hence we will be needing 4 geared DC motors with 10rpm at 12V
* The 5th dc motor attached for the mop will be of 100rpm at 12v 

## Battery Sizing

 						
|SL.NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|--|-----------|--------|--------|--------------|	
|1.|Arduino UNO	|12V,40mA|1 |40mA	
|2.|RF24 Transmitter|5V,40mA|1|40mA	
|3.|Accelerometer|5V,2mA|1 |2mA	
|4.|DC motor|12V, 10rpm|4| - |		
|5.|DC motor|12V,100rpm|1| - |		
|6.|LED|3V|1|200 mA|

# Total Rating :

|Voltage rating| Current rating|
|--------------|---------------|
|5V|4651mA|
|12V|30mA|
|2V|18mA|

Including Factor of safety:

|Voltage rating| Current rating|
|--------------|---------------|
|5V|5581.2mA|
|12V|36mA|
|2V|21.6mA|

FOS: 1.2
(Including FOS) Required Adapters for our course project are:

•5V,6A

•12V,1A

•2V,1A	
						
