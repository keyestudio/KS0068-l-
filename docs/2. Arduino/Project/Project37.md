### Project 37 Vapor Sensor

![](media/image-20251121135334990.png)

**1. Introduction:**
Steam sensor is an analog sensor and can be made as a simple rainwater detector and liquid level switch. When humidity on the face of this sensor rises, output voltage will increase. **Caution:** connection parts is non-waterproof, so please don’t put them into water.

**2. Performance Parameters**

- 1.Working Voltage: 3.3V or 5V
- 2.Working Current: <20mA
- 3.Range of Working Temperature: －10℃～＋70℃
- 4.Interface Type: Analog Signal Output

**3. Pin Definition：**

- **S：**Signal Output
- **+：**Power Supply(VCC)
- **-：**Ground(GND)

**4. Connection Diagram**

![](media/image-20251121135437496.png)

**5. Test Code**

```c
void setup()
{
	Serial.begin(9600); //open serial port, and set baud rate at 9600bps
}

void loop()
{
    int val;
    val=analogRead(0); //plug vapor sensor into analog port 0
    Serial.print("Moisture is ");
    Serial.println(val,DEC); //read analog value through serial port printed
    delay(100);
}
```

**6. Result**
When detecting different degrees of humidity, the sensor will get the feedback of different current value. Shown as the following picture.

When the sensor detects the steam of boiled water, the moisture value is displayed on serial monitor of Arduino software.

![](media/3.jpg)