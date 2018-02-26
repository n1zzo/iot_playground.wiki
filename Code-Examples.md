These code examples shows the most used features of the MicroPython port to the ESP32.

## Setup

When the board will be powered on or reset, MicroPython will execute
first the file `boot.py` if present on the internal storage and then `main.py`.

You can put those files on the board using Adafruit's ampy tool, install it with:
```
pip install adafruit-ampy
```
And push a file to the board using:
```
ampy --port <serial_port> put main.py
```
The serial port syntax depends on you platform, on Windows you can find the one
assigned to your ESP32 via the "Hardware Manager", on linux you can find it using `ls /dev/ttyUSB*`.

## Basic Code Structure

Typically your code will be structured in this way:
- boot.py will contain your setup code e.g. to initialize sensors or pins
- main.py will contain your main logic loop
- other source files might contain large subroutines to keep main.py simple

Example of main.py file:
```python3
import stuff

def main():
    while True:
        # This code will be executed in loop

if __name__ == "__main__":
    main()
```

## GPIO

This code turns on the output on pin 32:
```          
import machine                        
                                                                       
pin = machine.Pin(32, machine.Pin.OUT)                             
pin.value(True)                                       
```

This code reads the input on pin 24:
```          
import machine                        
                                                                       
pin = machine.Pin(24, machine.Pin.IN)                             
pin.value()                                       
```

## ADC
This code reads from the ADC on pin 32:
```                    
import machine                    
                                  
adc = machine.ADC(machine.Pin(32))                      
adc.read()                     
```

## PWM
This code sets pin 19 to a PWM signal of 500Hz frequency and duty cycle of 70%.
Duty cycle is expressed as a number in the range [0-1023].
```
import machine

pin = machine.Pin(19, machine.Pin.OUT) 
pwm = machine.PWM(pin)
pwm.freq(500)
pwm.duty(int((1023*/100)*70))
```

## Sleep
This code sleeps for 500 milliseconds:
```
from utime import sleep_ms

sleep_ms(500)
```

## Network
This code depends on the `Net.py` module, put it in the board using:
```
ampy --port <serial_port> put main.py
```

The modules provides a simple wrapping of the most used REST methods, this is a simple usage:
```
from net import Net

net = Net("service_name")
net.get()
net.post({"content": "is a sample dictionary")
```
The modules handles automatically the conversion to/from JSON format.