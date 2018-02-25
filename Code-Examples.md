These code examples shows the most used features of the MicroPython port to the ESP32.

## Setup

When the board will be powered on or reset, MicroPython will execute
the `main.py` file if present on the file storage.

You can put such a file on the board using Adafruit's ampy tool, install it with:
```
pip install adafruit-ampy
```
And push a file to the board using:
```
ampy --port /dev/ttyUSB0 put main.py
```

## Basic Code Structure

Typically your code will be structured in this way:
```python3
import stuff

def setup():
    # Do your setup here

def main():
    while True:
        # This code will be executed in loop


if __name__ == "__main__":
    setup()
    main()
```


## GPIO

## ADC

## PWM

## Sleep

## Network