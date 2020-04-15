# Virtual Implementation
## 1. 3D MODELLING
### Subsystem 1: Firing Unit

![](https://user-images.githubusercontent.com/59957875/79371583-3a56fc80-7f72-11ea-9a37-b9e84e86a0c2.JPG)

### Subsystem 2: Firing Angle Adjusting Unit

![](https://user-images.githubusercontent.com/59957875/79371578-3925cf80-7f72-11ea-90cd-97a6c4174be4.JPG)

### Subsystem 3: Bot Moving Unit

![](https://user-images.githubusercontent.com/59957875/79371598-3dea8380-7f72-11ea-9b5e-0d46d50e4432.JPG)

### Entire Assembly

![](https://user-images.githubusercontent.com/59957875/79371590-3c20c000-7f72-11ea-845b-525eaf4d1c00.JPG)

## 2. Motor Sizing

### 1.Motor used in Striking the Striker

Vertical Force, F=mg

where mass, m=0.0141 Kg

acceleration due to gravity, g=9.8 m/s^2

therefore, F=0.1382 N

Torque, T=Fr

where perpendicular, r=4.572 cm

therefore T=0.6318 Kg-cm

safety factor=1.5

this implies, T=0.9478 Kg-cm

Therefore the rated rpm of geared DC motor at 12V will be **150 rpm** 

### 2. Motor used in Moving the Bot

Load Torque, T=FD/2n

Force, F=Fa+mg(sin(theta)+fcos(theta))

where, external applied force, Fa=2.205 N

total mass of load, m=1.5 Kg

diameter of pulley, D=2 cm

acceleration due to gravity, g=9.8 m/s^2

angle of inclination, theta= 0 radian

driving efficiency, n=0.9

coefficient of friction, f=0.15

therefore, T=4.9 Kg-cm

safety factor=1.5

this implies, T=7.35 Kg-cm

Therefore the rated rpm of geared DC motor at 12V will be **30 rpm** 

### 3. Motor used in Angle Adjustment

Vertical Force, F=mg

where mass, m=0.2123 Kg

acceleration due to gravity, g=9.8 m/s^2

therefore, F=2.0805 N

Torque, T=Fr

where perpendicular distance, r=7 cm

therefore, T=14.5635 Kg-cm

Therefore, the estimated torque of stepper motor is **14 Kg-cm** 

## 3. Zip Folder of Autodesk files

[ZIP FOLDER](https://github.com/P-Division-2019-2020-Even/Repo-05/files/4482968/github.zip)