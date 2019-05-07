## Fabrication
  In this process we make use plywood to make the platform for bot and foam sheet is used to make goal post and defender,and we make use of cloth belt to move the defender across the goal post to stop ball.

## Interaction with subsystem


## Program

void setup() 
 {
  
  pinMode(11,OUTPUT);
  
  pinMode(12,OUTPUT);
 }

void loop() 
 {
  
  digitalWrite(11,HIGH);
  
  digitalWrite(12,LOW);
  
  delay(3000);
  
  digitalWrite(11,LOW);
  
  digitalWrite(12,HIGH);
  
  delay(3000);
 } 

## Image