The [DriveTrain](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java) subsystem does...


#Methods
* *DriveTrain*.[initDefaultCommand](#initdefaultcommand) - Initialize default command
* *DriveTrain*.[getGyroAngle](#getgyroangle) - Returns the gyro angle
* *DriveTrain*.[getNormalAngle](#getnormalangle) - Returns the normalized gyro angle
* *DriveTrain*.[resetGyro](#resetgyro) - Reset the gyro
* *DriveTrain*.[getPID](#getpid) - Returns a normalized angle value
* *DriveTrain*.[stop](#stop) -
* *DriveTrain*.[arcadeDrive](#arcadedrive) -
* *DriveTrain*.[maxSpeed](#maxspeed) -
* *DriveTrain*.[arcadeDriveScaled](#arcadedrivescaled) -
* *DriveTrain*.[getTurningConstant](#getturningconstant) -

# Usage
<a name="initdefaultcommand" href="#initdefaultcommand">#</a> public void <b>initDefaultCommand</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Initializes the default command of the *DriveTrain* to CheezyDrive.

<a name="getgyroangle" href="#getgyroangle">#</a> public double <b>getGyroAngle</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Returns the raw *AHRS* angle data

<a name="getnormalangle" href="#getnormalangle">#</a> public double <b>getNormalAngle</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Returns a 1 normalized angle from the raw *AHRS* angle data

<a name="resetgyro" href="#resetgyro">#</a> public void <b>resetGyro</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Reset the gyro raw data to 0 (zero)

<a name="getpid" href="#getpid">#</a> public double <b>getpid</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Returns a normalized angle value. The value will be 0 (zero) when facing the same direction as the last gyro reset, referred to as initial heading. The value will be 1 when 180 degrees from the initial heading. The returned sign will tell you if the yaw is left or right from the initial heading. The values 1 and -1 are functionally equivalent.

<a name="stop" href="#stop">#</a> public void <b>stop</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Description...

<a name="arcadedrive" href="#arcadedrive">#</a> public void <b>arcadeDrive</b>(*Joystick*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")  
&nbsp;&nbsp;&nbsp;public void <b>arcadeDrive</b>(*x*, *y*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Description...

<a name="maxspeed" href="#maxspeed">#</a> public double <b>maxSpeed</b>(*speed*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Returns the greater of 0.8 or the value *speed*.

<a name="arcadedrivescaled" href="#arcadedrivescaled">#</a> public void <b>arcadeDriveScaled</b>(*Joystick*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")  
&nbsp;&nbsp;&nbsp;public void <b>arcadeDriveScaled</b>(*Joystick*, *scalar*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")  
&nbsp;&nbsp;&nbsp;public void <b>arcadeDriveScaled</b>(*x*, *y*, *scalar*) [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

If *x* and *y* are specified, calls **arcadeDrive** passing the values (*x* * *scalar*) and (*y* * *scalar*).

If a *Joystick* is specified, calls itself passing the *x* and *y* values from the *Joystick* along with the *scalar*. If no *scalar* is specified, it will default to a *scalar* value of 1.0

<a name="getturningconstant" href="#getturningconstant">#</a> public double <b>getTurningConstant</b>() [<>](https://github.com/FRC79/CK_20/blob/master/src/org/usfirst/frc/team79/robot/subsystems/DriveTrain.java "Source")

Description...

# Dependencies
Include any dependencies here. This will include things such as required changes to other files, e.g. RobotMap, robot, CommandBase, etc.

# Known Issues
Describe known issues/workarounds with the subsystem.