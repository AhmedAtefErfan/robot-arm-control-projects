# Robot Arm Control Projects

Two robot-arm projects built with a Model-Based Design workflow: mechanical design in **SolidWorks**, multibody dynamics in **Simscape Multibody**, and control in **MATLAB / Simulink** — from a 2-DOF arm with trajectory tracking to a 6-DOF arm with Arduino interfacing.

![6-DOF robot arm simulation](02-6dof-robot-arm-arduino-simulink/simulation.gif)

## Projects

### 01 — 2-DOF Robot Arm: Modeling, Kinematics & PID Trajectory Tracking

A two-link planar robot arm designed in SolidWorks and imported into Simscape Multibody. The Simulink model includes:

- Forward and inverse kinematics subsystems
- A desired-trajectory generator for the end effector
- Two PID controllers (one per joint) closing the loop on joint angles
- XY plots comparing desired and actual end-effector paths

![2-DOF Simulink model](01-2dof-robot-arm/Simulink%20Model.jpg)

### 02 — 6-DOF Robot Arm: Simscape Model & Arduino Control via Simulink

A six-degree-of-freedom robot arm (base + six links) designed in SolidWorks, exported through Simscape Multibody Link, and controlled from Simulink with Arduino hardware interfacing blocks. The package includes the full SolidWorks parts and assembly, STEP geometry for every link, the Simscape model, and a simulation animation.

| Simscape model | Simulink model |
|---|---|
| ![Simscape model](02-6dof-robot-arm-arduino-simulink/Simscape%20Model.png) | ![Simulink model](02-6dof-robot-arm-arduino-simulink/Simulink%20Model.png) |

## Tools

- **SolidWorks** — part and assembly design
- **Simscape Multibody Link** — CAD export to Simscape (XML + STEP)
- **MATLAB / Simulink** — kinematics, PID control, trajectory generation
- **Simscape Multibody** — rigid-body dynamics simulation
- **Arduino + Simulink Support Package for Arduino Hardware** — hardware interfacing for the 6-DOF arm

## Repository structure

```text
robot-arm-control-projects/
├── 01-2dof-robot-arm/
│   ├── TWO_link_ROBOTIC_ARrM_ASSEMBLY.slx          # Simulink + Simscape model
│   ├── TWO_link_ROBOTIC_ARrM_ASSEMBLY_DataFile1.m  # Simscape model data (smiData)
│   ├── TWO_link_ROBOTIC_ARrM_ASSEMBLY.xml          # Multibody Link export
│   ├── TWO_link_ROBOTIC_ARrM_ASSEMBLY_1.SLDASM     # SolidWorks assembly
│   ├── *.SLDPRT                                    # SolidWorks parts
│   ├── *_Default_sldprt.STEP                       # STEP geometry used by Simscape
│   └── Simulink Model.jpg / robot arm.png          # Model screenshots
└── 02-6dof-robot-arm-arduino-simulink/
    ├── SEX_DOF_ROBOT_ARM_ASSEMBLY.slx              # Simulink + Simscape + Arduino model
    ├── SEX_DOF_ROBOT_ARM_ASSEMBLY_DataFile.m       # Simscape model data (smiData)
    ├── SEX_DOF_ROBOT_ARM_ASSEMBLY.xml              # Multibody Link export
    ├── *_Default_sldprt.STEP                       # STEP geometry (base + link1–link6)
    ├── solidworks-design/                          # SolidWorks parts + assembly
    └── simulation.gif / *.png                      # Simulation animation & screenshots
```

> Note: some original model file names are kept exactly as exported, because the `.slx` models reference their DataFile and STEP files by name. Renaming them would break those references.

## How to run

Requirements: MATLAB with Simulink and Simscape Multibody. SolidWorks is only needed to edit the CAD. The 6-DOF Arduino part additionally needs the Simulink Support Package for Arduino Hardware.

**2-DOF arm**

1. Open MATLAB and set the current folder to `01-2dof-robot-arm/`.
2. Open `TWO_link_ROBOTIC_ARrM_ASSEMBLY.slx`. The model loads its data from `TWO_link_ROBOTIC_ARrM_ASSEMBLY_DataFile1.m` in the same folder — keep the `.slx`, DataFile, and STEP files together.
3. Run the simulation and watch the Mechanics Explorer animation and the XY trajectory plots.

**6-DOF arm**

1. Open MATLAB and set the current folder to `02-6dof-robot-arm-arduino-simulink/`.
2. Open `SEX_DOF_ROBOT_ARM_ASSEMBLY.slx` (its DataFile and STEP files must stay in the same folder).
3. Run the simulation to see the arm move in Mechanics Explorer.
4. For Arduino hardware: connect the board, check the board type and COM port in the model's Arduino blocks and hardware settings, then deploy from Simulink. Verify wiring, servo power, and joint limits on your own hardware before running — do not power servos from the Arduino 5 V pin.

## Simulation note

These projects are presented as **simulation and model-based design work**. The GIF and screenshots come from the Simscape/Simulink models in this repository. The 6-DOF model contains Arduino interfacing blocks, but this repository does not include hardware test logs or measured hardware results, so no hardware performance is claimed here.

## Author

**Ahmed Atef Erfan** — Mechatronics / Robotics Engineering

- GitHub: [@AhmedAtefErfan](https://github.com/AhmedAtefErfan)
