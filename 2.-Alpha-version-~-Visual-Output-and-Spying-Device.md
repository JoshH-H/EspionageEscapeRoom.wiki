# Ultrasonic - Player Distance Detector

![Terrific Rottis-Inari](https://user-images.githubusercontent.com/72602872/115495464-93c9c980-a25f-11eb-82b4-1f3179c6064b.png)

[Tinker Cad Project](https://www.tinkercad.com/things/05ecWFzeqmQ-terrific-rottis-inari/editel?sharecode=vLdkSwraSQDeM4moa0UdwBtvR8HcIf6oSi5WTCOLtpY)

***
# Component List

![image](https://user-images.githubusercontent.com/72602872/115495693-22d6e180-a260-11eb-8d31-c25df4a1741b.png)


***
# Live Demo Example



<video src="107783348-10ad6400-6d42-11eb-90aa-adce8f6cf63c.mp4" poster="poster.jpg" width="320" height="200" controls preload></video>

[![image](https://user-images.githubusercontent.com/72602872/115528490-fd5ecd80-a289-11eb-9ac9-fe2c52dd97cf.png)](https://youtu.be/uFdWFTc_iYE "Arduino Set-Up - Colour Code Panel")


# Code

#define echoPin 2
#define trigPin 3
const int buzzer = 9;

long duration;
int distance;
boolean isRecognised;

void setup() {
  pinMode(trigPin, OUTPUT); 
  pinMode(echoPin, INPUT);
  Serial.begin(9600); 
  Serial.println("Ultrasonic Sensor HC-SR04 Test");
  Serial.println("with Arduino UNO R3");
}

void loop() {

  pinMode(buzzer, OUTPUT);
  
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2; 
  
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");


if(distance <= 300){

  RecognisePlayer();
}

else{
  noTone(buzzer);
}


}

void RecognisePlayer(){
  tone(buzzer, 10);
  delay(10);   
  noTone(buzzer); 
  delay(5000);
}