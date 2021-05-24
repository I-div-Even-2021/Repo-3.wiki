# Bluetooth Nerf Turret 
![nerf turret](https://hackster.imgix.net/uploads/attachments/1011198/ezgif_com-video-to-gif_800_JuGJst9QGL.gif?auto=compress&gifq=35&w=900&h=675&fit=min&fm=jpg)
## Components used
* Arduino Nano R3
* HC-05 Bluetooth module	
* LM2596 buck converter	
* MG-90s servos	
* type 130 dc motors	
* FR207 rectifier diode	
* RFP30N06LE mosfet	
* 2.1x5.5mm jack plug	
* resistors 10kΩ	
* resistors 330Ω	
* resistors 680Ω	
* M2x10 self taping screws	
* M5*20 countersunk screw	
* dupont connectors	
* 1.5mm metal rod	
* wires	
* heatshrink tubing	
* 20mm rubber band	
* 9V power supply (2.5 amps minimum)
## NECESSARY TOOLS AND MACHINES
1. screwdriver
1. wire stripper
1. pliers
1. soldering iron
1. multimeter
1. crimping tool
1. 3D printer
### HOW DOES IT WORK ?
* Nothing super complex. The tilt and pan movement is handled by 2 servos driven by an Arduino Nano.
* The darts are shot using 2 rollers spun by 2 small DC motors. A servo pushes the darts into the rollers when the order to shoot is sent.The magazine can hold 7 darts.
### references
Resource and Links

* image;https://www.google.com/search?q=nerf+turret+images&rlz=1C1CHBF_enIN954IN954&sxsrf=ALeKk03rfJmNOhKfwtk0AOKuIauYL-5z1w:1621824630243&source=lnms&tbm=isch&sa=X&ved=2ahUKEwj6vuTHp-HwAhWTheYKHTrxBVUQ_AUoAXoECAEQAw&biw=1366&bih=657#imgrc=7KCoEDtylYrrSM
* materials required and working;https://create.arduino.cc/projecthub/Little_french_kev/bluetooth-nerf-turret-03363b?ref=tag&ref_id=toys&offset=5

# Buzz Wire with Score Counter
![Toy](https://content.instructables.com/ORIG/FTD/DTS3/I1WHETU8/FTDDTS3I1WHETU8.jpg?auto=webp&fit=bounds&frame=1)
# COMPONENTS AND SUPPLIES
* Arduino Nano R3
* Buzzer
* 5 mm LED: Red 
* 5 mm LED: Green
* Texas instruments sn74hc595n	
* Texas Instruments Shift Register- Serial to Parallel
* 7 Segment LED Display, Red
* sml	Resistor 221 ohm
* Tens70	9V battery (generic)
# NECESSARY TOOLS AND MACHINES
* Drill, Screwdriver
* Soldering iron (generic)
# Code
int latchPin = 3;      // ST_CP [RCK] on 74HC595
int clockPin = 4;      // SH_CP [SCK] on 74HC595
int dataPin = 2;     // DS [S1] on 74HC595
const int STOP_LED = 6;
const int GO_LED = 7;
const int BUZZ = 8;
const int TOUCH = 10;

const int fail_threshold = 9;

enum Status
{
  STOP = 0,
  GO = 1
};


void setup() {
  Serial.begin(9600);
  displayInitialSetup();
  gameInitialSetup();
}


Status status = GO;
int failCounter = 0;

void loop() {


  while (failCounter > fail_threshold)
    {
      gameover();
    }

  switch (status)
  {
    case GO:
      digitalWrite(GO_LED, HIGH);
      digitalWrite(STOP_LED, LOW);
      digitalWrite(BUZZ, LOW);
      if (digitalRead(TOUCH) == HIGH)
      {
        status = STOP;
      }
      break;
      
    case STOP:
      digitalWrite(GO_LED, LOW);
      failCounter++;
      if (failCounter > fail_threshold)
        break;
      displayDigit(failCounter);
      Serial.println(failCounter);
      failAlarm();
      status = GO;
      break;
  }

}


byte seg_spin[6] = 
{
  B10000000,
  B01000000,
  B00100000,
  B00010000,
  B00001000,
  B00000100
};
void gameover()
{
  for (int i=0; i<6; i++)
  {
    digitalWrite(BUZZ, HIGH);
    delay(5);
    digitalWrite(BUZZ, LOW);
    delay(50);
     digitalWrite(latchPin, LOW);
     shiftOut(dataPin, clockPin, LSBFIRST, seg_spin[i]);
     digitalWrite(latchPin, HIGH);
     delay(10);
  }
}
##  Reference
Image, code, Components used;https://create.arduino.cc/projecthub/behrooz66/buzz-wire-with-score-counter-e308ef?ref=tag&ref_id=toys&offset=8
