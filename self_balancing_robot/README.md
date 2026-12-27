# Self-balancing robot

A basic Arduino robot project using an MPU6050 and PID-style control to drive two motors and balance. This is an older project; the sketch preserves its original tuning.

[Watch the self-balancing robot in action](https://youtube.com/shorts/hMH1nE2c_eM)

## How it works

The sketch reads accelerometer Y/Z and gyro X data from the MPU6050, combines angle estimates with a complementary filter, and calculates motor power in a Timer1 interrupt. The main loop sends the same power to both motors.

## Requirements

The sketch uses `Wire.h`, `I2Cdev.h` and `MPU6050.h`. It expects an MPU6050, a two-channel motor driver and two motors. The board model is not recorded here; the code uses AVR-style Timer1 registers, and pins 4 and 5 must support the motor PWM setup.

## Pin assignments

These are the values in the sketch, not a complete wiring diagram. Check them against your board and motor driver.

| Signal | Pin |
| --- | --- |
| Left motor PWM | 4 |
| Left motor direction | 2, 3 |
| Right motor PWM | 5 |
| Right motor direction | 6, 7 |
| Status LED | 13 |

`TRIGGER_PIN` 9 and `ECHO_PIN` 8 are defined but not used by the current control loop. Connect the MPU6050 via the board's I2C pins.

## Using the sketch

Open `self_balancing_robot.ino` in the Arduino IDE and select a compatible board and port. Install libraries providing `I2Cdev.h` and `MPU6050.h`, then verify the sketch before uploading. Keep the sketch in the matching `self_balancing_robot` folder.

The sketch contains fixed sensor offsets, PID gains and a target angle. Review wiring and motor direction, calibrate the sensor, and tune the values for the actual build. Test with the wheels clear of the ground first. The board model, wiring and current hardware behavior have not been verified in this repository.
