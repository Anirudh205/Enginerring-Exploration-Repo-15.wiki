# Functional Specification
![](https://github.com/H-Division-2019-2020-Even/Repo-15/blob/master/Capture19.PNG?raw=true)

# Code to run DC Motor and LED Indication
#include <Servo.h> // Include the Servo library 

int servoPin = 3; // Declare the Servo pin 

Servo Servo1; // Create a servo object 

int IRSensor = 2;

void setup() {

pinMode(11,OUTPUT);//pin for dc motor

pinMode(12,OUTPUT);//pin for dc motor


pinMode(13,OUTPUT)://pin for led bulb

pinMode (IRSensor, INPUT)//pin for ir sensor

Servo1.attach(servoPin)


Serial.begin(9600);

}

void loop() {

if(Serial.available())

{

char Serial_data=Serial.read();//reads the input from the user

Serial.println(Serial_data);

int statusSensor = digitalRead (IRSensor);

if(Serial_data=='a')

{

if (statusSensor == 0)

{

digitalWrite(13, HIGH);//LED BULD GLOWS

delay(3000)

digitalWrite(13,LOW);

digitalWrite(11,HIGH);//dc motor rotates

digitalWrite(12,LOW);

delay(1000);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

Servo1.write(0);// Make servo go to 0 degrees

delay(100); 

Servo1.write(90); // Make servo go to 90 degrees

delay(100);   

Servo1.write(0); // Make servo go to 0 degrees again

delay(100); 

//cuts the tape and goes back to its position

}

else

{

digitalWrite(13,LOW);

}   

}

else if(Serial_data=='b')

{

if (statusSensor == 0)

{

digitalWrite(13, HIGH);//LED BULD GLOWS

delay(3000)

digitalWrite(13,LOW);

digitalWrite(11,LOW);//dc motor rotates

digitalWrite(12,HIGH);

delay(3000);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

Servo1.write(0);// Make servo go to 0 degrees

delay(100); 

Servo1.write(90); // Make servo go to 90 degrees

delay(100);   

Servo1.write(0); // Make servo go to 0 degrees again

delay(100); 

//cuts the tape and goes back to its position

}

else

{

digitalWrite(13,LOW);

} 

}

}

}