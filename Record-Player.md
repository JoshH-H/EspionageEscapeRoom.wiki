![Screenshot_305](https://user-images.githubusercontent.com/43742155/115730487-4001d200-a37e-11eb-8c60-a0ce8f3e22e6.png)

[Link to the TinkerCad project](https://www.tinkercad.com/things/3oPecVl5OpE-glorious-elzing-fyyran/editel?sharecode=KnpZdnaQfkO4tfM_RV7pixsjaDWrLp7jPHdmUgTHA0o)

## Component List ##

![Screenshot_306](https://user-images.githubusercontent.com/43742155/115731441-0ed5d180-a37f-11eb-89e6-a35ca85826ee.png)

## Code ## 

int in1pin = 6;
int in2pin = 7; // h bridge pins

int leftButton = 8; // buttons

int LED = 13; // led

void setup() {

  pinMode(LED,OUTPUT);
  
  pinMode(in1pin, OUTPUT);
  pinMode(in2pin, OUTPUT); // outputs

  pinMode(leftButton, INPUT_PULLUP); // inputs w internal pullup resistors
  
  
}

void loop() {

  int leftPinState = digitalRead(leftButton);// set value names for read data

  if (leftPinState == LOW) { // if left button is pressed ... 

    digitalWrite(in1pin, HIGH); // make motor go one way
    digitalWrite(in2pin, LOW);
    
    digitalWrite(LED,1); //led lights up
    
  }


  else { // if neither button is pressed ...

    digitalWrite(in1pin, LOW); // nothing happens
    digitalWrite(in2pin, LOW); 
    
    digitalWrite(LED,0);//mothing happens here either
    
    
  }
 
  
}