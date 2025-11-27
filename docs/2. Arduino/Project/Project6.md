### Project 6 Photocell Sensor

![](media/image-20251120174715520.png)

**1. Introduction**

Photocell is commonly seen in our daily life and is mainly used in intelligent switch, also in common electronic design.

To make it more easier and effective, we supply corresponding modules. Photocell is a semiconductor. It has features of high sensitivity, quick response, spectral characteristic, and R-value consistence, maintaining high stability and reliability in environment extremes such as high temperature, high humidity.

It’s widely used in automatic control switch fields like cameras, garden solar lights, lawn lamps, money detectors, quartz clocks, music cups, gift boxes, mini night lights, sound and light control switches, etc.

**2. Specification**

- Interface Type: analog
- Working Voltage: 5V

**3. Connection Diagram**

![](media/image-20251120175003932.png)

**4. Sample Code**

```c
int sensorPin =A0 ; 
int value = 0; 

void setup() 
{
 	Serial.begin(9600); 
} 
 
void loop() 
{
 	value = analogRead(sensorPin); 
 	Serial.println(value, DEC);  
	delay(50); 
}
```

**5. Result**

![](media/image-20251120175108032.png)

Done wiring and powered up, upload well the code, then open the serial monitor, if cover the photocell on the sensor with your hand, you will see the analog value decrease. Shown as below.

![](media/2.png)