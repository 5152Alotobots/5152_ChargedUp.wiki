# Introduction

This is a guide for subsystems and how they work! 

## Creating a new Subsystem 

Wpilib has a basic tool for creating new subsystems. All you need to do is...

1. Create the root folder of the subsystem (For naming conventions, please visit the style guide)

2. Right-click on the root folder (two fingers on a Chromebook or Linux based machine)

3. Select Create new class/command
![image](https://user-images.githubusercontent.com/93385295/223764456-4a8640af-4851-42d8-83e5-9c3c9877355a.png)

4. Select Subsystem **(New)**

5. Enter Name (Check style guide) 

**Here's what you will get 

```
// Copyright (c) FIRST and other WPILib contributors.
// Open Source Software; you can modify and/or share it under the terms of
// the WPILib BSD license file in the root directory of this project.

package frc.robot.ChargedUp.Arm;

import edu.wpi.first.wpilibj2.command.SubsystemBase;

public class <YOUR SUBSYSTEM NAME> extends SubsystemBase {
  /** Creates a new <YOUR SUBSYSTEM NAME>. */
  public <YOUR SUBSYSTEM NAME>() {}

  @Override
  public void periodic() {
    // This method will be called once per scheduler run
  }
}
```

## Parts of the Subsystem

### 1. Package && Imports 

**Package**
At the beginning of every java file, there is a package that will be the directory of the file to learn more about packages, [Click Here](https://www.w3schools.com/java/java_packages.asp) 

**Imports** 
Any external libraries you need will need to be imported in order for you to use them. In the subsystem we just created, you can see we have one import ``import edu.wpi.first.wpilibj2.command.SubsystemBase;``

Here's an example of some imports in the mecanum drive Subsystem 

```
import com.ctre.phoenix.motorcontrol.can.WPI_VictorSPX;
import edu.wpi.first.math.controller.PIDController;
import edu.wpi.first.math.geometry.Translation2d;
import edu.wpi.first.math.kinematics.MecanumDriveKinematics;
import edu.wpi.first.math.kinematics.MecanumDriveMotorVoltages;
import edu.wpi.first.wpilibj.drive.MecanumDrive;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Library.Gyroscopes.Pigeon2.SubSys_PigeonGyro;
```

### 2. Subsystem class

```
public class <YOUR SUBSYSTEM NAME> extends Subsystem Base {}
```
All the code for the subsystem will go in the subsystem class. You can learn more about classes [Here](https://www.w3schools.com/java/java_classes.asp) and maybe even [Java Inheritance ](https://www.w3schools.com/java/java_inheritance.asp) could be helpful

### 3. The constructor 

```
  /** Creates a new <YOUR SUBSYSTEM NAME>. */
  public <YOUR SUBSYSTEM NAME>() {
  }
```
In the constructor you will set up motors and other initiation "Things" this is also where you will pass in parameters for the class. Strongly I recommend you [Click Here](https://www.w3schools.com/java/java_constructors.asp) for more info. 

### 4. Periodic function

``` 
  @Override
  public void periodic() {
    // This method will be called once per scheduler run
  }
}
```
The periodic function will run every 200ms. If you need to update the value of a sensor constantly, use this function.



