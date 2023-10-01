## Breaking changes for 0.14.0

- [ ] Temperature/Humidity/Pressure Sensors
  - [ ] Update interface for DHT, DS18B20 and HTU21D sensors to match the other newly added ones.
  - [ ] Make them class-compatible with a standardized interface:
    - [ ] SI unit methods: `#temperature` `#humidity` `#pressure` in ºC, %RH and Pascals, return values from `@state`.
    - [ ] Auto-conversion methods: `#temperature_fahrenheit` `#temperature_kelvin` `#pressure_atm` `#pressure_bar`
    - [ ] Conversion methods are lazy. Don't happen within the callback `#update` loop.
    - [ ] Callback receives hash arg with only `temperature:` `humdity:` `pressure:` keys.
    - [ ] Remove `[]` access
    - [ ] `#read` called on the sensor should update everything, including all sub-components
    - [ ] `#read_temperature` `#read_pressure` `#read_humidity` implemented for subcomponents as needed
    - [ ] Standardize handling of CRC failures

- [ ] I2C
  - [ ] `Perhipheral#i2c_read` should only take `num_bytes` as ordinal arg, and `register:` should be a keyword arg
  - [ ] Above change should apply to `I2C::Bus#read` and `Board#i2c_read` as well, swapping argument order and defaulting `register` to `nil`

- [ ] AnalogIO
  - [ ] Remove `AnalogIO::Sensor` to avoid confusion with the `Sensor` module. `AnalogIO::Input` is enough.
  - [ ] Make the smoothing array size on `AnalogIO::Input` configurable

- [ ] RotaryEncoder
  - [ ] Change pin names to default `a:` and `b:`, but still accept "clock", "data", "clk", "dat", "dt" through pre-initialize filter. `a:` is clock, `b:` is data.

- [ ] LED
  - [ ] RGB
    - [ ] Change `#write` to take 3 ordinal args (red, green, blue in that order) instead of an array.
    - [ ] Change `#color` so it doesn't handle an array, always color symbol. Use `#write` with `*array` instead.

- [ ] Motor
  - [ ] Rename `Motor::L298` to better represent the class of full bridge motor drivers
  - [ ] Class for continuous servos separate to positional
  - [ ] Class for electronic speed controllers with same PWM style. Maybe use continuous servo class?
  - [ ] Change `Stepper#cc` to `Stepper#ccw` for consistency

- [ ] Connection
  - [ ] Change module name back to `Transport` for clarity.

- [ ] Board
  - [ ] Change "micro_delay" to "micro_sleep" everywhere for consistency.

- [ ] CLI
  - [ ] Change the build target names to better represent the chip and manufacturer being supported:
    - atmega168 (stripped down)
    - atmega328 (full but add bit bang uart)
    - atmega (catch-all atmega with no bit bang uart)
    - atsam3x
    - atsamd21

## General
- Support all peripherals marked with a :heart: in [HARDWARE.md](../blob/master/HARDWARE.md)

## Examples
- Complete coverage of instance methods for each peripheral
- Diagrams for all examples
- Add more practical projects to the `examples/advanced` folder.
- [ ] Explain callbacks happen in one thread per Board. Don't stay long in them. Use other threads for long operations.

## Broken Hardware
- [ ] Fix OTA update for ESP32 platform. It compiles but doesn't work.
- [x] I2C on SAMD21 can be flaky. This is most likely a serial buffer problem, because the acknowledge limits are set too low. See the "Performance (Arduino) section below.

## Feature Improvement
- [ ] Use multiple hardware SPI and I2C interfaces on a board, specified by index, similar to how UART works
- [ ] Allow PWM frequency selection on boards that support it
- [ ] Handle open-drain input modes, like mruby gem
- [ ] Handle both pullup and pulldown resistors enabled at same time, like mruby gem
- [ ] Handle inverted logic for `Digital:IO` peripherals
- [ ] Reuse, or reimplement in Ruby, IR protocols from [Arduino-IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote) dependency. Don't include in sketch.
- [ ] Make register listeners in the sketch not send a message for every read, only changes, like digital listeners.
- [ ] Loading entire EEPROM for `EEPROM::BuiltIn` is slow. Make it lazy.
- [ ] ESP32 (original only) has input-only pins (34,35,36,39). They also have no pull resistors. Should prevent output on them. Also a general solution to handle other such cases?

## New Boards
- [ ] STM32 Support
  - The `mega` (default) firmware compiles and runs on the Nucleo 64 F446RE. Blinking LED from Ruby works
  - Need validation of all the other features
  - Some lower-end chips won't have enough flash storage. Need to reduce features in build.
  - Some lower-end chips won't have enough timers for IR and Servo libraries to coexist.
  - Need to figure out how to make pin maps for [arduino-yaml-board-maps](https://github.com/denko-rb/arduino-yaml-board-maps). Pinout diagrams with GPIO integers are available, but documentation and tutorials tend to prefer symbols in the `PA_0` style.
  - There are **A LOT** of variants

## New Interfaces
- [ ] MIDI support (doable in Ruby with existing UART support, and a Ruby MIDI gem?)
- [ ] CAN/TWAI support
- [ ] I2S support
- [ ] Bit banged implementation of I2C/Wire
- [ ] SD card and filesystem support

## New Transports
- [ ] HTTP
- [ ] MQTT :question:
- [ ] ESP-NOW for ESP32/8266 :question:
- [ ] Bluetooth Serial on ESP32 original or other classic Bluetooth boards :question:
- [ ] BLE :question:

## Performance (Ruby)
- [ ] Don't use `def some_method(options={})` pattern other than for initializers. Use keyword args instead.
- [ ] Peripherals storing state in Array or Hash should always make one in `#initialize` and keep modifying it. Especially important on mruby.
- [ ] Same as above, but with the object that gets passed to callbacks, unless it's a single numeric
- [ ] Use a 1-color C bitmap library to replace `Display::Canvas`
  - Will actually be usable in mruby
  - Will have more features out of the box

## Performance (Arduino)
- [x] I2C on the SAMD21 is slower than it should be. It runs at whatever clock speed is requested, but there are large gaps between each set of 32 bytes sent, regardless of clock. Maybe too much unneeded setup happening for each call?
- [x] Different boards have different size serial receive buffers. Write performance to the board is best when: the Transport in Ruby knows the buffer size, and tries to fill it, but the (physical) board is acknowledging every half buffer size bytes.
  - [x] Use macros in Arduino to change the acknowledgement threshold per board. Or set as part of pin map?
  - [x] Use macros in Arduino to tell the Ruby `Board` the full serial buffer size (probably within handshake)
  - [x] Ruby `Board` should tell its `Transport` the buffer size. Right now it's set with a constant.
  - [ ] This shouldn't apply to TCP. This type of flow control should probably be disabled totally for TCP.
  - [ ] Handle the error case where the acknowledge threshold in Arduino is higher than the total buffer size in Ruby. Can happen if handshake goes wrong. Ruby just stops sending data. Should Arduino send a keep-alive Rx acknowledgement every few seconds?
- [x] Similar to the Serial issue above, different boards have different I2C buffer sizes. Write performance is best when we use as much of it as possible.
  - [x] Use macros in Arduino to tell the Ruby `Board` what the I2C buffer size is
  - [x] Ruby `Board` sets its `#i2c_limit` to that value. Bus and Peripheral classes will use it.

## Ideas for Major Changes
- [ ] **Make all data transmission binary**
  - Right now, commands, pin numbers, and small pieces of data are ASCII, with larger data blocks (like SPI bytes) in binary. The receiving parser on each ends unescapes `\` and `\n`. `Dino::Message` escapes for PC->Board, and each function on the board handles its own escaping for Board->PC.

- [ ] **Let the board tell us which functions it implements**
  - This would allow better optimization on different hardware. For example, one board might implement a `parallel_write` function for 8 pins of an HD44780 LCD, packed into one byte, reducing transmission, but other boards can fall back to 8x `digital_write`.
  - This also gives better error messages in Ruby, since unimplemented commands won't fail silently.

- [ ] **Let the board tell us pin/peripheral symbols defined by the Arduino framework**
  - This would either replace or augment [arduino-yaml-board-maps](https://github.com/denko-rb/arduino-yaml-board-maps), and look something like:
    ```C
    #ifdef A0
      // Tell Ruby what integer pin "A0" maps to.
    #endif
    ```
  - This would also make it easier to check the number of usable I2C/SPI/UART etc, since the cores generally want to be compatible with libraries, so they standardize symbol definitions for those.
