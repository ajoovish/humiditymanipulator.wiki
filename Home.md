Humidity based Fan Control AT89S52 



By
Ajay Vishwanathan
Abhay Bhanushali
Anurag Gaikwad


Name Of Institution: Vivekanand Education Society’s Institute of Technology

Estimated Date of Submission: November 2014
 
Table of Contents
1.	Statement of Problem

2.	Objective

3.	Technical plan

4.	List of components
 
5.	Estimated cost

6.	Conclusion
 
Statement of Problem
In India, the Railway is the most widely used mode of transport. Of the vast number of trains, daily passenger coaches amount to 62,924. The coaches are fitted with fans and other cooling devices which. Due to this a heavy amount of current is consumed and in the future can lead to unavailability of electricity. As shown in the news, due to heavy power consumption and unavailability of coal, some states have begun massive load shedding. Immediately moving on to other sources of energy which maybe renewable may be a difficult switch. But with the proper and regulated usage of devices, it is possible to prolong the life of coal made power. 
 
Objective
The Device which our group is going to make is a humidity based fan controller. The device will be able to draw only as much power as required to reduce the humidity level in a particular area and thereby indirectly also slightly reducing temperature.
This will help solve the power crisis. The plan is to implement it on railways which are known to consume so much electricity due to incessant usage of fans even when trains are empty.
 
Technical Plan
We use a Microcontroller manufactured by the company Atmel viz. AT89S52. This microcontroller will be operated by using a number of supporting peripherals. A humidity sensor is used in order to sense the humidity of a particular test area. This analog data is sent to the ADC (Analog to Digital Converter, Due to humidity being an analog signal and the AT89S52 operates only on digital values). This data is sent to AT89S52, which then compares the value of the humidity with a set of standard values which are pre-defined and entered by the user into the Microcontroller (i.e. AT89S52). After the Comparison a result is obtained and corresponding voltage is given as output. This output is then given to the driver circuit in order to help power the Fan (because the maximum output of AT89S52 is 5V while the minimum voltage used to drive the fan is 8V to a maximum of 12V). The Driver circuit is connected to the fan and the fan runs at the speed corresponding to that voltage.
This will first be implemented on a model passenger coach which will have a certain value of humidity predefined or will sense the humidity and output will be in the form of the speed of the fan. 




List of Equipment:
1. Humidity Sensor
2. Analog to Digital Convertor ADC0804
3. Atmega AT89S52, Microcontroller
4. High precision wire thermometer DS1820
5. AT24C04 External Memory
6. Fan 
7. Resistors and capacitors
 
Cost Estimate
1.	Humidity Sensor: Rs.100
2.	AT89S52 Microcontroller: Rs.75
3.	ADC: Rs.80
4.	Fan: Rs.50
5.	AT24C04: Rs.60
6.	Resistors and capacitors(All values not each):  Rs.30(approx.)
7.	PCB 6x6: Rs.30 

The total Cost of the project: Rs.600 (Approximately)

 
Conclusion
This project if implemented will prove to be a stepping stone to various power management based electronics and electrical projects. The goal is to help the existing resources be sustained over a greater period of time and avoid the depletion of resources by using such devices.
