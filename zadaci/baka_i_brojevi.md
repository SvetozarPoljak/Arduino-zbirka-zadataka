# Baka i brojevi

Baka ne vidi dobro cifre, pa joj telefon čita brojeve naglas. Napisati program koji preko serijskog terminala prima niz cifara (najviše 10) 
i ispisuje svaku cifru rečju (nula, jedan, dva, tri, cetiri, pet, sest, sedam, osam, devet), razdvojeno razmakom. 
Ako unos sadrži bilo šta osim cifara, ispisuje se "Baka ne razume slova, samo brojeve.". Nakon toga program očekuje novi unos.

## Primer

```text
IZLAZ: Unesite broj:
ULAZ:  112
IZLAZ: Baka cita: jedan jedan dva
IZLAZ: Unesite broj:
ULAZ:  12a
IZLAZ: Baka ne razume slova, samo brojeve.
```

## Rešenje

```cpp
char broj[10];

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  Serial.println("Unesite broj: ");
  while(Serial.available()==0);
  delay(100);

  int duzina = 0;
  bool razume = true;
  while(Serial.available()){
    if(duzina < 10){
      broj[duzina] = Serial.read();
      duzina++;
    }
    else
      Serial.read();
  }

  
  for(int i = 0; i < duzina; i++){
    if(broj[i] < '0' || broj[i] > '9'){
      razume = false;
      break;
    }
  }

  if(razume){
    Serial.print("Baka cita: ");
    for(int i = 0; i < duzina; i++){
      switch(broj[i]){
        case '0':
        {
          Serial.print("nula ");
          break;
        }
        case '1':
        {
          Serial.print("jedan ");
          break;
        }
        case '2':
        {
          Serial.print("dva ");
          break;
        }
        case '3':
        {
          Serial.print("tri ");
          break;
        }
        case '4':
        {
          Serial.print("cetiri ");
          break;
        }
        case '5':
        {
          Serial.print("pet ");
          break;
        }
        case '6':
        {
          Serial.print("sest ");
          break;
        }
        case '7':
        {
          Serial.print("sedam ");
          break;
        }
        case '8':
        {
          Serial.print("osam ");
          break;
        }
        case '9':
        {
          Serial.print("devet ");
          break;
        }
      }
    }
  }else{
    Serial.print("Baka ne razume slova, samo brojeve.");
  }
  Serial.print('\n');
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

