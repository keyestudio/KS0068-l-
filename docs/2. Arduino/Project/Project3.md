### Project 3 3W LED Module

**1. Introduction**

This LED module is of high brightness because the lamp beads it carries is 3W. We can apply this module to Arduino projects. For example, intelligent robots can use this module for illumination purpose. Please note that the LED light can't be exposed directly to human eyes for safety concerns.

![](media/image-20251120173223055.png)

**2. Specification**

- Color temperature: 6000~7000K
- Luminous flux: 180~210lm
- Current: 700~750mA
- IO Type: Digital
- Supply Voltage: 3.3V to 5V
- Power: 3W
- Light angle: 140 degree
- Working temperature: -50~80℃
- Storage temperature: -50~100℃
- High power LED module, controlled by IO port microcontroller
- Great for Robot and search & rescue platform application

**3. Connection Diagram**

![](media/image-20251120173456701.png)

**4. Sample Code**

```c
// the setup function runs once when you press reset or power the board
void setup() 
{
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() 
{
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

**5. Result**

Done wiring and powered up,upload well the code, both D13 led and the led on the module blink for one second then off, circularly.

![](media/image-20251120173606676.png)