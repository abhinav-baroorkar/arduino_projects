# Arduino projects

A collection of Arduino robot sketches. Each project has its own folder, named to match its `.ino` sketch.

## Projects

### [Self-balancing robot](self_balancing_robot/)

An older, basic two-motor robot using an MPU6050 and PID-style control. The project README covers the sketch, pin assignments, requirements and a video.

### [Line follower obstacle](line_follower_obstacle/line_follower_obstacle.ino)

A sketch with two digital sensor inputs and motor-control routines. The checked-in file has no `setup()` or sensor-state declarations and uses `forward` as both a function and a mode flag. It needs repair and testing before it can compile or run.

## Using a sketch

Open the matching `.ino` file in Arduino IDE, select the appropriate board and port, and install any required libraries. Check the project's pin assignments and hardware against the sketch before uploading. Board and wiring details are not fully recorded here.
