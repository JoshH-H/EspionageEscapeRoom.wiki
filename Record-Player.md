![Glorious Elzing-Fyyran](https://user-images.githubusercontent.com/43742155/115955825-fd143b80-a4f0-11eb-9e16-d76600a9e2e8.png)

[Link to the TinkerCad project](https://www.tinkercad.com/things/3oPecVl5OpE-glorious-elzing-fyyran/editel?sharecode=KnpZdnaQfkO4tfM_RV7pixsjaDWrLp7jPHdmUgTHA0o)

## Component List ##

![Screenshot_307](https://user-images.githubusercontent.com/43742155/115955834-0a312a80-a4f1-11eb-9cbb-0926cfb1671d.png)


## Code ## 

int in1pin = 6;
int in2pin = 7; // h bridge pins

int leftButton = 8; // buttons

int LED = 13;
int LED2 = 12; // led

void setup() {

  pinMode(LED,OUTPUT);
  pinMode (LED2, OUTPUT);
  
  pinMode(in1pin, OUTPUT);
  pinMode(in2pin, OUTPUT); // outputs

  pinMode(leftButton, INPUT_PULLUP); // inputs w internal pullup resistors
  
  
}

void loop() {

  int leftPinState = digitalRead(leftButton);// set value names for read data

  if (leftPinState == LOW) { // if left button is pressed ... 

    digitalWrite(in1pin, HIGH); // make motor go one way
    digitalWrite(in2pin, LOW);
    
    digitalWrite(LED,1);
    digitalWrite(LED2,0); //led lights up
    
  }


  else { // if neither button is pressed ...

    digitalWrite(in1pin, LOW); // nothing happens
    digitalWrite(in2pin, LOW); 
    
    digitalWrite(LED,0);//mothing happens here either
    digitalWrite(LED2,1);
    
  }
}