# Ribar

Napisati program koji na LCD displeju prikazuje ribara koji peca ribu.

| Ribar | Riba |
|:---:|:---:|
| ![Ribar](ribar_sl.svg) | ![Riba](riba_sl.svg) |

## Početak igre

Napraviti specijalne karaktere za **ribara** i **ribu**. Ribar se nalazi u
gornjem levom uglu displeja, a riba na slučajnoj poziciji u donjem redu.
Igrač ima **3 pokušaja**.

## Kretanje

- Tasterima **LEFT** i **RIGHT** ribar se pomera za jedno polje po gornjem
  redu i ne sme da izađe van displeja.
- Riba se sama pomera udesno po donjem redu, za jedno polje svakih 500 ms.
  Kada stigne do desne ivice, pojavljuje se na levoj.
- Kretanje ribe ne sme da blokira očitavanje tastera. Za merenje vremena
  koristiti funkciju `millis()`.

## Pecanje

Pritiskom na taster **DOWN** ribar baca udicu.

| Položaj ribara | Poruka (1 s) | Posledica |
|---|---|---|
| tačno iznad ribe |   `ULOV!`   | ulov se uvećava, nova riba se pojavljuje na slučajnoj poziciji |
| bilo gde drugde | `PROMASAJ!` | igrač gubi jedan pokušaj |

Nakon poruke igra se nastavlja od zatečenog stanja.

## Kraj igre

Igra se završava na jedan od dva načina.

### Pobeda: ulovljeno 5 riba

U gornjem redu displeja ispisuje se `RIBAR GODINE!`:

```text
|RIBAR GODINE!   |
|                |
```

### Poraz: potrošena sva 3 pokušaja

U gornjem redu ispisuje se `KRAJ IGRE`, a u donjem broj ulovljenih riba.
Na primer, ako su ulovljene dve:

```text
|KRAJ IGRE       |
|ULOV: 2         |
```

### Nova igra

Pritiskom na taster **SELECT** igra počinje iz početka. Na ovaj taster
program reaguje **samo kada je igra završena**.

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
int tempx, tempy; 
int broj_ulovljenih, broj_pokusaja;

byte ribarID = 0;
int ribar_x, ribar_y;
byte ribar[8] = {
  B00010,
  B00110,
  B01010,
  B10010,
  B00010,
  B00001,
  B01001,
  B00110
};

byte ribaID = 1;
int riba_x, riba_y;
byte riba[8] = {
  B01010,
  B11111,
  B11111,
  B11111,
  B01110,
  B00100,
  B11011,
  B10001
};

void setup() {
  // put your setup code here, to run once:
  randomSeed(analogRead(A1));
  lcd.begin(16, 2);
  lcd.createChar(ribarID, ribar);
  lcd.createChar(ribaID, riba);
  staro = NONE;
  novo = NONE;
}

void loop() {
  // put your main code here, to run repeatedly:
  broj_ulovljenih = 0;
  broj_pokusaja = 3;
  ribar_x = 0;
  ribar_y = 0;
  riba_x = random(0, 16);
  riba_y = 1;
  
  lcd.setCursor(ribar_x, ribar_y);
  lcd.write(ribarID);
  lcd.setCursor(riba_x, riba_y);
  lcd.write(ribaID);
  trenutak1 = millis();
  while(broj_pokusaja > 0 && broj_ulovljenih < 5){
    novo = ocitajTaster();
    delay(50);
    if(staro != novo){
      staro = novo;
      switch (novo){
        case LEFT:{
          if(ribar_x > 0) ribar_x--;
          break;
        }
        case RIGHT:{
          if(ribar_x < 15) ribar_x++;
          break;
        }
        case DOWN:{
          if(ribar_x == riba_x){
            lcd.clear();
            lcd.print("ULOV!");
            delay(1000);
            broj_ulovljenih++;
            do{
              tempx = random(0, 16);
              tempy = 1;
            }while(riba_x == tempx && riba_y == tempy);
            riba_x = tempx;
            riba_y = tempy;
            lcd.clear();
            lcd.setCursor(ribar_x, ribar_y);
            lcd.write(ribarID);
            lcd.setCursor(riba_x, riba_y);
            lcd.write(ribaID);
            trenutak1 = millis();
          }else{
            lcd.clear();
            lcd.print("PROMASAJ!");
            delay(1000);
            broj_pokusaja--;
            lcd.clear();
            lcd.setCursor(ribar_x, ribar_y);
            lcd.write(ribarID);
            lcd.setCursor(riba_x, riba_y);
            lcd.write(ribaID);
            trenutak1 = millis();
          }
          break;
        }
      }
      lcd.clear();
      lcd.setCursor(ribar_x, ribar_y);
      lcd.write(ribarID);
      lcd.setCursor(riba_x, riba_y);
      lcd.write(ribaID);
    }
  
    if(millis() - trenutak1 > 449){
      lcd.clear();
      if(riba_x == 15)
        riba_x = 0;
      else
        riba_x++;
      trenutak1 = millis();

      lcd.setCursor(riba_x, riba_y);
      lcd.write(ribaID);
      lcd.setCursor(ribar_x, ribar_y);
      lcd.write(ribarID);
    }
  }
  if(broj_pokusaja == 0){
    lcd.clear();
    lcd.print("KRAJ IGRE");
    lcd.setCursor(0, 1);
    lcd.print("ULOV: ");
    lcd.print(broj_ulovljenih);
  }
  else if(broj_ulovljenih == 5){
    lcd.clear();
    lcd.print("RIBAR GODINE!");
  }
  while(ocitajTaster() != SELECT);
  lcd.clear();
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

