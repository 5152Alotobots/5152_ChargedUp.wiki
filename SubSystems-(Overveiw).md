# Introduction

This is a guide for subsytems and how they work! 

## Createing a new Subsystem 

Wpilib has a basic tool for creating new subsystems. All you need to do is...

1. Create the root folder of the subsystem (For nameing conventions of please visit the style guide)

2. Right click on the root folder (two fingers on a cromebook or linux based machine)

3. Select Create new class/command
![image](https://user-images.githubusercontent.com/93385295/223764456-4a8640af-4851-42d8-83e5-9c3c9877355a.png)

4. Select Subsystem **(New)**

5. Enter Name (Check style guide) 

**Heres what you will get**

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
***
