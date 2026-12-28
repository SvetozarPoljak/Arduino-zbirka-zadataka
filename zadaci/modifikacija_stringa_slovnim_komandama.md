# Modifikacija stringa slovnim komandama

Napisati program koji čeka da korisnik putem serijskog terminala unese neki niz karaktera. Nakon
toga, od korisnika se traži da unese i jedan od sledećih simbola, od koga će zavisiti ispis na kraju:
'M' da umanji sva slova, 'V' da uveća sva slova ili 'O' da obrne veličinu svih slova. Ukoliko među 
unetim karakterima ima cifara, pri ispisu svaka treba da bude za 1 veća (pri čemu 9 prelazi u 0).
Ostali karakteri se ispisuju normalno. Nakon ispisa, program treba da bude u mogućnosti da primi novi
niz karaktera.

## Primer

```text
IZLAZ: Unesite niz karaktera:
ULAZ: 9ZdrAvo3?!
IZLAZ: Unesite operaciju:
ULAZ: O
IZLAZ: 0zDRaVO4?!
IZLAZ: Unesite niz karaktera:
...
```

## Rešenje

```cpp
#define MAX 10

char str[MAX];

void setup(){
  Serial.begin(9600);
}

void loop(){
  Serial.println("Unesite niz karaktera: ");
  while(Serial.available()==0){}
  delay(100);
  
  int n = 0;
  while(Serial.available()){
    if(n < MAX){
      str[n] = Serial.read();
      n++;
    }else{
      Serial.read();
    }
  }

  Serial.println("Unesite operaciju: ");
  while(Serial.available()==0){}

  bool greska = false;
  char operacija = Serial.read();
  switch(operacija){
    case 'O':
    {
      for(int i = 0; i < n; i++){
        if(str[i] >= 'A' && str[i] <= 'Z'){
          str[i] += 32;
        }else if(str[i] >= 'a' && str[i] <= 'z'){
          str[i] -= 32;
        }else if(str[i] >= '0' && str[i] < '9'){
          str[i]++;
        }else if(str[i] == '9'){
          str[i] = '0';
        } 
      }//for
      break;
    }
    case 'V':
    {
      for(int i = 0; i < n; i++){
        if(str[i] >= 'a' && str[i] <= 'z'){
          str[i] -= 32;
        }else if(str[i] >= '0' && str[i] < '9'){
          str[i]++;
        }else if(str[i] == '9'){
          str[i] = '0';
        } 
      }//for
      break;
    }
    case 'M':
    {
      for(int i = 0; i < n; i++){
        if(str[i] >= 'A' && str[i] <= 'Z'){
          str[i] += 32;
        }else if(str[i] >= '0' && str[i] < '9'){
          str[i]++;
        }else if(str[i] == '9'){
          str[i] = '0';
        } 
      }//for
      break;
    }
    default:{
      Serial.println("Pogresna komanda!");
      greska = true;
    }
  }//switch
  if(!greska){
    for(int i = 0; i < n; i++)
      Serial.write(str[i]);
    Serial.write('\n');  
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

