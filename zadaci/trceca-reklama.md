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

```cpp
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
