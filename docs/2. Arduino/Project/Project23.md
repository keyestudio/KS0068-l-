### Project 23: Analog Alcohol Sensor

![](media/image-20251121111132644.png)

**1. Introduction**
This analog gas sensor - MQ3 is suitable for detecting alcohol. It can be used in a breath analyzer.
It has good selectivity because it has higher sensitivity to alcohol and lower sensitivity to Benzine.
The sensitivity can be adjusted by rotating the potentiometer.

**2. Specification**

- Power Supply: 5V
- Interface Type: Analog
- Quick response and High sensitivity
- Simple drive circuit
- Stable and long service life

**3. Connection Diagram**

![](media/image-20251121111231105.png)

**4. Sample Code**

```c
///Arduino Sample Code
void setup()
{
  Serial.begin(9600); //Set serial baud rate to 9600 bps
}

void loop()
{
    int val;
    val=analogRead(0);//Read Gas value from analog 0
    Serial.println(val,DEC);//Print the value to serial port
    delay(100);
}
```

**5. Result**

![](media/image-20251121111335071.png)

Done wiring and powered up, upload well the code, then open the serial monitor and set the baud rate as 9600, you will see the analog value.

When detecting the alcohol gas, the value will make a change.

![](media/7.png)

