# edu-pico-circuitpython

## code.py

### Blink

```python
import board
import digitalio
import time

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = True   # ON
    time.sleep(0.5)
    led.value = False  # OFF
    time.sleep(0.5)
```

### Log

```python
import board
import digitalio
import time

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = True
    print(f"Led is {led.value}")
    time.sleep(0.5)
    led.value = False
    print(f"Led is {led.value}")
    time.sleep(0.5)
```

### Button

```python
import board
import digitalio
import time

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

button = digitalio.DigitalInOut(board.GP15)
button.direction = digitalio.Direction.INPUT
button.pull = digitalio.Pull.UP

while True:
    if not button.value:
        led.value = True
        print("Pressed")
    else:
        led.value = False
        print("Released")
    time.sleep(0.1)
```

### Interrupt (non existent)

```python
import board
import digitalio
import keypad

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

keys = keypad.Keys((board.GP15,), value_when_pressed=False)

while True:
    event = keys.events.get()
    if event:
        if event.pressed:
            led.value = True
            print("Pressed")
        if event.released:
            led.value = False
            print("Released")
```

### Watchdog

```python
import board
import digitalio
import keypad
import microcontroller
import watchdog
import time

# Setup watchdog — 5 second timeout
wdt = microcontroller.watchdog
wdt.timeout = 5
wdt.mode = watchdog.WatchDogMode.RESET

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

keys = keypad.Keys((board.GP15,), value_when_pressed=False)

print("Watchdog armed — 5 second timeout")
print("Press button to freeze and trigger watchdog reset")

while True:
    wdt.feed()                  # pet the watchdog — resets the timer
    
    event = keys.events.get()
    if event:
        if event.pressed:
            print("Freezing — watchdog will reset in 5 seconds...")
            led.value = True
            while True:         # intentional freeze — starves the watchdog
                pass            # no wdt.feed() — countdown begins

    time.sleep(0.1)
```

### Slow Events

```python
import board
import digitalio
import keypad
import time

# LED
led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

# Process buttons
keys = keypad.Keys(
    (board.GP15, board.GP14),
    value_when_pressed=False
)

# Reset button
reset_button = keypad.Keys(
    (board.GP18,),
    value_when_pressed=False
)

counter = 0

def slow_process(source):
    global counter
    steps = ["A", "B", "C", "D"]
    for step in steps:
        print(f"[Button {source}] Step {step}")
        time.sleep(1)
    counter += 1
    print(f"[Button {source}] Process complete — run {counter} times")

print("Waiting for button press...")

while True:
    # Check reset first — highest priority
    reset_event = reset_button.events.get()
    if reset_event and reset_event.pressed:
        counter = 0
        keys.events.clear()
        print("Reset — counter zeroed, queue cleared")

    event = keys.events.get()
    if event and event.pressed:
        if event.key_number == 0:
            slow_process("A")
        elif event.key_number == 1:
            slow_process("B")

    time.sleep(0.01)
```

### HTTP



```bash
pip install circup
circup install adafruit_requests
circup list
```

#### settings.toml

```toml
CIRCUITPY_WIFI_SSID = "your_wifi_name"
CIRCUITPY_WIFI_PASSWORD = "your_wifi_password"
```

#### code.py

```python
import os
import board
import digitalio
import keypad
import wifi
import socketpool
import adafruit_requests
import time

SERVER = "http://192.168.1.100:8080"

# LED
led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

# Buttons
keys = keypad.Keys(
    (board.GP15, board.GP14),
    value_when_pressed=False
)

# WiFi
print("Connecting to WiFi...")
wifi.radio.connect(
    os.getenv("CIRCUITPY_WIFI_SSID"),
    os.getenv("CIRCUITPY_WIFI_PASSWORD")
)
print(f"Connected — IP: {wifi.radio.ipv4_address}")

pool = socketpool.SocketPool(wifi.radio)
requests = adafruit_requests.Session(pool)

def send(payload):
    try:
        response = requests.post(SERVER, json=payload)
        print(f"Server responded: {response.json()}")
        response.close()
    except Exception as e:
        print(f"Request failed: {e}")

print("Waiting for button press...")

while True:
    event = keys.events.get()
    if event and event.pressed:
        if event.key_number == 0:
            print("Button A pressed")
            send({"button": "A", "message": "hello from button A"})
        elif event.key_number == 1:
            print("Button B pressed")
            send({"button": "B", "message": "hello from button B"})

    time.sleep(0.01)
```

