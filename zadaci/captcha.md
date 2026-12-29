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

#define SHIELD 0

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
