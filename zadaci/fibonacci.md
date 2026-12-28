# Fibonačijevi brojevi

Napisati program koji preko serijskog porta ispisuje Fibonačijeve brojeve, 
svaki u posebnom redu. Između svaka 2 uzastopna ispisa napraviti pauzu u trajanju od 1s. 
Ispis treba zaustaviti neposredno pre prekoračenja opsega vrednosti.

## Primer

```text
ULAZ:  10
IZLAZ: 	1
IZLAZ: 	1
IZLAZ: 	2
IZLAZ: 	3
IZLAZ: 	5
IZLAZ: 	8
```

## Rešenje

```cpp
int n;

void setup(){
  Serial.begin(9600);
}

void loop(){
  //mehaizam koji ce obezbediti korektan unos
  do{
    n = -1;
    //ciscenje serijskog ulaza za upisivanje novih vrednosti
    while(Serial.available())
      Serial.read();

    //novi unos
    while(Serial.available()==0);
    delay(100);

    n = Serial.parseInt();
  }while(n < 0);

  int fib1, fib2;
  fib1 = 1;
  fib2 = 1;
  bool prvi_prolaz = true;
  int i = 0;
  int temp;
  while(fib2 < n){
    if(prvi_prolaz){
      prvi_prolaz = false;
      Serial.println(fib1);
      Serial.println(fib2);
      delay(1000);
    }else{
      if(i > 0){
        i = 0;
        Serial.println(fib1);
        Serial.println(fib2);
        delay(1000);
      }else{
        i++;
      }
    }
    temp = fib2;
    fib2 += fib1;
    fib1 = temp;
  } 
}
```
<script>
document.addEventListener("DOMContentLoaded", function() {
  document.querySelectorAll('pre').forEach(function(block) {
    var button = document.createElement('button');
    button.innerText = '📋';
    button.title = 'Kopiraj';
    button.style.cssText = 'position: absolute; top: 6px; right: 6px; cursor: pointer; padding: 2px; font-size: 16px; background: transparent; border: none; outline: none;';
    block.style.position = 'relative';
    button.addEventListener('click', function() {
      var codeElement = block.querySelector('code');
      var textToCopy = codeElement ? codeElement.innerText : block.innerText.replace('📋', '').replace('✅', '');    
      navigator.clipboard.writeText(textToCopy.trim()).then(function() {
        button.innerText = '✅';
        setTimeout(function() { button.innerText = '📋'; }, 2000);
      });
    });
    block.appendChild(button);
  });
});
</script>

