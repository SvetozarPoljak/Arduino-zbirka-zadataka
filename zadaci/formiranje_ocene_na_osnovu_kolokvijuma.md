# Formiranje ocene na osnovu kolokvijuma

Omogući unos poena osvojenih na kolokvijumima i na vežbama 
(T1 max. 25, T2 max.25, V1 max. 20, V2 max. 16, V3 max. 16). 
Sabiraju se poeni i na osnovu toga se ispisuje ocena. Pri svakom od unosa
treba proveriti da li je unesen korektan broj poena, ako nije unos se prekida
i vraća se na početak.

## Primer

```text
IZLAZ: 	Unesite broj poena iz teorije (1. deo) :
ULAZ: 	18
IZLAZ: 	Unesite broj poena iz teorije (2. deo) :
ULAZ: 	23
IZLAZ: 	Unesite broj poena iz zadataka (1. deo) :
ULAZ: 	13
IZLAZ: 	Unesite broj poena iz zadataka (2. deo) :
ULAZ: 	15
IZLAZ: 	Unesite broj poena iz zadataka (3. deo) :
ULAZ: 	7
IZLAZ: 	Osvojili ste ukupno 76 poena => dobili ste ocenu 8.
```

## Rešenje

```cpp
int broj_poena[5] = {-1, -1, -1, -1, -1};
bool broj_poena_nije_validan;
int suma;

void setup() {
  Serial.begin(9600);
}

void loop() {
  for(int i = 0; i < 5; i++){
    //mehanizam zastite ulaza
    do{
      //ciscenje bafera pre novog upita
      while(Serial.available())
        Serial.read();

      //Nov unos
      broj_poena_nije_validan = false;
      Serial.print("\nUnesite broj poena iz ");
      switch(i){
        case 0:{
          Serial.print("teorije (1. deo) :");
          while(Serial.available()==0);
            delay(100);
          broj_poena[i] = Serial.parseInt();
          if(broj_poena[i] > 25 || broj_poena[i] < 0)
            broj_poena_nije_validan = true;
          break;
        }
        case 1:{
          Serial.print("teorije (2. deo) :");
          while(Serial.available()==0);
            delay(100);
          broj_poena[i] = Serial.parseInt();
          if(broj_poena[i] > 25 || broj_poena[i] < 0)
            broj_poena_nije_validan = true;
          break;
        }
        case 2:{
          Serial.print("zadataka (1. deo) :");
          while(Serial.available()==0);
            delay(100);
          broj_poena[i] = Serial.parseInt();
          if(broj_poena[i] > 20 || broj_poena[i] < 0)
            broj_poena_nije_validan = true;
          break;
        }
        case 3:{
          Serial.print("zadataka (2. deo) :");
          while(Serial.available()==0);
            delay(100);
          broj_poena[i] = Serial.parseInt();
          if(broj_poena[i] > 16 || broj_poena[i] < 0)
            broj_poena_nije_validan = true;
          break;
        }
        case 4:{
          Serial.print("zadataka (3. deo) :");
          while(Serial.available()==0);
            delay(100);
          broj_poena[i] = Serial.parseInt();
          if(broj_poena[i] > 25 || broj_poena[i] < 0)
            broj_poena_nije_validan = true;
          break;
        }
      }
    }while(broj_poena_nije_validan);
  }

  //sumiranje kolokvijuma
  suma = 0;
  for(int i = 0; i < 5; i++){
    suma += broj_poena[i];
  }

  Serial.write('\n');
  Serial.print("Osvojili ste ");
  Serial.print(suma);
  Serial.print(" poena => ");
 
  if(suma < 50){
    Serial.println("niste polozili ispit.");
  }else if(suma < 61){
    Serial.println("dobili ste ocenu 6.");
  }else if(suma < 71){
    Serial.println("dobili ste ocenu 7.");
  }else if(suma < 81){
    Serial.println("dobili ste ocenu 8.");
  }else if(suma < 91){
    Serial.println("dobili ste ocenu 9.");
  }else{
    Serial.println("dobili ste ocenu 10.");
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


