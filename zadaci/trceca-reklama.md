# Pokretna reklama

Napisati program koji na LCD displeju (16×2) prikazuje pokretnu reklamu.

Preko serijskog terminala korisnik unosi poruku. Ako je poruka predugačka
(40 ili više karaktera), unos se traži ponovo. Prihvaćena poruka se ispisuje
na serijskom terminalu.

Poruka se zatim prikazuje u prvom redu displeja:

- Ulazi sa **leve** strane, karakter po karakter, i pomera se udesno.
- Prvi se pojavljuje poslednji karakter poruke, tako da se tekst na
  displeju čita normalno.
- Svaki pomeraj traje 250 ms.
- Kada poruka cela izađe sa desne strane, prikaz kreće iz početka.

Ako korisnik tokom prikaza pošalje bilo šta preko serijskog terminala,
tekući ciklus se završava i program traži novu poruku.

## Primer

```text
IZLAZ: Unesite string od max 40 karaktera:
ULAZ:  AKCIJA
IZLAZ: AKCIJA
```

Prvih nekoliko koraka na displeju:

```text
|A               |
|JA              |
|IJA             |
```

## Rešenje

/*
trceca reklama 
*/
#include <LiquidCrystal.h>

#define MAX 40

// Digital pins used for display
// 8-RS, 9-E, 4-DB4, 5-DB5, 6-DB6, 7-DB7
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);
char reklama[MAX] = "";
int cols;
int n = 0; //broj karaktera u stringu

void setup() {
  // initialize display
  lcd.begin(16, 2);
  Serial.begin(9600);
}
void loop() {
  
  //ukoliko je potreban rad sa serijskom korisno je pre obrade biti 
  //siguran da je serijski bafer prazan!
  while(Serial.available())
    Serial.read();
  //ovde definitivno znamo da je serijski bafer prazan
  
  //inicijalizacija stringa
  n = 0;
  for(int i = 0; i < MAX; i++){
    reklama[i] = 0;
  }

  do{
    Serial.println("Unesite string od max 40 karaktera: ");    
  
    while(Serial.available() == 0);
    delay(100);
  
    while(Serial.available()){
      reklama[n++] = Serial.read();
    }
  }while(n > MAX-1);
  Serial.println(reklama);
  
  while(Serial.available() == 0){
    for(int i = 0; i < n + 16; i++){
      lcd.clear();
      cols = 0;
      lcd.setCursor(0, 0);
      int j = i;
      do{
        if(j >= n){
          lcd.write(' ');
        }
        else{
          lcd.write(reklama[n - 1 - j]);
        }
        if(cols <= 15){
          cols++;
        }
        lcd.setCursor(cols, 0);
        j--;
      }while(j >= 0);
      delay(250);
    }
  }
}
