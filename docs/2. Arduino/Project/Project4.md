### Project 4 RGB LED

**1. Introduction**

This is a full-color LED module, which contains 3 basic colors－red, green and blue. They can be seen as separate LED lights.

After programming, you can turn them on and off by sequence or can also use PWM analog output to mix three colors to generate different colors.

![](media/image-20251120173715349.png)

**2. Specification**

- Color: red, green and blue
- Brightness: High
- Voltage: 5V
- Input: digital level

**3. Connection Diagram**

![](media/image-20251120173800944.png)

**Text Code**

```
int redpin = 11; //select the pin for the red LED
int bluepin =10; // select the pin for the blue LED
int greenpin =9;// select the pin for the green LED
int val;

void setup() 
{
  pinMode(redpin, OUTPUT);
  pinMode(bluepin, OUTPUT);
  pinMode(greenpin, OUTPUT);
}

void loop() 
{
	for(val=255; val>0; val--)
  	{
        analogWrite(11, val);
        analogWrite(10, 255-val);
        analogWrite(9, 128-val);
        delay(1); 
  	}
    for(val=0; val<255; val++)
    {
        analogWrite(11, val);
        analogWrite(10, 255-val);
        analogWrite(9, 128-val);
        delay(1);  
    }
}
```

**Result**

Done uploading the code, you should see the RGB LED flashing with different colors.

![](media/image-20251120173956933.png)