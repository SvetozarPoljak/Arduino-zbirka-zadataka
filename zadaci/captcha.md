# CAPTCHA – dokaži da nisi robot

Napisati program koji proverava da li je korisnik ljudsko biće.

Program na LCD displeju ispisuje **slučajno generisan string** dužine od
5 do 8 karaktera. Svaki karakter može biti:

- veliko slovo (`A`–`Z`),
- malo slovo (`a`–`z`),
- decimalna cifra (`0`–`9`).

Korisnik zatim preko serijskog porta unosi string koji vidi na displeju.

- Ako je string unet tačno, u donjem redu displeja ispisuje se `VERIFIED`.
- U suprotnom se ispisuje `FAILED`.

Poređenje razlikuje velika i mala slova. Rezultat ostaje na displeju dok se
pritiskom na taster **SELECT** ne pokrene nova provera.

## Primer

Displej nakon generisanja:

```text
|aB7kQ2          |
|                |
```

Unos preko serijskog terminala:

```text
ULAZ: aB7kQ2
```

Displej nakon provere:

```text
|aB7kQ2          |
|VERIFIED        |
```

## Rešenje

```cpp
#include <LiquidCrystal.h>
#define SELECT 1
#define LEFT 2
#define UP 3
#define DOWN 4
#define RIGHT 5
#define NONE 0

#define SHIELD 1

#define MIN 5
#define MAX 8

// Digitalni pinovi koje displej koristi
// 8-RS, 9-E, 4-DB4, 5-DB5, 6-DB6, 7-DB7
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

byte nova_vrednost, stara_vrednost;
int n = 0;
char str[MAX] = "";
char serial_str[MAX] = "";
int char_type = 0;
bool fail;

void setup() {
  // inicijalizacija displeja
  lcd.begin(16, 2);

  //init Serial
  Serial.begin(9600);

  stara_vrednost = 0;
  nova_vrednost = 0;
  randomSeed(analogRead(A1));
}
void loop() {

  //dobra stvar koju mozemo da radimo
  //da uradimo jeste da se osiguramo da je serijski bafer prazan
  while(Serial.available()){
    Serial.read();
  }

  //softversko diferenciranje
  nova_vrednost = ocitajTaster();
  /******za fizicke plocice treba da se doda mali delay nakon ocitavanja******/
  delay(50);

  if(nova_vrednost != stara_vrednost){
    if(nova_vrednost == SELECT){
      lcd.clear();
      lcd.setCursor(0,0);
      n = random(MIN, MAX+1);
      for(int i = 0; i < n; i++)
      {
        char_type = random(3);
        char temp = 0;
        switch (char_type){
          case 0:
          {
            temp = random(65, 91); //ASCII za A do Z + 1 zbog random
            break;
          }
          case 1:
          {
            temp = random(97, 123);
            break;
          }
          case 2:
          {
            temp = random(48, 58);
            break;
          }
        }
        str[i] = temp;
      }
      
      for(int i = 0; i < n; i++){
        lcd.write(str[i]);
      }

      while(Serial.available() == 0);
      delay(100);

      int duzina = 0;
      while(Serial.available()){
        serial_str[duzina++] = Serial.read();
      }
  
      //check
      fail = false;
      if(duzina != n){
        fail = true;
      }else{
        for(int i = 0; i < duzina; i++){
          if(str[i] != serial_str[i])
            fail = true;
        }
      }
      lcd.setCursor(0, 1);
      fail ? lcd.print("FAILED") : lcd.print("VERIFIED");
      for(int i = 0; i < MAX; i++){
        str[i] = 0;
        serial_str[i] = 0;
      }
    }
    stara_vrednost = nova_vrednost;
  }
}

byte ocitajTaster()
{
  int tmp = analogRead(0); //procitaj vrednost analognog ulaza A0
  byte pritisnuto = NONE;

  switch(SHIELD){
    case 0:
    {
      if (tmp > 635 && tmp < 645) //SELECT
        pritisnuto = SELECT;
      if (tmp > 405 && tmp < 415) //LEFT
        pritisnuto = LEFT;
      if (tmp > 95 && tmp < 105) //UP
        pritisnuto = UP;
      if (tmp > 252 && tmp < 262) //DOWN
        pritisnuto = DOWN;
      if (tmp < 5) //RIGHT
        pritisnuto = RIGHT;
      break;
    }
    case 1:{
      if (tmp > 800 && tmp < 840) //SELECT
        pritisnuto = SELECT;
      if (tmp > 610 && tmp < 630) //LEFT
        pritisnuto = LEFT;
      if (tmp > 195 && tmp < 210) //UP
        pritisnuto = UP;
      if (tmp > 400 && tmp < 420) //DOWN
        pritisnuto = DOWN;
      if (tmp < 5) //RIGHT
        pritisnuto = RIGHT;
      break;
    }
  }
  return pritisnuto;
}
```

