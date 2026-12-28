# Vešala

Napisati program koji simulira igru **vešala**. Reč ili izraz koji treba
pogoditi zadat je u samom programu.

## Početak igre

- U gornjem redu displeja stoji po jedna crtica (`_`) za svako skriveno slovo.
  Razmaci među rečima su vidljivi.
- U donjem redu prikazana su **tri života** u obliku srca.

## Tok igre

Igrač preko serijskog porta šalje jedno po jedno slovo.

- Ako slovo postoji u reči, otkrivaju se sva njegova pojavljivanja.
- Ako ne postoji, igrač gubi jedan život.

Velika i mala slova se razlikuju.

## Kraj igre

- Ako su sva slova otkrivena, ispisuje se `WIN`.
- Ako igrač izgubi sva tri života, ispisuje se `GAME OVER`.

Zatim se na serijskom terminalu postavlja pitanje `igraj ponovo? (d/n)`.
Nova partija počinje slanjem slova `d`.

## Primer

Za zadati izraz `ABC ADEA FG`, na početku:

```text
|___ ____ __     |
|♥♥♥             |
```

Nakon slova `A`:

```text
|A__ A__A __     |
|♥♥♥             |
```

Nakon slova `X`:

```text
|A__ A__A __     |
|♥♥              |
```

## Rešenje

```cpp
#include <LiquidCrystal.h>

#define REC "ABC ADEA FG"
#define DUZINA 11

// Digitalni pinovi koje display koristi
// 8-RS, 9-E, 4-DB4, 5-DB5, 6-DB6, 7-DB7
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

char rec[] = REC;
bool pogodak[DUZINA];

byte zivot[8] = {
  B00000,
  B01010,
  B11111,
  B11111,
  B01110,
  B01110,
  B00100,
  B00000
};
byte zivotID = 0;
int broj_zivota = 3;

void setup() {
  // inicijalizacija displeja
  lcd.begin(16, 2);
  lcd.createChar(zivotID, zivot);
  //karakteri se salju serijskom komunikacijom
  Serial.begin(9600);
}

void loop() {
  
  //inicijalizacija nove partije, 
  //nijedno slovo nije pogodjeno i krije se karakterom ' '
  lcd.clear();
  broj_zivota = 3;
  
  for(int i = 0; i < DUZINA; i++){
    if(rec[i] == ' '){
      pogodak[i] = true;
      lcd.write(' ');
    }else{
      pogodak[i] = false;
      lcd.write('_');
    }
  }
  
  //ispis zivota
  lcd.setCursor(0,1);
  for(int i = 0; i < broj_zivota; i++){
    lcd.write(zivotID);
  }
  
  bool rec_pogodjena = true;
  while(broj_zivota){
    
    //cekanje na unos novog slova i citanje novog slova
    while(Serial.available()==0);
    delay(100);
    char slovo = Serial.read();
    
    bool slovo_pogodjeno = false;  
    //provera da li je slovo pogodjeno
    //upisi pogodjena slova u niz koji ih belezi, pogodak:
    for(int i = 0; i < DUZINA; i++){
      if(slovo == rec[i]){
        slovo_pogodjeno = true;
        pogodak[i] = true;
        lcd.setCursor(i, 0);
        lcd.write(rec[i]);
      }
    }
    
    //provera da li je cela rec pogodjena
    rec_pogodjena = true;
    for(int i = 0; i < DUZINA; i++){
      //ako barem jedan element niza pogodaka nije true, jos nije pogodjena cela rec
      if(pogodak[i] != true){
        rec_pogodjena = false;
        break;
      }
    }
    if(rec_pogodjena)
      break;
    
    //ako je trenutno suneto slovo promasaj
    if(!slovo_pogodjeno){
      if(broj_zivota - 1 > 0){
        broj_zivota--;
        //ispis zivota
        lcd.setCursor(0,1);
        for(int i = 0; i < 3; i++){
          lcd.write(' ');
        }
        lcd.setCursor(0,1);
        for(int i = 0; i < broj_zivota; i++){
          lcd.write(zivotID);
        }
      }else
      {
        lcd.clear();
        lcd.print("GAME OVER");
        broj_zivota--;
      }
    }
  }
  if(rec_pogodjena){
    lcd.clear();
    lcd.print("WIN");
  }
  
  while(Serial.available())
    Serial.read();
  //ovde definitivno znamo da je serijski bafer prazan

  char nastavak = 0;
  do{
    Serial.print("igraj ponovo? (d/n)");
    while(Serial.available() == 0);
    delay(100);
    nastavak = Serial.read();
  }while(nastavak != 'd');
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
