This page provides step-by-step instructions on how to use the T'ena Sensor App.

# 1. Loading
When the user opens the app, the user will be greeted with a screen depicting the app's logo and slogan.

<p align="center"><img width="251" alt="Loading" src="https://user-images.githubusercontent.com/52586334/211232399-2c8162bd-6666-4443-a9a2-858f90e632ef.png"></p>

The user will not need to do anything during this time and should be taken to the next page after ~3 seconds.

# 2. Sign-In Methods
The user will be asked to sign in before using the app. They will have 4 options: _Sign In_, _Register_, _Register with Google_, and _Register with LinkedIn_.

<p align="center"><img width="252" alt="LogInOptions" src="https://user-images.githubusercontent.com/52586334/211232943-4dec3997-3a09-40e5-ab33-38d8bb7ae3e3.png"></p>

Each of the four options will have the following effects:

**Sign In** - The user will be taken to the Sign-In Page where they will be asked to enter their existing username and password.

**Register** - The user will be taken to the Register Page where they will be asked to enter a new username and password.

**Register with Google** - TO-DO; This option has not yet been implemented and will currently bypass the login if selected, taking the user directly to the Home Page.

**Register with LinkedIn** - TO-DO; This option has not yet been implemented and will currently bypass the login if selected, taking the user directly to the Home Page.

# 3. Sign-In Page
The user will be asked to enter their existing username and password.

<p align="center"><img width="253" alt="SignIn" src="https://user-images.githubusercontent.com/52586334/211233474-e2308a83-3cfc-4311-b810-2d79fa6ee155.png"></p>

Signing in has the following constraints:

* Account credentials are stored on Firebase, so an internet connection is required to sign in.
* Username field must not be empty and will display an error notification if entered.
* Password field must not be empty and will display an error notification if entered.
* If credentials do not exist, an error notification will be displayed.

TO-DO: _Forget Password_ has not yet been implemented and will do nothing if selected.

If sign-in is successful, user will be taken to the Home Page.

# 4. Register Page
The user will be asked to enter their desired username and a qualifying password.

<p align="center"><img width="251" alt="Register" src="https://user-images.githubusercontent.com/52586334/211243208-f1c70df0-4aee-4aba-a5dd-9390d1e69551.png"></p>

Registering has the following constraints:

* Account credentials are stored on Firebase, so an internet connection is required to register.
* Username field must not be empty and will display an error notification if entered.
* Password field must be at least 6 characters long and will display an error notification if fewer are entered.

If register is successful, credentials will be saved on Firebase and user will be taken to the Home Page.

# 5. Home Page
This is the main page where the user will interact with the T'ena Sensor.

Here the user shall connect to the sensor, calibrate the sensor, and perform exercises.

The app will also display whether or not a T'ena Sensor is currently connected to the app.

<p align="center"><img width="252" alt="ConnectToSensor" src="https://user-images.githubusercontent.com/52586334/211244637-01e39e18-22bf-4cfb-b732-7a5b30b79400.png"> <img width="247" alt="SensorConnected" src="https://user-images.githubusercontent.com/52586334/211245399-4ed3d5d0-7c1c-4e6d-a70c-99c967307736.png"></p>

The user can interact with the sensor by selecting the following buttons:

**Settings Button** - The user will be taken to the Device Selection Page where they will select a Bluetooth device to connect to.

**Sensor Button / Green Logo** - When selecting the sensor button, the app will connect to the most recent sensor it connected to, after which the button (left) will turn into the green logo (right). Clicking the button again will disconnect the sensor. If no sensor has been connected, the user will be taken to the Device Selection Page where they will select a Bluetooth device to connect to.

**Calibrate Sensor** - The user will be taken to the Sensor Calibration Page where they will calibrate the T'ena Sensor.

**Sensor Exercises** - The user will be taken to the Exercise Selection Page where they will select an exercise to perform and collect data for.

# 6 Device Selection
The user shall select which Bluetooth device they wish to connect to. Both the device's name and its MAC address will be displayed.

<p align="center"><img width="248" alt="SelectSensor" src="https://user-images.githubusercontent.com/52586334/211453090-d305b1be-d3d6-4d48-9ca1-0a1a11950b0a.png"></p>

The device must be paired before it will appear on this page.

After selecting a device, the app will attempt to establish a connection. If successful, the user will be taken back to the home page. 

The device information will also be stored on the device, so that the user can connect to it directly from the home page by clicking the sensor icon. Only the most recent device selected will be saved.

# 7 Sensor Calibration
Before performing any exercises with the sensor, the user should first calibrate the sensor to eliminate any inertial drift that the sensor may be exhibiting. While this step is optional, failing to calibrate the sensor may reduce the accuracy of collected data caused by an offset in IMU values.

The user will be required to keep the sensor still for a few seconds; First while the sensor is flat, then while it is on its side.

<p align="center"><img width="201" alt="FirstCalibration" src="https://user-images.githubusercontent.com/52586334/211455026-8b46c194-2bd7-4568-838f-4149b67bce8e.png"> <img width="200" alt="Calibration1InProgress" src="https://user-images.githubusercontent.com/52586334/211455048-19756295-04e7-4ab2-8c5a-86e4c6c24f29.png"> <img width="200" alt="SecondCalibration" src="https://user-images.githubusercontent.com/52586334/211455062-2e6748a8-fdf5-4117-ab68-e304834a887e.png"> <img width="201" alt="Calibration2InProgress" src="https://user-images.githubusercontent.com/52586334/211455084-72ea1fd9-7118-4113-8187-eec23c468a29.png"> <img width="198" alt="CalibrationSuccessful" src="https://user-images.githubusercontent.com/52586334/211455238-35e400f7-1f9c-4be0-b821-fd81080d25dd.png"></p>

If the sensor is moved during calibration, the user will be asked to retry that step.

After calibration is complete, the user will be taken back to the Home Page.

The user can perform this process again if they are still experiencing inertial drift. They must simply select _Calibrate Sensor_ on the Home Page to return to this page and perform calibration again.

# 8 Sensor Exercises
The user will be presented with a set of exercises they shall perform. The exercises can be completed in any order.

The exercises that must be completed are _Block Placing_, _Finger To Nose_, _Cup Drinking_, and _Rod Placing_.

<p align="center"><img width="251" alt="SelectExercise" src="https://user-images.githubusercontent.com/52586334/211460338-476b4608-8f0d-4f15-bced-ae652f1f9663.png"></p>

Selecting an exercise will bring up a set of instructions on what to do, after which, the user may begin performing trials for the selected exercise.

# 9 Performing the Trials
The user will need to perform 5 trials for the exercise they selected in the Sensor Exercises page.

First, the user will be required to keep their hand steady for 3 seconds before they will perform the exercise. 

After the timer is complete, the user can perform the exercise as described in the instructions. When the exercise is complete, the user shall select _Stop Data Collection_ to end the trial.

The app will display the progress that the user has made with the current exercise. The user can either select _Next Trial_ to repeat the exercise for another trial or they can return to the Exercise Selection page by selecting _Exit Exercise_.

<p align="center"><img width="251" alt="ExercisePending" src="https://user-images.githubusercontent.com/52586334/211461375-868a4103-b928-41c2-b28f-a312757307fc.png"> <img width="251" alt="ExerciseInProgress" src="https://user-images.githubusercontent.com/52586334/211461891-ea43acea-97e8-4d44-8056-37aeb2a9496a.png"> <img width="251" alt="TrialComplete" src="https://user-images.githubusercontent.com/52586334/211462024-8c696f05-f017-4428-a540-de837cacfa2d.png"> <img width="251" alt="ExerciseComplete" src="https://user-images.githubusercontent.com/52586334/211461949-b1d88326-04d0-4b8a-9e1c-cea73a1f0c89.png"></p>

Trial data will be sent to Amazon Web Services (AWS) where it will be processed (Lambda) then stored (S3 for raw data and RDS for extracted results). Nevertheless, data will also be stored to the device's local storage, so the user is not required to have an active Wi-Fi connection.

After 5 trials are complete, the app will notify the user that the current exercise is complete for the day. The user will be taken back to the exercise selection page.

After completing all exercises, the app will notify the user that all exercises are complete for the day. The user will be taken back to the home page.