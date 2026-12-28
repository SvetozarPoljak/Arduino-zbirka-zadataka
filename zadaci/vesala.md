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
