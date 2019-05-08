### Fabrication Plan:
we have used 16x2 LCD display,connecting wires and a button.
### Interaction with Subsystem:
This display function displays the score manually using button.Display is connected with arduino and potentiometer and resistors 
### Program:
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int no_of_balls=0;

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  pinMode(13,INPUT);
  pinMode(9,INPUT);
  pinMode(10,INPUT);
  // Print a message to the LCD.
  lcd.print("No. of Balls:");
}

void loop() {
  // set the cursor to column 0, line 1
  // (note: line 1 is the second row, since counting begins with 0):
digitalWrite(9,HIGH);
digitalWrite(10,LOW);
delay(3000);
digitalWrite(9,LOW);
digitalWrite(10,HIGH);
delay(3000);

  // print the number of seconds since reset:
  if(digitalRead(13)==LOW)
 { no_of_balls++;
 delay(500);
   lcd.setCursor(0, 1);
   lcd.print(no_of_balls);}
  digitalWrite(13,HIGH); 
 
}
### Image:
![WhatsApp Image 2019-05-08 at 12 34 21 PM](https://user-images.githubusercontent.com/47135783/57356681-b9528b00-718e-11e9-8095-16b1d3af1b1c.jpeg)