### Robot Arm

### Fabrication plan
We have used foam board for 40X40 cm as the base.The rack is fixed on the base .We have used two c claps and fixed DC motors and the pinion helps to moves on the rack horizontaly with  the help of Aluminium rod.On the DC motor we have attached the arms.  


### Interaction aspect details
Here we used two DC motors which are mounted on the rack and attached with pinion each. With the of rack and DC motor the bot is made to move in horizontal direction in order to traverse all the keys of keyboards.

### Program

void setup()

{
  
  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);
 
 }

void loop()

{
  digitalWrite(10,HIGH); 
 
  digitalWrite(11,LOW);

  delay(200);

  digitalWrite(10,LOW); 
 
  digitalWrite(11,LOW);
 
  digitalWrite(12,LOW);
  
  digitalWrite(13,HIGH);

  delay(200);

  digitalWrite(12,LOW); 
 
  digitalWrite(13,LOW);
 
}

### Subsystem photo

![](https://user-images.githubusercontent.com/47130794/57125209-2dafb780-6da6-11e9-8291-40ebfe09c972.PNG)
 
