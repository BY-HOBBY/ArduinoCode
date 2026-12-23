# ArduinoCode

A collection of simple, beginner-friendly Arduino (and NodeMCU/ESP8266) sketches for learning how to interface common sensors, displays, LEDs, motors, relays, and wireless modules.

Each folder contains a standalone sketch you can open directly in the Arduino IDE and upload to your board.

## Getting Started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open any `.ino` file from its project folder.
3. Select your board and serial port under **Tools > Board** and **Tools > Port**.
   - For NodeMCU/ESP8266 sketches (`8ChannelRelayWithNodeMCU`, `Blynk/firmware`), install the **ESP8266** board package via **Tools > Board > Boards Manager**.
4. Install any required libraries listed below via **Sketch > Include Library > Manage Libraries...**.
5. Click **Upload**. Open **Tools > Serial Monitor** (usually `9600` or `115200` baud depending on the sketch) to view output.

## Projects

### LEDs, NeoPixels & Games

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`Arduino_nano_led_glow`](Arduino_nano_led_glow/Arduino_nano_led_glow.ino) | Basic LED blink/glow on pin `13` (Arduino Nano). | Built-in |
| [`8LED`](8LED/8LED.ino) | Sequential pattern across 8 LEDs on pins `2–9`. | Built-in |
| [`LED_BLINK_GAME`](LED_BLINK_GAME/LED_BLINK_GAME.ino) | Push-button LED game with a 16x2 LCD display. | `LiquidCrystal` |
| [`EasyNeoPixel`](EasyNeoPixel/EasyNeoPixel.ino) | Lights a single NeoPixel LED using EasyNeoPixels. | `EasyNeoPixels` |
| [`NeoPixel_EasyPixel_Sim`](NeoPixel_EasyPixel_Sim/NeoPixel_EasyPixel_Sim.ino) | Simple 16-LED NeoPixel animation using EasyNeoPixels. | `EasyNeoPixels` |
| [`NeoPixelFastLED`](NeoPixelFastLED/NeoPixelFastLED.ino) | Effects on a 16-LED NeoPixel strip/ring (uses `Adafruit_NeoPixel`). | `Adafruit_NeoPixel` |
| [`NEO_PIXEL_RAINBOW_LOADING`](NEO_PIXEL_RAINBOW_LOADING/NEO_PIXEL_RAINBOW_LOADING.ino) | Rainbow loading animation on a 16-LED NeoPixel ring (uses [`hsv.h`](NEO_PIXEL_RAINBOW_LOADING/hsv.h)). | `Adafruit_NeoPixel` |

### Displays & Matrices

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`7_Segment_Display`](7_Segment_Display/7_Segment_Display.ino) | Drives a single-digit 7-segment display. | `SevSeg` |
| [`LCD_Display`](LCD_Display/LCD_Display.ino) | Displays scrolling messages on a parallel 16x2 LCD. | `LiquidCrystal` |
| [`LCD_I2C`](LCD_I2C/LCD_I2C.ino) | Writes text to a 20x4 I2C LCD (`0x27`). | `Wire`, `LiquidCrystal_I2C` |
| [`OLED_DISPLAY`](OLED_DISPLAY/OLED_DISPLAY.ino) | Cycles messages on an SH1106 128x64 I2C OLED. | `U8g2lib` |
| [`MAX7219Display`](MAX7219Display/MAX7219Display.ino) | Basic test for a MAX7219 8x8 LED dot matrix. | `LedControl` |
| [`8x8_ShreeGaneshAnimation`](8x8_ShreeGaneshAnimation/JaiShreeGanesha.ino) | Custom frame animation on a MAX7219 8x8 LED matrix. | `LedControl` |
| [`ArduinoMatrix_Tetris_DotDisplay`](ArduinoMatrix_Tetris_DotDisplay/ArduinoMatrix_Tetris_DotDisplay.ino) | Tetris game played on a MAX7219 dot matrix with speaker output. | `LedControl` |
| [`RTC-Clock`](RTC-Clock/rtc-clock.ino) | Digital clock using a DS3231 RTC and a 6-digit 7-segment display. | `Wire`, `RTClib` |

### Sensors

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`BMP180WithLCD20x4`](BMP180WithLCD20x4/BMP180WithLCD20x4.ino) | Reads BMP180 pressure/temperature data and shows it on a 20x4 I2C LCD. | `Wire`, `Adafruit_Sensor`, `Adafruit_BMP085_U`, `LiquidCrystal_I2C` |
| [`bmp280`](bmp280/bmp280.ino) | Currently contains an I2C scanner sketch (not BMP280 readout code). | `Wire` |
| [`DHT11_OLED_NANO`](DHT11_OLED_NANO/DHT11_OLED_NANO.ino) | Reads DHT11 temperature & humidity and displays it on an SSD1306 OLED. | `Wire`, `Adafruit_GFX`, `Adafruit_SSD1306`, `DHT` |
| [`FingerHeartBeat`](FingerHeartBeat/FingerHeartBeat.ino) | Reads an analog heartbeat sensor with EMA smoothing over Serial. | Built-in |
| [`Heart_beat_sensor`](Heart_beat_sensor/Heart_beat_sensor.ino) | Plots analog heartbeat sensor readings on an SSD1306 OLED. | `SPI`, `Wire`, `Adafruit_GFX`, `Adafruit_SSD1306` |
| [`HighSensitiveVoiceSensorModule`](HighSensitiveVoiceSensorModule/HighSensitiveVoiceSensorModule.ino) | Drives an RGB LED based on analog sound sensor input. | Built-in |
| [`IR_Sensor`](IR_Sensor/IR_Sensor.ino) | Digital IR obstacle sensor controlling the LED on pin `13`. | Built-in |
| [`IR_SENSOR_DISTANCE_MEASUREMENT`](IR_SENSOR_DISTANCE_MEASUREMENT/IR_SENSOR_DISTANCE_MEASUREMENT.ino) | Estimates distance from an analog IR sensor using calibration values. | Built-in |
| [`IR_PROXIMITY_SELF_MADE`](IR_PROXIMITY_SELF_MADE/IR_PROXIMITY_SELF_MADE.ino) | Reads voltage from a DIY analog IR proximity circuit on `A0`. | Built-in |
| [`IR_PROXIMITY_SELF_MADE_WITH_RGB_Module`](IR_PROXIMITY_SELF_MADE_WITH_RGB_Module/IR_PROXIMITY_SELF_MADE_WITH_RGB_Module.ino) | DIY IR proximity sensor with an RGB SMD LED module. | Built-in |
| [`IR_PROXIMITY_SELF_MADE_WITH_RGB_RING`](IR_PROXIMITY_SELF_MADE_WITH_RGB_RING/IR_PROXIMITY_SELF_MADE_WITH_RGB_RING.ino) | DIY IR proximity sensor paired with RGB output pins. | Built-in |
| [`IRremoteSensor`](IRremoteSensor/IRremoteSensor.ino) | Receives and decodes IR remote button presses on pin `11`. | `IRremote` |
| [`Knock_Sensor`](Knock_Sensor/Knock_Sensor.ino) | Shock/knock sensor triggering LEDs and a buzzer. | Built-in |
| [`Metal_Touch_Sensor`](Metal_Touch_Sensor/Metal_Touch_Sensor.ino) | Reads digital and analog outputs from a KY-036 metal touch sensor. | Built-in |
| [`MPU8050_With_OLED`](MPU8050_With_OLED/MPU8050_With_OLED.ino) | Reads gyro data from an MPU-6050 (`0x68`) and renders on an SSD1306 OLED with a NeoPixel. | `Wire`, `Adafruit_SSD1306`, `Adafruit_GFX`, `Adafruit_NeoPixel` |
| [`TEMT6000WithOLED`](TEMT6000WithOLED/TEMT6000WithOLED.ino) | Displays TEMT6000 ambient light readings on an SSD1306 OLED. | `Adafruit_GFX`, `Adafruit_SSD1306` |
| [`TILT_SWITCH_MODULE`](TILT_SWITCH_MODULE/TILT_SWITCH_MODULE.ino) | Reads a tilt switch module and toggles the built-in LED. | Built-in |
| [`UltrasonicDistanceMeter`](UltrasonicDistanceMeter/UltrasonicDistanceMeter.ino) | Measures distance with an ultrasonic sensor and shows it on an SSD1306 OLED. | `Wire`, `Adafruit_GFX`, `Adafruit_SSD1306` |
| [`UltrasonicSensorWithLEDs`](UltrasonicSensorWithLEDs/UltrasonicSensorWithLEDs.ino) | Bar-graph distance indicator using an ultrasonic sensor and 8 LEDs. | Built-in |
| [`VibrationSensorPrj`](VibrationSensorPrj/VibrationSensorPrj.ino) | Shock/vibration sensor triggering an alert LED or buzzer. | Built-in |
| [`VibrationSensorTesting`](VibrationSensorTesting/VibrationSensorTesting.ino) | Simple vibration sensor LED test *(note: contains unresolved merge conflict markers)*. | Built-in |

### Input & Control

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`4x4KeyPadCheck`](4x4KeyPadCheck/4x4KeyPadCheck.ino) | Reads keypresses from a 4x4 matrix keypad and prints them to Serial. | `Keypad` |
| [`ArduinoKeyPadLock`](ArduinoKeyPadLock/ArduinoKeyPadLock.ino) | Simple 4-digit keypad lock with a 16x2 LCD (default example PIN: `1234`). | `Keypad`, `LiquidCrystal` |

### Motors, Actuators & Drivers

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`DC_MOTOR_CONTROL`](DC_MOTOR_CONTROL/DC_MOTOR_CONTROL.ino) | Basic PWM output test for DC motor control. | Built-in |
| [`IRF520_Testing`](IRF520_Testing/IRF520_Testing.ino) | Tests switching an IRF520 MOSFET driver module on pin `2`. | Built-in |
| [`IR_Sensor_with_servo`](IR_Sensor_with_servo/IR_Sensor_with_servo.ino) | Moves a servo motor based on digital IR sensor input. | `Servo` |
| [`MiniL293D_Motor_control`](MiniL293D_Motor_control/MiniL293DMotorControl.ino) | Drives a DC motor via an L293D mini motor driver shield. | Built-in |
| [`servos_sim_rotote_anti`](servos_sim_rotote_anti/servos_sim_rotote_anti.ino) | Drives two servos simultaneously in opposite directions. | `Servo` |
| [`SingleESC_Drone_Motor_contorl`](SingleESC_Drone_Motor_contorl/SingleESC_Drone_Motor_contorl.ino) | Ramps a PWM signal on pin `9` to test a single brushless ESC. | Built-in |

### Wireless, Bluetooth & IoT

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`Blutooth_HC06`](Blutooth_HC06/Blutooth_HC06.ino) | Serial passthrough between USB Serial and an HC-06 Bluetooth module. | `SoftwareSerial` |
| [`Blutooth_HC06_Voice_Control`](Blutooth_HC06_Voice_Control/Blutooth_HC06_Voice_Control.ino) | Controls red and green LEDs via HC-06 text/voice commands. | `SoftwareSerial` |
| [`8ChannelRelayWithNodeMCU`](8ChannelRelayWithNodeMCU/8ChannelRelayWithNodeMCU.ino) | Local Wi-Fi web server on NodeMCU (ESP8266) to toggle 8 relays. Uses placeholder Wi-Fi credentials. | `ESP8266WiFi` |
| [`Blynk`](Blynk/firmware/firmware.ino) | Blynk Cloud quickstart firmware for ESP8266. Replace template ID, auth token, and Wi-Fi credentials with your own before uploading. | `ESP8266WiFi`, `BlynkSimpleEsp8266` |

### Utilities & Templates

| Sketch | Description | Libraries |
| --- | --- | --- |
| [`I2C_SCANNER`](I2C_SCANNER/I2C_SCANNER.ino) | Scans the I2C bus and prints detected device addresses to Serial. | `Wire` |
| [`empty_code`](empty_code/empty_code.ino) | Blank Arduino `setup()` / `loop()` starter sketch. | Built-in |
| [`blankCode`](blankCode/blankCode.ino) | Copy of the `LED_BLINK_GAME` LCD sketch. | `LiquidCrystal` |

## Common Libraries

Install the ones you need from the Arduino IDE Library Manager:

- `Adafruit GFX Library` & `Adafruit SSD1306`
- `Adafruit Unified Sensor` & `Adafruit BMP085 Unified`
- `Adafruit NeoPixel` & `EasyNeoPixels`
- `DHT sensor library`
- `LiquidCrystal` (built-in) & `LiquidCrystal_I2C`
- `U8g2`
- `LedControl`
- `SevSeg`
- `RTClib`
- `Keypad`
- `IRremote`
- `Servo` (built-in)
- `Blynk` (for ESP8266 IoT sketch)

## Notes for Learners

- **Keep secrets out of Git:** Before committing Wi-Fi or IoT sketches, replace real SSIDs, passwords, and API/auth tokens with placeholders (e.g. `"YOUR_WIFI_SSID"`).
- **Double-check pins and I2C addresses:** Some LCD/OLED modules use `0x27`, `0x3F`, or `0x3C` — run [`I2C_SCANNER`](I2C_SCANNER/I2C_SCANNER.ino) if a display stays blank.
- **Folder & sketch names:** Keep each `.ino` file inside its folder if opening in Arduino IDE; a few folders have minor mismatches noted in the tables above (e.g., `VibrationSensorTesting` contains merge conflict markers).

## License

Original sketches in this repository are licensed under the [MIT License](LICENSE). Any adapted third-party examples, tutorials, or templates remain under their respective terms and attributions.
