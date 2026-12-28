# Unos i prikaz reklame

Napisati program koji omogućava unos teksta reklame pomoću tastera na šildu
i njen prikaz na LCD displeju.

### Unos teksta

Tekst se unosi u prvom redu displeja (najviše 16 karaktera), a kursor je
uključen.

| Taster | Funkcija |
|---|---|
| **LEFT / RIGHT** | pomeranje kursora po displeju |
| **UP / DOWN** | izbor karaktera na trenutnoj poziciji |
| **SELECT** | završetak unosa |

Mogu se birati cifre (`0`–`9`), velika slova (`A`–`Z`) i mala slova
(`a`–`z`), tim redom i u krug.

### Prikaz reklame

Pritiskom na taster **SELECT** kursor se isključuje, a uneti tekst počinje da
se pomera po displeju **s desna na levo**, sa korakom od 100 ms.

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

//ASCII opseg
#define MIN_veliko_sl 65
#define MAX_veliko_sl 90
#define MIN_broj 48
#define MAX_broj 57
#define MIN_malo_sl 97
#define MAX_malo_sl 122

// Digitalni pinovi koje display koristi
// 8-RS, 9-E, 4-DB4, 5-DB5, 6-DB6, 7-DB7
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

int n = 0;
char str[32] = "";
char temp = MIN_broj;
int x_cur = 0;
byte write_en = 0;

byte stara_vrednost, nova_vrednost;

void setup(){
  // inicijalizacija displeja
  lcd.begin(16, 2);
  lcd.cursor();

  stara_vrednost = 0;
  nova_vrednost = 0;
}

void loop() {

  //softversko diferenciranje
  nova_vrednost = ocitajTaster();
  /******za fizicke plocice treba da se doda mali delay nakon ocitavanja******/
  delay(50);
  
  if(nova_vrednost != stara_vrednost){
    if(nova_vrednost == SELECT){
      lcd.noCursor();
      write_en = 0;
      //trceca reklama
      while(1){
        lcd.scrollDisplayLeft();
        delay(100);
      }
    }
    if(nova_vrednost == UP){
      temp++;
      if(temp == MAX_broj + 1) 
        temp = MIN_veliko_sl;
      else if(temp == MAX_veliko_sl + 1)
        temp = MIN_malo_sl;
      else if(temp == MAX_malo_sl + 1)
        temp = MIN_broj;
      write_en = 1;
    }else if(nova_vrednost == DOWN){
      temp--;
      if(temp == MIN_broj - 1) 
        temp = MAX_malo_sl;
      else if(temp == MIN_veliko_sl - 1)
        temp = MAX_broj;
      else if(temp == MIN_malo_sl - 1)
        temp = MAX_veliko_sl;
      write_en = 1;
    }else if(nova_vrednost == LEFT){
      if(x_cur > 0){
        x_cur--;
        temp = MIN_broj;
        write_en = 0;
      }
    }else if(nova_vrednost == RIGHT){
      if(x_cur < 15){
        x_cur++;
        temp = MIN_broj;
        write_en = 0;
      }
    }
    
    lcd.setCursor(x_cur, 0);
    
    if(write_en){
      lcd.write(temp);
      lcd.setCursor(x_cur, 0);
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

