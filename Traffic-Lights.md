![download](https://user-images.githubusercontent.com/11397117/233999906-b5cd65a2-9f06-4820-9d18-75e432114e19.jpg)
````#include <PULSE.h>


PULSE pulse;



const int sensorPin = A2;
const int threshold = 500;

void setup() {
pulse.PulseBegin();
Serial.begin(9600);

}

void loop() {
  int sensorValue = pulse.readLineSensor(A1);
     Serial.println(sensorValue);
  if (sensorValue < threshold) {
    // turn left
    pulse.setMotorPower(1,-30);
    pulse.setMotorPower(2,-30);
  } else if (sensorValue > threshold) {
    // turn right
    pulse.setMotorPower(1,30);
    pulse.setMotorPower(2,30);
  } else {
    // move forward
    pulse.setMotorPower(1,30);
    pulse.setMotorPower(2,-30);
 
  }
}

sdfadf
``````