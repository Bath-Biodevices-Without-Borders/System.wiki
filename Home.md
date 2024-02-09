# System Design Wiki

## <a name="_toc158379025"></a>**Abstract**

This document describes the system code design criteria for a device that can measure and communicate the quality of water using various sensors. It provides a detailed specification of the code requirements, the current state of the code, and the method for contributing to the codebase. It also explains how to use AT commands to control the Bluetooth module settings and how to transmit sensor readings and other data to a mobile app via Bluetooth. The document is intended for system developer team who want to improve or adapt the code for the device.

## <a name="_toc158379026"></a>**Contents**

[**ABSTRACT**](#_toc158379025)

[**CONTENTS**](#_toc158379026)

[**INTRODUCTION**](#_toc158379027)

[**SPECIFICATION**](#_toc158379028)

[**CONTRIBUTE**](#_toc158379029)

[**CURRENT STATE**](#_toc158379030)

[**Introduction**](#_toc158379031)

[**Method**](#_toc158379032)

[**AT Commands**](#_toc158379033)

[**APPENDIX**](#_toc158379034)

[**Receive Bluetooth Message**](#_toc158379035)

[**GPS Info**](#_toc158379036)

[**Find Common Stable Index**](#_toc158379037)

[**Is Safe**](#_toc158379038)

[**Transmit Bluetooth Message**](#_toc158379039)

## <a name="_toc158379027"></a>**Introduction**

The purpose of this project is to design and implement a device that can measure the quality of water and communicate with a mobile app. The device consists of several sensors that can detect various parameters of water, such as pH, turbidity, temperature, and conductivity and should use these parameters to identify whether the water is safe to drink. The result should be displayed on to an LED and all the data collected should be transmitted to a connected mobile app.

This document gives a detailed description of the current state of the system code along with a specification that the code needs to meet. For a list of tasks that need to be completed to the current code, please see: <https://github.com/orgs/Bath-Biodevices-Without-Borders/projects/4>. Or see the project selection on the Biodevices Without Borders GitHub page.

## <a name="_toc158379028"></a>**Specification**

The code can be improved upon, adapted, or completely rebuilt. Whatever the method, the code needs to meet the following requirements:

1. The device needs to be able to take accurate readings from each connected sensor.
2. The device should only take a reading when told by the user pressing the start button the on the device or the app.
3. The device needs to be able to connect to the mobile via Bluetooth.
4. The user should be able to connect and disconnect the Bluetooth connection when they wish.
5. The device should prevent false positives from occurring by determining the sensors are in water for the whole duration a reading is being conducted.
6. The device needs to be aware of the current Bluetooth connection status in case of sudden disconnections.
7. The device should be able to send all readings, GPS data, and any other relevant information to the mobile app.
8. The device should be able to connect to GPS to acquire the latitude, longitude, date, and time of the devices current position.
9. The LED should emit a green light if the water is safe to drink, a red light if the water is not safe to drink, and flashing yellow light if something is wrong.
10. There should be a dedicated blue LED which should be off if there is no Bluetooth connection, flashing blue whilst in pairing, and constant blue if a successful Bluetooth connection has been made.

## <a name="_toc158379029"></a>**Contribute**

To contribute to the codebase, one must follow a set of rules. Before making amendments, please look at the projects or issue tab in the GitHub repository. The projects tab will list a series of projects relating to the codebase. Each project will have a list of tasks with the following attributes:

- **Priority -** How important the task is (P0, P1, P2, P3 where P0 is the highest priority)
- **Status -** This is the work status of the tasks. It can have the following values:
  - **Pending -** The task is waiting on other tasks to be completed first.
  - **Backlog -** The task hasn't been started.
  - **Ready -** The task is ready to be picked up.
  - **In Progress -** The task is actively being worked on.
  - **In Review -** The task is in review.
  - **Done -** The task has been completed.
- **Size -** The size of the task; usually estimated time duration to complete the task. i.e., small tasks may be quick to complete whilst large tasks may take a week or longer.
- **Assignees -** Who has been assigned to complete this task.
- **Title -** The title of the task.

All tasks have an in-depth description of what is required to complete the task. You can view this by clicking on the task which will open a side panel with all the details relating the task.

Once you have picked a task you wish to complete, fork the repository. This will create a copy of the repository but store it in your GitHub account.

***You must fork the repository.***

Once you have forked the repository, you can then clone your copy into your computer and get to work completing the task on your chosen IDE. Some tasks may only require one commit, some may require multiple. Some may even require branching. This is totally up to you, but you must commit your progress once you have reached certain milestones (i.e., implementing a function, adding a working button, documenting code).

***You must commit regularly.***

Once you have completed the task, you may push (or sync) your local commit history and your files to your GitHub fork. Then, you may go to your fork on GitHub and click 'contribute'.

This will open a pull request to merge your changes to the main Biodevices Without Borders repository. Here, you must give your pull request a title (usually, the task you have completed) and a brief description of the changes you have made and how they have met the task requirements. We are not looking for an essay, just something short, concise, and understandable. Once you have requested, you can link the pull request to the task you wanted to complete and fill in any other information you believe in necessary.

Once you create a pull request, it will not be merged into the main repository until one of the GitHub organization owners (usually the lead software developer) has approved the merge. This will involve investigating whether all the test's pass, that you have completed the tasks, documented correctly, and not damaged any other features in the process. They may post comments/messages to the pull request asking for extra details about the changes you have made.

If the pull request is denied, the reviewers will leave you a list of changes that you need to make for the pull request to be approved. Make those changes to your fork, commit the changes, push/sync, then open another pull request.

If the pull request is approved, you changes will have been merged to the main branch and you can delete your fork.

***You cannot make another fork of the same repository without deleting the first fork.***

## <a name="_toc158379030"></a>**Current State**

### <a name="_toc158379031"></a>**Introduction**

The code works by performing a list of checks (i.e., checking if the device is in water, checking that there is a Bluetooth connection between the device and the app, checking if the start button on the device or the app has been pressed).

Once each check has passed, the program reads finds the latitude, longitude, and UTC time and date of the user's current location using the GPS module. The program then reads the pin values of each sensor x number of times with a time interval between each reading of Tp. Each reading is stored in an array of floats corresponding to each sensor. Once x number of readings have been taken, the program then calculates whether the water is safe to drink and changes the LED light on the device accordingly. All the data read (i.e., sensor readings, GPS readings, and other necessary data) is concatenated together in the style of a CSV file and transmitted to the app via Bluetooth.

Memory is then freed up, variables reset to their initial values, and the whole process is ready to be repeated.

### <a name="_toc158379032"></a>**Method**

The program is split into six parts:

- **Constants -** In this section, all the pins are defined along with creation of the serial ports for the Bluetooth and GPS modules.
- **Setup -** Runs when the device is initially powered on. Is responsible for setting the initial value of all the pins, defining whether they are input or output, a setting the baud rate for the serial ports.
- **Loop -** This is the function that loops continuously until the device is powered off. This checks if the devices are connected to the app via Bluetooth, checks if the start button on the device or the app has been pressed. If so, checks if the device is in the water. If so, takes the reading and resets all the variables ready to repeat the process.
- **Output -** Responsible for outputting the readings to the LED and to transmit them to the app. This section is also responsible for establishing a Bluetooth connection with the app and getting relevant information from the GPS module.
- **Main -** Responsible for taking a reading, finding the index where all the readings stabilize, and determines whether the water is safe to drink.
- **Sensors -** All of the functions that translate the voltage readings from each sensor to the actual sensor measurement.

First part of the program initializes various pins used for different components in the project. It defines constants for the pins used for Bluetooth communication, LEDs, GPS, start button, water sensor, conductivity sensor, and turbidity sensor.

NOTE: You need to define the pins for extra sensors here.

Here's a breakdown of what each part does:

- Bluetooth Pins:
  - `bleRxPin` is defined as pin `2`, which is used for receiving data from the Bluetooth module.
  - `bleTxPin` is defined as pin `3`, which is used for transmitting data to the Bluetooth module.
- LED Pins:
  - `greenLEDPin` is defined as pin `4`, which is used for the green LED.
  - `blueLEDPin` is defined as pin `5`, which is used for the blue LED.
  - `redLEDPin` is defined as pin `6`, which is used for the red LED.
- GPS Pins:
  - `gpsEnPin` is defined as pin `7`, which is used to enable the GPS module.
  - `gpsRxPin` is defined as pin `8`, which is used for receiving data from the GPS module.
  - `gpsTxPin` is defined as pin `9`, which is used for transmitting data to the GPS module.
- Start Button Pin:
  - `startBtnPin` is defined as pin `10`, which is used for the start button.
- Depth Sensor:
  - `WATER_SENSOR` is defined as pin `11`, which is used for the water sensor.
  - `ONE_WIRE_BUS` is defined as pin `12`, which is used for the one-wire bus communication with the temperature sensor.
- Conductivity Sensor Pins:
  - `condPin1` is defined as analogue pin `A0`, which is used for the conductivity sensor.
  - `condTempPin1` is defined as analogue pin `A1`, which is used for the temperature sensor of the conductivity sensor.
  - `condTempPin2` is defined as analogue pin `A2`, which is used for the second temperature sensor of the conductivity sensor.
  - `condPin1` is defined as analogue pin `A3`, which is used for the second conductivity sensor.
- Turbidity Sensor Pin:
  - `turbPin` is defined as analogue pin `A4`, which is used for the turbidity sensor.

After defining the pin constants, the code initializes some variables and objects. For example, `ledStartTime` is initialized to 0, `bluetoothEnabled` is initialized to 0, and `SoftwareSerial` objects are created for Bluetooth and GPS communication using the defined pins.

Additionally, the code initializes the one-wire bus for the temperature sensor using the `OneWire` library and creates a `DallasTemperature` object for temperature sensing using the one-wire bus.

```c
void setup() {
  pinMode(redLEDPin, OUTPUT);
  pinMode(greenLEDPin, OUTPUT);
  pinMode(blueLEDPin, OUTPUT);
  digitalWrite(greenLEDPin, LOW);
  digitalWrite(redLEDPin, LOW);
  digitalWrite(blueLEDPin, LOW);

  pinMode(condPin1, INPUT);
  pinMode(condTempPin1, INPUT);
  pinMode(condTempPin2, INPUT);
  pinMode(condPin1, INPUT);

  pinMode(turbPin, INPUT);

  pinMode(startBtnPin, INPUT);

  pinMode(WATER_SENSOR, INPUT);

  Serial.begin (9600);
  tempSensor.begin();
  gpsSerial.begin(9600);
  bleSerial.begin(9600);
};
```

<a name="_mon_1767976549"></a>Next, the `setup()` function is run on start-up. In this `setup()` function, several things are being initialized:

1. **LED Pins:** The code sets the pins for the red, green, and blue LEDs as outputs using the `pinMode()` function. This means that these pins will be used to send signals to the LEDs to control their behaviour. Additionally, the code sets the initial state of these pins to LOW using the `digitalWrite()` function, which turns off the LEDs initially.
2. **Conductivity Sensor Pins:** The code initializes the pins used for the conductivity sensor by setting them as inputs using the `pinMode()` function. These pins will be used to read the conductivity sensor's data.
3. **Turbidity Sensor Pin:** The code initializes the pin used for the turbidity sensor by setting it as an input using the `pinMode()` function. This pin will be used to read the turbidity sensor's data.
4. **Start Button Pin:** The code initializes the pin used for the start button by setting it as an input using the `pinMode()` function. This pin will be used to detect when the start button is pressed.
5. **Depth Sensor Pin:** The code initializes the pin used for the depth sensor by setting it as an input using the `pinMode()` function. This pin will be used to read the depth sensor's data.
6. **Serial Communication:** The code sets the baud rate for serial communication to 9600 using the `Serial.begin()` function. This sets up the communication between the Arduino board and the computer at a specific data transfer rate.
7. **Additional Initializations:** The code also includes additional initializations for other sensors or devices, such as a temperature sensor (`tempSensor.begin()`), a GPS module (`gpsSerial.begin(9600)`), and a Bluetooth module (`bleSerial.begin(9600)`).

Overall, the `setup()` function is responsible for initializing the pins and setting up the necessary configurations for the various components used in the Arduino project.

```c
void loop() {
  int startBtnState = digitalRead(startBtnPin);
  bluetoothEnabled = receiveBluetoothMessage();
  if (bluetoothEnabled || startBtnState == HIGH) {
    if (inWater()) {
      Serial.println("takeReading");
      takeReading();
      bluetoothEnabled = 0;
      startBtnState = 0;
      ledStartTime = millis();
    } else {
      Serial.println("Not in water");
    }
  }
  if (millis() > (ledStartTime + 5000)) {
    setRgbLedColor(0, 0, 0);
  }
}
```

<a name="_mon_1767976613"></a>The `loop()` function is the main function in an Arduino sketch that runs continuously after the `setup()` function finishes. In this code, the `loop()` function is used to continuously check the state of the start button and whether the Bluetooth connection is enabled.

The `digitalRead(startBtnPin)` function reads the state of the start button. If the button is pressed, it returns `HIGH`; otherwise, it returns `LOW`. The `receiveBluetoothMessage()` function checks if there is a Bluetooth message available and if the message is `"takeReading"`, it returns 1, indicating that a Bluetooth connection between the device and the app has been established[^1] and that the app is ready to receive data[^2].

If either the start button is pressed or the Bluetooth connection is enabled, the code checks if the depth sensor is in water by calling the `inWater()` function. If the sensor is in water, the `takeReading()` function is called to take readings from various sensors and transmit the readings to a mobile app. After taking the readings, the `bluetoothEnabled` and `startBtnState` variables are reset to 0 to prevent continuous readings, and the ledStartTime variable is set to the current time in milliseconds.

Finally, if more than 5 seconds have passed since the LED was turned on (as tracked by the `ledStartTime` variable), the LED is turned off by calling the `setRgbLedColor(0, 0, 0)` function.

```c
void takeReading() {
  int numOfReadings = 20;
  float *chl = (float*)calloc(numOfReadings, sizeof(float));
  float *cond = (float*)calloc(numOfReadings, sizeof(float));
  float *flu = (float*)calloc(numOfReadings, sizeof(float));
  float *nit = (float*)calloc(numOfReadings, sizeof(float));
  float *pH = (float*)calloc(numOfReadings, sizeof(float));
  float *turb = (float*)calloc(numOfReadings, sizeof(float));
  unsigned long *t = (unsigned long*)calloc(numOfReadings, sizeof(unsigned long));
  float latitude, longitude;
  unsigned long date, time;
  gpsInfo(gps, &latitude, &longitude, &date, &time);
  int timeInterval = 100;
  unsigned long prevTime = millis();
  int index = 0;
  while(index < numOfReadings) {
    unsigned long currentTime = millis();
    if (currentTime > (prevTime + timeInterval)) {
      prevTime += timeInterval;
      chl[index] = readChl();
      cond[index] = readCond();
      flu[index] = readFlu();
      nit[index] = readNit();
      pH[index] = readpH();
      turb[index] = readTurb(numOfReadings);
      t[index] = timeInterval * index;
      index++;
    }
  }
  int stableIndex = 0;
  int safe = isSafe(stableIndex, numOfReadings, chl, cond, flu, nit, pH, turb);
  changeLEDColor(safe);
  transmitBluetoothMessage(stableIndex, numOfReadings, safe, latitude, longitude, date, time, chl, cond, flu, nit, pH, turb, t);
  free(chl);
  free(cond);
  free(flu);
  free(nit);
  free(pH);
  free(turb);
  free(t);
}
```

<a name="_mon_1767976730"></a>The `takeReading()` function is designed to take readings from various sensors, determine whether the water is safe based on these readings, change the color of an RGB LED based on the safety of the water, and transmit the readings to a mobile app.

The function begins by defining the number of readings to take (`numOfReadings`) and initializing arrays to store the readings for each sensor. The `calloc()` function is used to allocate memory for these arrays. It also initializes an array to store the time of each reading.

Next, the function gets the latitude, longitude, date, and time from the GPS using the `gpsInfo()` function and stores these values in the corresponding variables[^3].

The `takeReading()` function then defines the time interval between each reading (`timeInterval`) and initializes a variable (`prevTime`) to store the previous time a reading was taken.

The function then enters a while loop that continues until the specified number of readings have been taken. In each iteration of the loop, the function checks if the current time is greater than the previous time plus the time interval. If it is, the function takes a reading from each sensor using the corresponding `readX()` function (where X is the name of a sensor), stores the reading in the corresponding array, and increments the index.

The function then finds the index of the first stable reading. This is necessary because when a sensor is first placed in the water, the readings may change rapidly until they stabilize[^4]. The function only wants to use the stable readings to determine whether the water is safe.

The function then checks if the water is safe using the `isSafe()` function and changes the color of the RGB LED using the `changeLEDColor()` function[^5].

The function then transmits the readings to the mobile app using the `transmitBluetoothMessage()` function[^6].

Finally, the function frees the memory used by the arrays using the `free()` function. This is important to prevent memory leaks, which can cause the program to run out of memory over time.

### <a name="_toc158379033"></a>**AT Commands**

AT commands are a set of instructions used to control modems. AT is the abbreviation of Attention. These commands come from the Hayes command set and are a specific command language originally developed for the Hayes Smartmodem 300 baud modem in the early 1980s.

AT commands are used to perform various functions such as dialling, hanging up, and changing the parameters of the connection. They are also used to control and query the settings of the modem itself.

In the context of a Bluetooth module, AT commands are used to control the settings of the module. For example, you can use AT commands to set the name of the Bluetooth module, set the baud rate, set the module to master or slave mode, and so on.

To use AT commands with a Bluetooth module, you typically need to enter the command mode of the module. This is usually done by sending a specific command (often `"AT"` or `"+++"`) to the module. Once in command mode, you can send AT commands to the module and receive responses.

Here's an example of how you might use AT commands with a Bluetooth module:

- Enter command mode (this will depend on the specific module you're using).
- Send the command `"AT+NAME"` to query the name of the module.
- The module should respond with its current name.
- Send the command `"AT+NAME=MyModule"` to set the name of the module to `"MyModule"`.
- The module should respond with `"OK"` to indicate that the command was successful.

Remember that the specific commands and the process for entering command mode can vary between different Bluetooth modules, so you should always check the documentation for your specific module.

Within the repository exists a file labelled `'at\_commands.ino'`. When run, this file allows the user to echo commands from the Arduino serial monitor to the Bluetooth module/device.

```c
#include <AltSoftSerial.h>

AltSoftSerial BTSerial; 
char receivedMessage=' ';
char transmitMessage=' ';
boolean NL = true;

void setup() {
    Serial.begin(9600);
    Serial.print("Sketch:   ");   Serial.println(__FILE__);
    Serial.print("Uploaded: ");   Serial.println(__DATE__);
    Serial.println(" ");
    BTSerial.begin(9600);  
    Serial.println("BTserial started at 9600");
    Serial.println("");
}

void loop() {
    if (BTSerial.available()) {
        receivedMessage = BTSerial.read();
        Serial.write(receivedMessage);
    }
    if (Serial.available()) {
        transmitMessage = Serial.read();
        BTSerial.write(transmitMessage);   
        if (NL) {
            Serial.print(">");
            NL = false;
        }
        Serial.write(transmitMessage);
        if (transmitMessage==10) {
            NL = true;
        }
    }
}
```

<a name="_mon_1767991725"></a>The provided code is an Arduino sketch that sets up a serial communication between the Arduino board and a Bluetooth module using the `AltSoftSerial` library.

The sketch begins by including the `AltSoftSerial` library and creating an instance of the `AltSoftSerial` class named `BTSerial`. This instance is used to handle the communication with the Bluetooth module. Two-character variables, `receivedMessage` and `transmitMessage`, are declared to store the incoming and outgoing messages, respectively. A Boolean variable NL is also declared to track whether a new line character has been received.

In the `setup()` function, the sketch initializes the serial communication with the host computer and the Bluetooth module. The baud rate for both is set to 9600 bits per second. The sketch also prints the name of the sketch and the upload date to the serial monitor for debugging purposes. There is also commented-out code for setting the baud rate of the Bluetooth module to 38400 bits per second. This is because some Bluetooth modules, like the HC-05, use a different baud rate when in AT command mode.

The `loop()` function is where the main logic of the sketch resides. It continuously checks if there is data available from the Bluetooth module or the serial monitor. If there is data available from the Bluetooth module, the sketch reads it into `receivedMessage` and sends it to the serial monitor. If there is data available from the serial monitor, the sketch reads it into `transmitMessage` and sends it to the Bluetooth module.

The `loop()` function also echoes the user input to the serial monitor. It prepends a `">"` character to the user input to indicate that the user entered it. The sketch tracks whether a new line character has been received to know when to prepend the `">"` character.

In summary, this sketch is used to relay commands from the host computer to a Bluetooth module and display the results. It uses the `AltSoftSerial` library for communication with the Bluetooth module and the built-in Serial library for communication with the host computer.

## <a name="_ref157363320"></a><a name="_toc158379034"></a>**Appendix**

### <a name="_ref157363324"></a><a name="_toc158379035"></a>**Receive Bluetooth Message**

```c
int receiveBluetoothMessage() {
  int enabled = 0;
  int replaced = bleSerial.listen();
  if (replaced) {
    Serial.println("BLE Erased GPS Buffer");
  }
  if (bleSerial.available()) {
    Serial.println("AVAILABLE!");
    String message = bleSerial.readString();
    if (message == "takeReading") {
      enabled = 1;
    }
  }
  return enabled;
}
```

<a name="_mon_1767977076"></a>This function is designed to listen for a specific Bluetooth message from a mobile app and return an integer value based on whether the expected message was received.

The function begins by declaring and initializing an integer variable enabled to 0. This variable will be used to indicate whether the expected Bluetooth message was received.

Next, the function calls `bleSerial.listen()`, which makes `bleSerial` the active `SoftwareSerial` port and checks if the previous port was successfully replaced. The return value of this call is stored in the replaced variable. If replaced is true, a message "BLE Erased GPS Buffer" is printed to the serial monitor[^7].

The function then checks if there is data available to read on the bleSerial port using `bleSerial.available()`. The function then reads the incoming message using `bleSerial.readString()`, which reads characters from the serial buffer into a string until a timeout occurs. This string is stored in the message variable. The function then checks if the received message is equal to `"takeReading"`. If it is, the enabled variable is set to 1, indicating that the expected message was received.

Finally, the function returns the value of enabled. If `"takeReading"` was received, enabled will be 1; otherwise, it will be 0. The caller can use this return value to determine whether the expected Bluetooth message was received.

### <a name="_ref157363398"></a><a name="_toc158379036"></a>**GPS Info**

```c
void gpsInfo(TinyGPS &gps, float *latitude, float *longitude, unsigned long *date, unsigned long *time) {
  gpsSerial.listen();
  Serial.println("Listening to GPS");
  int gpsListening = gpsSerial.isListening();
  int gpsStartTime = millis();
  while(gpsListening) { 
    if (gpsSerial.available()) {  
      gpsData = gpsSerial.read();
      if (gps.encode(gpsData)) {
        gpsListening = 0;
        Serial.println("GPS Data Received");
        gps.f_get_position(latitude, longitude);
        gps.get_datetime(date, time);
        *latitude = float(round((*latitude) * 100.0)) / 100.0;
        *longitude = float(round((*longitude) * 100.0)) / 100.0;
      }
    }
    if (millis() > (gpsStartTime + 10000)) {
      Serial.println("GPS Timeout");
      gpsListening = 0;
      *latitude = 0.0f;
      *longitude = 0.0f;
      *date = 0.0f;
      *time = 0.0f;
    }
  }
}
```

The function takes five parameters: a reference to a `TinyGPS` object, and pointers to four variables where the latitude, longitude, date, and time will be stored.

The function starts by making the Arduino listen to the GPS module by calling `gpsSerial.listen()`. It then checks if the Arduino is successfully listening to the GPS module by calling `gpsSerial.isListening()`.

Next, the function starts a timer using `millis()`, which returns the number of milliseconds since the Arduino board began running the current program. This timer is used to implement a timeout for the GPS module. If the GPS module doesn't provide data within a certain amount of time, the function will stop waiting for data.

The function then enters a loop that continues until data is available in the serial buffer or the GPS module times out. Inside the loop, the function checks if there is data available in the serial buffer by calling `gpsSerial.available()`. If data is available, the function reads the data by calling `gpsSerial.read()` and encodes it using `gps.encode()`.

Once the data is encoded, the function stops the loop, prints a message to the serial monitor for debugging purposes, and gets the latitude, longitude, date, and time from the GPS module. The latitude and longitude are rounded to two decimal places.

If the GPS module times out (i.e., if the current time is greater than the start time plus 10 seconds), the function prints a message to the serial monitor, stops the loop, and sets the latitude, longitude, date, and time to 0.

In summary, this function is used to get the current location and time from a GPS module, with a timeout to prevent the function from waiting indefinitely if the GPS module doesn't provide data.

### <a name="_mon_1767977137"></a><a name="_ref157363457"></a><a name="_toc158379037"></a>**Find Common Stable Index**

```c
int findCommonStableIndex(
  int numOfReadings,
  float *chl,
  float *cond,
  float *flu,
  float *nit,
  float *pH,
  float *turb
) {
  int chl_idx = findStableIndex(chl, numOfReadings, 5);
  int cond_idx = findStableIndex(cond, numOfReadings, 147);
  int flu_idx = findStableIndex(flu, numOfReadings, 0.5);
  int nit_idx = findStableIndex(nit, numOfReadings, 5);
  int pH_idx = findStableIndex(pH, numOfReadings, 0.5);
  int turb_idx = findStableIndex(turb, numOfReadings, 0.5);
  int start_idx = max(max(pH_idx, turb_idx), max(max(chl_idx, cond_idx), max(flu_idx, nit_idx)));
  return start_idx;
}

int findStableIndex(float *resultsArray, int numOfReadings, float unstable) {
  int start_idx = 0;
  for(int i = 1; i < numOfReadings; i++) {
    float prev = resultsArray[i - 1];
    float curr = resultsArray[i];
    float diff = curr - prev;
    if (abs(diff) > unstable){
      start_idx = i;
    } else {
      break;
    }
  }
  return start_idx;
}
```

<a name="_mon_1767977249"></a>The function takes seven parameters: an integer `numOfReadings` representing the number of readings, and six pointers to arrays of floating-point numbers representing the readings from different sensors.

The function starts by finding the index of the first stable reading for each sensor. It does this by calling the `findStableIndex()` function for each sensor's readings. The `findStableIndex()` function takes three parameters: a pointer to an array of readings, the number of readings, and a value that determines whether a reading is considered stable. If the difference between a reading and the previous reading is greater than this value, the reading is considered unstable. The `findStableIndex()` function returns the index of the first stable reading in the array.

Once the function has found the index of the first stable reading for each sensor, it finds the maximum of these indices. This is done using the `max()` function, which returns the maximum of two values. The maximum index is the index of the first stable reading across all sensors. This is because if a reading is stable for one sensor but not for another, it is not considered stable overall.

Finally, the function returns the index of the first stable reading across all sensors. This index can be used to ignore the initial unstable readings from each sensor and only consider the stable readings for further processing.

### <a name="_mon_1767977293"></a><a name="_ref157363540"></a><a name="_toc158379038"></a>**Is Safe**

```c
int isSafe(
  int start_idx,
  int numOfReadings,
  float *chl,
  float *cond,
  float *flu,
  float *nit,
  float *pH,
  float *turb
) {
  float minChl = 0;
  float maxChl = 50;
  float minCond = 30;
  float maxCond = 1500;
  float minFlu = 0;
  float maxFlu = 1.5;
  float minNit = 0;
  float maxNit = 50;
  float minpH = 6.5;
  float maxpH = 8.5;
  float minTurb = 0;
  float maxTurb = 5;

  float meanChl = getMean(chl, start_idx, numOfReadings);
  float meanCond = getMean(cond, start_idx, numOfReadings);
  float meanFlu = getMean(flu, start_idx, numOfReadings);
  float meanNit = getMean(nit, start_idx, numOfReadings);
  float meanpH = getMean(pH, start_idx, numOfReadings);
  float meanTurb = getMean(turb, start_idx, numOfReadings);

  if (
    (minChl <= meanChl) && (meanChl <= maxChl) &&
    (minCond <= meanCond) && (meanCond <= maxCond) &&
    (minFlu <= meanFlu) && (meanFlu <= maxFlu) &&
    (minNit <= meanNit) && (meanNit <= maxNit) &&
    (minpH <= meanpH) && (meanpH <= maxpH) &&
    (minTurb <= meanTurb) && (meanTurb <= maxTurb)
  ) {
    return 1;
  } else {
    return 0;
  }
}
```

The function takes eight parameters: an integer `start_idx` representing the index of the first stable reading, an integer `numOfReadings` representing the number of readings, and six pointers to arrays of floating-point numbers representing the readings from different sensors.

The function starts by defining the minimum and maximum safe values for each sensor. These values are used to determine whether the water is safe. If the mean of the readings for a sensor is between the minimum and maximum values, the water is considered safe for the parameter that sensor is measuring.

Next, the function calculates the mean of the readings for each sensor. It does this by calling the `getMean()` function for each sensor's readings. The `getMean()` function takes three parameters: a pointer to an array of readings, the index of the first stable reading, and the number of readings. It calculates the mean by summing all the readings from the first stable reading to the last reading, and then dividing by the number of these readings.

Once the function has calculated the mean of the readings for each sensor, it checks whether these means are within the safe ranges. If the mean of the readings for all sensors is within the corresponding safe range, the function considers the water to be safe and returns 1. If the mean of the readings for any sensor is not within the corresponding safe range, the function considers the water to be unsafe and returns 0.

<a name="_mon_1767977368"></a>In summary, this function is used to determine whether water is safe based on readings from various sensors. It does this by calculating the mean of the stable readings for each sensor and checking whether these means are within predefined safe ranges.

### <a name="_ref157363629"></a><a name="_toc158379039"></a>**Transmit Bluetooth Message**

```c
void transmitBluetoothMessage(
  int start_idx,
  int numOfReadings,
  int result,
  float latitude,
  float longitude,
  unsigned long date,
  unsigned long time,
  float *chl,
  float *cond,
  float *flu,
  float *nit,
  float *pH,
  float *turb,
  unsigned long *t
) {
  bleSerial.listen();
  for(int i = start_idx; i < numOfReadings; i++) {
    String subMessage = String(t[i]) + "," + String(chl[i]) + "," + String(cond[i]) + "," + String(flu[i]) + "," + String(nit[i]) + "," + String(pH[i]) + "," + String(turb[i]) + "?";
    Serial.println(subMessage);
    if (bluetoothEnabled) {
      bleSerial.println(subMessage);
      int transmitted = 0;
      while (!transmitted) {
        if (bleSerial.available()) {
          String receivedMessage = bleSerial.readString();
          if (receivedMessage == "next") {
            transmitted = 1;
          }
        }
      }
    }
  }
  String subMessage = String(latitude) + "," + String(longitude) + "," + String(date) + "," + String(time) + "," + String(result) + "!";
  Serial.println(subMessage);
  if (bluetoothEnabled) {
    bleSerial.println(subMessage);
  }
}
```

<a name="_mon_1767977467"></a>The function takes 14 parameters: two integers `start_idx` and `numOfReadings` representing the index of the first stable reading and the number of readings respectively, an integer result representing whether the water is safe, two floating-point numbers latitude and longitude representing the location, two unsigned long numbers date and time representing the date and time, and six pointers to arrays of floating-point numbers representing the readings from different sensors, and an array of timestamps.

The function starts by making the Arduino listen to the Bluetooth module by calling `bleSerial.listen()`.

Next, the function enters a loop that iterates over the arrays of sensor readings. Inside the loop, the function creates a string `subMessage` that contains a value from each array, separated by commas. This string is structured like a row in a CSV file and ends with a `'?'` character. The `'?'` character is used to indicate the end of a row to the mobile app[^8].

The function then checks if Bluetooth is enabled. If Bluetooth is enabled, the function sends the `subMessage` to the mobile app via the Bluetooth serial port and enters a loop that continues until the mobile app sends a message back saying that it has received the `subMessage`.

Once the function has sent all the sensor readings, it creates a final `subMessage` that contains the latitude, longitude, date, time, and result. This `subMessage` is also structured like a row in a CSV file but ends with a `'!'` character. The `'!'` character is used to indicate the end of the last row to the mobile app.

Finally, the function prints the final `subMessage` to the serial monitor for debugging purposes and, if Bluetooth is enabled, sends the `subMessage` to the mobile app via the Bluetooth serial port.

In summary, this function is used to transmit sensor readings and other data to a mobile app via Bluetooth. The data is structured like a CSV file and sent row by row, with each row ending with a special character to indicate whether it is the last row or not.

[^1]: As far as I am aware, there is no serial method that can be used to check if the Bluetooth module has successfully connected with the app. The app, however, knows if it has connected to the device and therefore sends a message to the device informing it that a connection has been established. We use this message as a means for verification on the connection status.

[^2]: See [Appendix](#_ref157363320): [Receive Bluetooth Message](#_ref157363324) for more information about how this function works.

[^3]: See [Appendix](#_ref157363320): [GPS Info](#_ref157363398) for more information about how this function works.

[^4]: See [Appendix](#_ref157363320): [Find Common Stable Index](#_ref157363457) for more information about how a common stable index is found.

[^5]: See [Appendix](#_ref157363320): [Is Safe](#_ref157363540) for more information about how the program determines if the water is safe.

[^6]: See [Appendix](#_ref157363320): [Transmit Bluetooth Message](#_ref157363629) for more information about how this function works.

[^7]: The Arduino contains an internal buffer which stores any messages received on the active serial port. If the active serial port is switched (i.e., from GPS to Bluetooth), any data stored in the buffer is erased.

[^8]: The Bluetooth module can only send a certain number of characters at a time (23 bytes I think), so each row is split into smaller packages. The receiver (the mobile app) collects each package but does not know how many packages to expect. Therefore, each row ends with a `'?'` character, and therefore at the end of the last packages, which is used to inform the receiver that is has collected all packages.
