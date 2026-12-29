# Smajli i balon

Napisati program koji na LCD displeju prikazuje smajlija kojim upravlja
korisnik i balon koji se sam kreće.

| Smajli | Balon |
|:---:|:---:|
| ![Smajli](smajli.svg) | ![Balon](balon.svg) |

## Početak programa

Napraviti specijalne karaktere za **smajlija** i **balon**. Smajli se nalazi
u gornjem levom uglu, a balon u donjem levom uglu displeja.

## Upravljanje smajlijem

| Taster | Pomeraj |
|---|---|
| **LEFT** | jedno polje ulevo |
| **RIGHT** | jedno polje udesno |
| **UP** | u gornji red |
| **DOWN** | u donji red |

Smajli ne sme da izađe van ivica displeja. Jedan pritisak tastera znači jedan
pomeraj, i kada se taster drži.

## Kretanje balona

Balon se sam pomera po donjem redu, za jedno polje udesno svakih 500 ms.
Kada stigne do desne ivice, pojavljuje se ponovo na levoj.

Kretanje balona ne sme da blokira očitavanje tastera. Za merenje vremena
koristiti funkciju `millis()`.

Kada se smajli i balon nađu na istom polju, prikazuje se balon.

## Rešenje

```cpp
#include <LiquidCrystal.h>
#define SHIELD 0 
#define RIGHT 1
#define LEFT 2
#define UP 3
#define DOWN 4
#define SELECT 5
#define NONE 0

LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

byte staro, novo;
unsigned long trenutak1;

byte smajliID = 0;
int smajli_x, smajli_y;
byte smajli[8] = {
  B00000,
  B01010,
  B01010,
  B00000,
  B10001,
  B10001,
  B11111,
  B00000
};

byte balonID = 1;
int balon_x, balon_y;
byte balon[8] = {
  B01110,
  B11111,
  B11111,
  B01110,
  B00100,
  B00010,
  B00100,
  B00001
};

void nacrtaj(){
  lcd.clear();
  lcd.setCursor(smajli_x, smajli_y);
  lcd.write(smajliID);
  lcd.setCursor(balon_x, balon_y);
  lcd.write(balonID);
}

void setup() {
  lcd.begin(16, 2);
  lcd.createChar(smajliID, smajli);
  lcd.createChar(balonID, balon);
  staro = NONE;
  novo = NONE;
  smajli_x = 0;
  smajli_y = 0;
  balon_x = 0;
  balon_y = 1;
  trenutak1 = millis();
  nacrtaj();
}

void loop() {

  novo = ocitajTaster();
  delay(50);
    
  if(staro != novo){
    staro = novo;
    switch (novo){
      case LEFT:{
        if(smajli_x > 0) smajli_x--;
        nacrtaj();
        break;
      }
      case RIGHT:{
        if(smajli_x < 15) smajli_x++;
        nacrtaj();
        break;
      }
      case DOWN:{
        smajli_y = 1;
        nacrtaj();
        break;
      }
      case UP:{
        smajli_y = 0;
        nacrtaj();
        break;
      }
    }
  }
  
  if(millis() - trenutak1 > 449){
    if(balon_x == 15)
      balon_x = 0;
    else
      balon_x++;
    trenutak1 = millis();
    nacrtaj();
  }
}

byte ocitajTaster()
{
  int tmp = analogRead(0); //procitaj vrednost analognog ulaza A0
  byte pritisnuto = NONE;

  switch(SHIELD){
    case 0:
    {
      if (tmp > 635 && tmp < 650) //SELECT
        pritisnuto = SELECT;
      if (tmp > 405 && tmp < 420) //LEFT
        pritisnuto = LEFT;
      if (tmp > 95 && tmp < 110) //UP
        pritisnuto = UP;
      if (tmp > 252 && tmp < 270) //DOWN
        pritisnuto = DOWN;
      if (tmp < 10) //RIGHT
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
<script>
document.addEventListener("DOMContentLoaded", function() {
  var copyIcon = '<svg width="16" height="16" viewBox="0 0 16 16" fill="currentColor"><path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path></svg>';
  var checkIcon = '<svg width="16" height="16" viewBox="0 0 16 16" fill="#1a7f37"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path></svg>';
  document.querySelectorAll('pre').forEach(function(block) {
    var button = document.createElement('button');
    button.innerHTML = copyIcon;
    button.title = 'Kopiraj';
    button.style.cssText = 'position: absolute; top: 8px; right: 8px; cursor: pointer; padding: 4px; background: transparent; border: none; outline: none; color: #656d76; opacity: 0.7; transition: opacity 0.2s, color 0.2s; display: flex; align-items: center; justify-content: center;';
    block.style.position = 'relative';
    button.addEventListener('mouseenter', function() { button.style.opacity = '1'; button.style.color = '#1f2328'; });
    button.addEventListener('mouseleave', function() { button.style.opacity = '0.7'; button.style.color = '#656d76'; });
    button.addEventListener('click', function() {
      var codeElement = block.querySelector('code');
      var textToCopy = codeElement ? codeElement.innerText : block.innerText;
      navigator.clipboard.writeText(textToCopy.trim()).then(function() {
        button.innerHTML = checkIcon;
        button.style.opacity = '1';
        setTimeout(function() {
          button.innerHTML = copyIcon;
          button.style.opacity = '0.7';
        }, 2000);
      });
    });
    block.appendChild(button);
  });
});
</script>
