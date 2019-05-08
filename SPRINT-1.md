## Fabrication:
This sprint consists of making the bot using chase,wheels,foam sheet and card sheet.

## Interaction with subsystem:
 The subsystem contains spatial interaction with the subsystem 2,as the bot is made will be made to run on the plywood board containing goal and the defender. 

## Program:

#include<Servo.h>
 Servo s1;
 int pos1=90;
 void setup() 
{
  // put your setup code here, to run once:
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
  pinMode(4,OUTPUT);
  pinMode(5,OUTPUT);
  Serial.begin(9600);
  s1.attach(2);
  s1.write(0);
}

void loop()
{
  // put your main code here, to run repeatedly:
  char data;
 data=Serial.read();
 
  if(data=='9')  //stop
 {
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    digitalWrite(11,LOW);
    digitalWrite(4,LOW);
    digitalWrite(5,LOW);
 }

 
 if(data=='1')  //fwd
 {
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    digitalWrite(11,HIGH);
    delay(1000);
 }


  if(data=='2')  //back
 {
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
    digitalWrite(10,HIGH);
    digitalWrite(11,LOW);
    delay(1000);
 }


  if(data=='3')  //right
 {
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    digitalWrite(11,LOW);
 }

  if(data=='4')  //left
 {
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    digitalWrite(11,HIGH);
 }
 
  if(data=='5')//arm clockwise
 {
      digitalWrite(4,HIGH);
      digitalWrite(5,LOW);
      delay(40);
      digitalWrite(4,LOW);
      digitalWrite(5,LOW);
      delay(40);
 }
 
  if(data=='6')  //arm anticlockwise
 {
      digitalWrite(5,HIGH);
      digitalWrite(4,LOW);
      delay(40);
      digitalWrite(4,LOW);
      digitalWrite(5,LOW);
      delay(40);
     
 }
if(data=='7')
 {
   for (pos1= 90; pos1<= 180; pos1+= 5) { // goes from 90 degrees to 180 degrees
    // in steps of 5 degree
    s1.write(pos1);              // tell servo to go to position in variable 'pos1'
    delay(15);    
  }
 }
 if(data=='8')
 {   for (pos1= 180; pos1>= 90; pos1-= 5) { // goes from 180 degrees to 90 degrees 
     //in steps of 5 degree
    s1.write(pos1);              // tell servo to go to position in variable 'pos1'
    delay(15); 
 }
 }

}

## Images


![WhatsApp Image 2019-05-08 at 12 42 47 PM](https://user-images.githubusercontent.com/47135783/57356775-f454be80-718e-11e9-9895-586b37b27b93.jpeg)


