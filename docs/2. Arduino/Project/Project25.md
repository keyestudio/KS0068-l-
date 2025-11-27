### Project 25 Digital IR Receiver

**1. Introduction**
IR is widely used in remote control. With this IR receiver, Arduino project is able to receive command from any IR remoter controllers if you have right decoder. Well, it will be also easy to make your own IR controller using IR transmitter.

![](media/image-20251121113119542.png)

**2. Specification**

- Power Supply: 5V
- Interface: Digital
- Modulation Frequency: 38Khz

**3. Connection Diagram**
The following image shows a suggested connection method. You may use any Digital I/O pin that is not in use by another device.

![](media/image-20251121113158876.png)

**NOTE:** In the sample code below Digital pin 11 is in use, you may either change your wiring or change the sample code to match.

**4. Sample Code**
**Note:** before compiling the code, do remember to place the library into libraries directory of Arduino IDE. Otherwise, compiling will fail.

```c
#include <IRremote.h>
int RECV_PIN = 11;
IRrecv irrecv(RECV_PIN);
decode_results results;

void setup()
{
  Serial.begin(9600);
  irrecv.enableIRIn(); // Start the receiver
}

void loop() 
{
  if (irrecv.decode(&results)) 
  {
    Serial.println(results.value, HEX);
    irrecv.resume(); // Receive the next value
  }
}
```

**5. Result**
Done wiring and uploading the code, then control the IR receiver module by an infrared remote control, D1 led will flash. Shown as below.

![image-20251121113329406](media/image-20251121113329406.png)