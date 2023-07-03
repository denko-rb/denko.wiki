## General
- Support for all peripherals marked with a :heart: in [HARDWARE.md](../blob/master/HARDWARE.md)


## Breaking changes wanted in 0.14.0
- Temperature/Humidity/Pressure Sensors
  - Make them class-compatible with a standardized interface:
  - SI unit methods: `#temperature` `#humidity` `#pressure` in ºC, %RH and Pascals, return values from `@state`.
  - Auto-conversion methods: `#temperature_fahrenheit` `#temperature_kelvin` `#pressure_atm` `#pressure_bar`
  - Conversion methods are lazy.
  - Callback receives hash arg with only `temperature:` `humdity:` `pressure:` keys.
  - Remove `[]` access
  - `#read` called on the sensor should update everything, including all sub-components
  - `#read_temperature` `#read_pressure` `#read_humidity` implemented for subcomponents as needed
  - Standardize handling of CRC failures?

- I2C
  - `Perhipheral#i2c_read` should only take `num_bytes` as ordinal arg, and `register:` should be a keyword arg
  - Above change should apply to `I2C::Bus#read` and `Board#i2c_read` as well, swapping argument order and defaulting `register` to `nil`

- AnalogIO
  - Remove `AnalogIO::Sensor` to avoid confusion with the `Sensor` module. `AnalogIO::Input` is enough.
  - Make the smoothing array size on `AnalogIO::Input` configurable

- LED
  - RGB
    - Change `#write` to take 3 ordinal args (red, green, blue in that order) instead of an array.
    - Change `#color` so it doesn't handle an array, always color symbol. Use `#write` with `*array` instead.

- Motor
  - Rename `Motor::L298` to better represent the class of full bridge motor drivers
  - Class for continuous servos separate to positional
  - Class for electronic speed controllers with same PWM style. Maybe use continuous servo class?
  - Change `Stepper#cc` to `Stepper#ccw` for consistency








