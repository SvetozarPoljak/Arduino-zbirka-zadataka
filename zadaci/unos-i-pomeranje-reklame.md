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

#define SHIELD 0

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
