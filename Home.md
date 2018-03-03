Welcome to the razor_imu_9dof wiki!

* `ls -l /dev|grep ttyACM` 
* `sudo chmod a+rw /dev/ttyACM0`
* `sudo cp razor_imu_9dof.rules /etc/udev/rules.d`   " razor_imu_9dof "
*  // serial port baud rate Razor_AHRS.ino #define OUTPUT__BAUD_RATE 57600
### Processing 3.3.6 程式修改
* 原來 String portName = Serial.list()[SERIAL_PORT_NUM];
* 修改為 String portName = "/dev/ttyUSB2";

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
1. (**Tools > Board > Boards Manager…**), then find an entry for **Arduino SAMD Boards (32-bits ARM Cortex-M0+)**   **1.6.12**
2. (**File > Preferences**). Then find the Additional Board Manager URLs text box, and paste the below link in:
`https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json`
3. **Board Manager** menu. You should be able to find a new entry for **SparkFun SAMD Boards**.  **1.3.2**

4. Installing an Arduino Library
use an updated version of SparkFun_MPU-9250-DMP_Arduino_Library from https://github.com/lebarsfa/SparkFun_MPU-9250-DMP_Arduino_Library
"Sketch" → "Manage Libraries…" → "Add .ZIP Library"  
1. Open src/Razor_AHRS/Razor_AHRS.ino
3. Select your hardware here by uncommenting the right line in src/Razor_AHRS/Razor_AHRS.ino, e.g.
4. 使用SEN-10736 時選擇 "Arduino Pro or Pro Mini" and select "ATMega 328 (3.3V, 8Mhz)"
// HARDWARE OPTIONS
/*****************************************************************/
// Select your hardware here by uncommenting one line!
//#define HW__VERSION_CODE 10125 // SparkFun "9DOF Razor IMU" version "SEN-10125" (HMC5843 magnetometer)
* #define HW__VERSION_CODE 10736 // SparkFun "9DOF Razor IMU" version "SEN-10736" (HMC5883L magnetometer)
* #define HW__VERSION_CODE 14001 // SparkFun "9DoF Razor IMU M0" version "SEN-14001"
//#define HW__VERSION_CODE 10183 // SparkFun "9DOF Sensor Stick" version "SEN-10183" (HMC5843 magnetometer)
//#define HW__VERSION_CODE 10321 // SparkFun "9DOF Sensor Stick" version "SEN-10321" (HMC5843 magnetometer)
//#define HW__VERSION_CODE 10724 // SparkFun "9DOF Sensor Stick" version "SEN-10724" (HMC5883L magnetometer)
* 當Arduino產生錯誤訊息時可以試試  `sudo chmod a+rw /dev/ttyACM0` 應該就會燒錄成功了

## using Processing.
* in Processing:
* 範例 `cd ~/Documents/processing-3.3.6` and run it: `./processing`


File open
Processing/Razor_AHRS_test/Razor_AHRS_test.pde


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
3. 幫Processin 安裝 ejml lib
下載  https://code.google.com/archive/p/efficient-java-matrix-library/downloads
下載 ejml-0.24.jar
改檔名 ejml-0.24.jar " → "EJML.jar"
放到 Processin Libraries
"sketchbook" → "libraries" → "EJML" → "library"→ "EJML.jar" 

### Calibrating the gyroscope:
sending the string #oc
Send #on
## Configure
> `roscd razor_imu_9dof/config`
> `cp razor.yaml my_razor.yaml`
## Launch
* Publisher and 3D visualization:
> `roslaunch razor_imu_9dof razor-pub-and-display.launch`
* Publisher only:
> `roslaunch razor_imu_9dof razor-pub.launch`
* Publisher only with diagnostics:
> `roslaunch razor_imu_9dof razor-pub-diags.launch`
* 3D visualization only:
> `roslaunch razor_imu_9dof razor-display.launch`


* my_razor_SEN_10736.yaml

## USB port
port: /dev/ttyUSB2


##### Calibration ####
### accelerometer
accel_x_min: -291.00
accel_x_max: 280.00
accel_y_min: -260.00
accel_y_max: 296.00
accel_z_min: -322.00
accel_z_max: 241.00

### magnetometer
# standard calibration
magn_x_min: -731.00
magn_x_max: 844.00
magn_y_min: -771.52
magn_y_max: 825.00
magn_z_min: -764.00
magn_z_max: 755.00

# extended calibration
calibration_magn_use_extended: true
magn_ellipsoid_center: [93.7352, 19.6168, -8.21720]
magn_ellipsoid_transform: [[0.913161, 0.0116277, 0.00383255], [0.0116277, 0.924952, 0.0218212], [0.00383255, 0.0218212, 0.993043]]

# AHRS to robot calibration
imu_yaw_calibration: 0.0

### gyroscope
gyro_average_offset_x: 41.85
gyro_average_offset_y: 56.59
gyro_average_offset_z: -3.55