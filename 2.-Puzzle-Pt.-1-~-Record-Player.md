![Bodacious Stantia (1)](https://user-images.githubusercontent.com/43742155/116752307-4edf2900-a9fd-11eb-9742-99cfd74ec27a.png)

[Link to the TinkerCad project](https://www.tinkercad.com/things/fLWZYjEO20Z-bodacious-stantia/editel)

## Component List ##

![Screenshot_310](https://user-images.githubusercontent.com/43742155/116752687-d9c02380-a9fd-11eb-84b9-c1c0f7191967.png)


## Code ## 

int motorPin = 3;

int ledG = 11;
int ledR = 10;

int motorSpeed = 150; //Recommend min speed 50

int buttonP = 8;

int buttonState = 0;



void setup() {

  Serial.begin(9600);
  pinMode(buttonP, INPUT_PULLUP);
  pinMode(ledG,OUTPUT);
  pinMode (ledR, OUTPUT);
  
}

void loop() {

  
  buttonState = digitalRead(buttonP);
  
  if(buttonState == LOW) {
    
    analogWrite(motorPin, motorSpeed);
    digitalWrite(ledR,0);
    digitalWrite(ledG,1);
  }
  
  else{
    analogWrite(motorPin, motorSpeed == 0);
    digitalWrite(ledR,1);
    digitalWrite(ledG,0);
  }

   Serial.println(buttonState);
}