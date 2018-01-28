Welcome to the razor_imu_9dof wiki!

* `ls -l /dev|grep ttyACM` 
* `sudo cp razor_imu_9dof.rules /etc/udev/rules.d`   " razor_imu_9dof "
*  // serial port baud rate Razor_AHRS.ino #define OUTPUT__BAUD_RATE 57600

## Install and Configure ROS Package
1. Install dependencies:
`sudo apt-get install python-visual`
2. Download code:
  * `cd ~/catkin_ws/src/`
  * `git clone https://github.com/KristofRobot/razor_imu_9dof.git`
  * 如果已經先clone至自己的GitHub  `git clone https://github.com/josephchen5/razor_imu_9dof.git`
  * `cd ..`
  * `catkin_make`
## Install Arduino firmware
1. Open src/Razor_AHRS/Razor_AHRS.ino
2. Select your hardware here by uncommenting the right line in src/Razor_AHRS/Razor_AHRS.ino, e.g.

***
// HARDWARE OPTIONS
/*****************************************************************/
// Select your hardware here by uncommenting one line!
//#define HW__VERSION_CODE 10125 // SparkFun "9DOF Razor IMU" version "SEN-10125" (HMC5843 magnetometer)
//#define HW__VERSION_CODE 10736 // SparkFun "9DOF Razor IMU" version "SEN-10736" (HMC5883L magnetometer)
#define HW__VERSION_CODE 14001 // SparkFun "9DoF Razor IMU M0" version "SEN-14001"
//#define HW__VERSION_CODE 10183 // SparkFun "9DOF Sensor Stick" version "SEN-10183" (HMC5843 magnetometer)
//#define HW__VERSION_CODE 10321 // SparkFun "9DOF Sensor Stick" version "SEN-10321" (HMC5843 magnetometer)
//#define HW__VERSION_CODE 10724 // SparkFun "9DOF Sensor Stick" version "SEN-10724" (HMC5883L magnetometer)
***


## Sensor calibration Razor-AHRS Tutorial 
> https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/Tutorial

### Standard calibration
### Serial Monitor
1. bring up the Serial Monitor of Arduino under "Tools" → "Serial Monitor" 
2. Set it to 57600 baud
3. sending the string #oc
4. You should now see output like this: accel x,y,z (min/max) = -5.00/-1.00  25.00/29.00  225.00/232.00
### 感測器座標定義 
*  X axis 指向前方(pointing forward )
*  Y axis 指向右方(pointing to the right)
*  Z axis 指向下方(pointing down)

### Calibrating the accelerometer:
1. 將 X axis 指向下方(地心)， sending the string #oc 
2. 找到 accel x max ，必須緩慢的移動，因為 We only want pure gravity!
3. 找到 accel x max 後 在每個方向緩慢的移動，看看 x max 有沒有變化，然後紀錄 x max 數值

### Extended magnetometer calibration
1. install Processing https://processing.org/download/
2. 使用 Processing https://processing.org/tutorials/gettingstarted/
* `cd processing-xxxx`
* and run it:`./processing`
* 範例 `cd ~/Documents/processing-3.3.6` and run it: `./processing`
3. 