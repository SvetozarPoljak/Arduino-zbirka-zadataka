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

