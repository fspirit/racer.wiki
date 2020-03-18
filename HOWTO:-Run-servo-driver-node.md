From workspace dir:

- `colcon build --symlink-install --packages-select pca9685_servo_motor_driver`
- `. install/setup.bash`
- `ros2 run pca9685_servo_motor_driver pca9685_servo_motor_driver`

In new terminal, go to workspace dir, then:

- `source ~/ros2_eloquent/ros2-osx/setup.bash`
- `. install/setup.bash`
- `ros2 topic pub /actuators racer_msgs/Actuators '{throttle: 0.5, steering: 0.5}'`

Servo node outputs received and converted values.
