### Project 1 White LED Light

**1. Introduction**

This is a white LED module. The main function is to control a plugin LED on and off. When connecting to ARDUINO, after programming, it will emit white light color.

The pin pitch of 3Pin is 2.54mm. This LED module has 3 Pins; - pin is connected to ground, + pin is connected to VCC（3.3-5V）, S pin is for signal control; you can set the High or Low level to control the LED on and off.

You can combine with other sensors to do various interactive experiments. You can also choose other LED modules to emit different light color like blue, green, yellow and red.

![](media/image-20251120170632096.png)

**2. Features**

- Control interface: Digital
- Working voltage: DC 3.3-5V
- Pin pitch: 2.54mm
- LED color: white
- Easy to use
- Useful for light projects

**3. Connect It Up**

Connect the LED module to control board using three jumper wires. Then connect the control board to your PC with a USB cable.

![](media/image-20251120170838429.png)



**4. Upload the Code**

```c
int led = 7; 
void setup()
{
  pinMode(led, OUTPUT);     //Set Pin7 as output
}

void loop()
{    digitalWrite(led, HIGH);   //Turn off led
          delay(1000);
          digitalWrite(led, LOW);    //Turn on led
          delay(1000);
}
```

**5. Test Result**

The LED will flash on for one second, then off for one second, repeatedly and alternately. If it doesn’t, make sure you have assembled the circuit correctly and verified and uploaded the code to your board.

![](media/image-20251120171000915.png)

