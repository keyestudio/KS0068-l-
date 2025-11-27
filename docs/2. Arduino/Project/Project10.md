### Project 10 Digital Buzzer

**1. Introduction**

Here is the simplest sound making module. You can use high/low level to drive it. Changing the frequency it buzzes can produce different sound. This module is widely used on your daily appliance, like PC, refrigerator, phones etc. And you can also create many interesting interactive project with this small but useful module. Just try it!! You will find the electronic sound it creates so fascinating.

![](media/image-20251121095705943.png)

**2. Specification**

- Working Voltage: 3.3-5v
- Interface Type: digital

**3. Connection Diagram**

![](media/image-20251121095847624.png)

**4. Sample Code**

```
int buzzPin =  3;    //Connect Buzzer on Digital Pin3

void setup()  
{        
  pinMode(buzzPin, OUTPUT);     
}

void loop()                     
{
  digitalWrite(buzzPin, HIGH);
  delay(1);
  digitalWrite(buzzPin, LOW); 
  delay(1);        
}
```

**5. Test Result**

After uploading the code, you can hear the buzzer beep continually.

![](media/image-20251121100002277.png)