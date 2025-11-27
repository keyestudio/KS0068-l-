### Project 31 Bluetooth Module

![](media/image-20251121121125358.png)、

**1. Introduction**
This Bluetooth module can easily achieve serial wireless data transmission. Its operating frequency is among the most popular 2.4GHz ISM frequency band (i.e. Industrial, scientific and medical).

It adopts Bluetooth 2.1+EDR standard. In Bluetooth 2.1, signal transmit time of different devices stands at a 0.5 seconds interval, so that the workload of Bluetooth chip can be reduced substantially and more sleeping time can be saved for Bluetooth.

This module is set with serial interface, which is easy-to-use and simplifying overall design/development cycle.

**2. Specification**

- Bluetooth protocol: Bluetooth 2.1+ EDR standard
- USB protocol: USB v1.1/2.0
- Operating frequency: 2.4GHz ISM frequency band
- Modulation mode: Gauss frequency Shift Keying
- Transmit power: ≤ 4dBm, second stage
- Sensitivity: ≤-84dBm at 0.1% Bit Error Rate
- Transmission speed: 2.1Mbps(Max)/160 kbps (Asynchronous)； 1Mbps/1Mbps (Synchronous)
- Safety feature: Authentication and encryption
- Supported configuration: Bluetooth serial port (major and minor)
- Supply Voltage: 5 V DC 50mA
- Operating temperature: -20 to 55℃

**3. Connection Diagram**

![](media/image-20251121121254468.png)

**4. Sample Code**

```c
int val; 
int ledpin=13; 

void setup() 
{ 
	Serial.begin(9600);
 	pinMode(ledpin,OUTPUT); 
}

void loop()
{ 
    val=Serial.read(); 
    if(val=='a')
    { 
        digitalWrite(ledpin,HIGH); 
        delay(250); 
        digitalWrite(ledpin,LOW); 
        delay(250);
        Serial.println("keyestudio");
    }
}
```

