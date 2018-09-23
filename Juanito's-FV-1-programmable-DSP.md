##Hmm, I don't understand Github. So here's my FV-1 schematic and Arduino code.

[Here's the schematic. I wish I had a scanner nearby!](https://ibb.co/cwzwZ9)



I really like RBD's libraries, so you'll need to get the button and timer libraries.

[Here's the RBD Button library](https://github.com/alextaujenis/RBD_Button).

[Here's the RBD Timer library](https://github.com/alextaujenis/RBD_Timer).

Of course [here's the LCD library](https://github.com/arduino-libraries/LiquidCrystal).

The FV-1 chips aren't widely available, but you can get them over at Aliexpress. [Here's the store I bought four from and they work](https://www.aliexpress.com/item/2PCS-LOT-SPN1001-FV1-FV-1-SOP28-NEW/32870397988.html?spm=a2g0s.9042311.0.0.4ba44c4dN4fF9v).

I haven't figured out how to get custom programs to work from the external memory. I can write to the EEPROM, but none of the ways I get data on to the chip seems to be understood by the FV-1.

```#include <LiquidCrystal_I2C.h>
#include <RBD_Button.h>
#include <RBD_Timer.h>
#include <Arduino.h>
#include <Wire.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

RBD::Button prev(2);
RBD::Button confirm(3);
RBD::Button next(4);

RBD::Timer oneSecond;

int progNum;
int confirmedNum;

void setup() {

  lcd.init();
  lcd.backlight();

  Wire.begin();
  // Serial.begin(230400);

  lcd.setCursor(0, 0);
  lcd.print(F("Juanito's FV-1"));
  delay(2000);
  lcd.clear();
  lcd.setCursor(3, 0);
  lcd.print(F("MODULAR FOR"));
  lcd.setCursor(3, 1);
  lcd.print(F("THE MASSES"));
  delay(2000);
  lcd.clear();

  oneSecond.setTimeout(1800);
  oneSecond.restart();

  pinMode(14, OUTPUT);
  pinMode(15, OUTPUT);
  pinMode(16, OUTPUT);
  pinMode(17, OUTPUT);

}

void loop(){
  Serial.println(progNum);
  if (next.onPressed() ) {
    progNum++;
    if (progNum > 15) progNum = 15;
    oneSecond.restart();
  }
  if (prev.onPressed() ) {
    progNum--;
    if (progNum < 0) progNum = 0;
    oneSecond.restart();
  }
  if (oneSecond.onActive() ) {
    if (progNum == 0) prog0();
    if (progNum == 1) prog1();
    if (progNum == 2) prog2();
    if (progNum == 3) prog3();
    if (progNum == 4) prog4();
    if (progNum == 5) prog5();
    if (progNum == 6) prog6();
    if (progNum == 7) prog7();
    if (progNum >  7) prog8andUp();

  }

  if (confirm.onPressed() and oneSecond.isActive() ) {
    confirmedNum = progNum;
    digitalWrite(17, HIGH && (confirmedNum & B00001000));
    digitalWrite(16, HIGH && (confirmedNum & B00000100));
    digitalWrite(15, HIGH && (confirmedNum & B00000010));
    digitalWrite(14, HIGH && (confirmedNum & B00000001));
    for (int i = 0; i < 4; i++) {
      lcd.noDisplay();
      delay(100);
      lcd.display();
      delay(100);
    }
  }

  if (oneSecond.onExpired()) {
    progNum = confirmedNum;

    if (progNum == 0) prog0();
    if (progNum == 1) prog1();
    if (progNum == 2) prog2();
    if (progNum == 3) prog3();
    if (progNum == 4) prog4();
    if (progNum == 5) prog5();
    if (progNum == 6) prog6();
    if (progNum == 7) prog7();
    if (progNum >  7) prog8andUp();


    digitalWrite(17, HIGH && (confirmedNum & B00001000));
    digitalWrite(16, HIGH && (confirmedNum & B00000100));
    digitalWrite(15, HIGH && (confirmedNum & B00000010));
    digitalWrite(14, HIGH && (confirmedNum & B00000001));

  }
}

void prog0() {
  lcd.clear();
  lcd.print(F("Chorus Reverb"));
  lcd.setCursor(0, 1);
  lcd.print(F("R-Mx  Rate Ch-Mx"));
}

void prog1() {
  lcd.clear();
  lcd.print(F("Flange Reverb"));
  lcd.setCursor(0, 1);
  lcd.print(F("R-Mx  Rate FL-Mx"));
}

void prog2() {
  lcd.clear();
  lcd.print(F("Tremolo Reverb"));
  lcd.setCursor(0, 1);
  lcd.print(F("R-Mx  Rate Tr-Mx"));
}

void prog3() {
  lcd.clear();
  lcd.setCursor(3, 0);
  lcd.print(F("Pitch Shift"));
  lcd.setCursor(0, 1);
  lcd.print(F("-/+"));
}

void prog4() {
  lcd.clear();
  lcd.print(F("Pitch Echo"));
  lcd.setCursor(0, 1);
  lcd.print(F("Shift Delay  Mix"));
}

void prog5() {
  lcd.clear();
  lcd.setCursor(2, 1);
  lcd.print(F("No"));
}

void prog6() {
  lcd.clear();
  lcd.print(F("Reverb 1"));
  lcd.setCursor(0, 1);
  lcd.print(F("Time   HF     LP"));
}

void prog7() {
  lcd.clear();
  lcd.print(F("Reverb 2"));
  lcd.setCursor(0, 1);
  lcd.print(F("Time   HF     LP"));
}

void prog8andUp() {
  lcd.clear();
  lcd.print(F("Ext Prog #"));
  lcd.setCursor(0, 1);
  lcd.print(F("A       B      C"));
  lcd.setCursor(13, 0);
  lcd.print(progNum - 7);
}```