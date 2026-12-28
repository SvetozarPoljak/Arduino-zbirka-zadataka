# Formiranje ocene na osnovu broja poena

Napisati program koji omogućava korisniku unos broja poena osvojenih na ispitu 
i na osnovu unete vrednosti izračunava i prikazuje ocenu.

## Primer

```text
IZLAZ: 	Unesite broj poena:
ULAZ: 	73
IZLAZ: 	Uneli ste 73 poena => dobili ste ocenu 8.
```

## Rešenje

```cpp
int broj_poena = -1;

void setup() {
  Serial.begin(9600);
}

void loop() {
  //mehanizam zastite ulaza
  do{
    //ciscenje bafera pre novog upita
    while(Serial.available())
      Serial.read();

    //Nov unos
    Serial.println("Unesite broj poena:");
    while(Serial.available()==0);
    delay(100);
    broj_poena = Serial.parseInt();
  }while(broj_poena < 0 || broj_poena > 100);

  Serial.write('\n');
  Serial.print("Uneli ste ");
  Serial.print(broj_poena);
  Serial.print(" poena => ");
 
  if(broj_poena < 50){
    Serial.println("niste polozili ispit.");
  }else if(broj_poena < 61){
    Serial.println("dobili ste ocenu 6.");
  }else if(broj_poena < 71){
    Serial.println("dobili ste ocenu 7.");
  }else if(broj_poena < 81){
    Serial.println("dobili ste ocenu 8.");
  }else if(broj_poena < 91){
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

