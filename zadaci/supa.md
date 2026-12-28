# Supa sa slovima

U tanjiru je supa sa slovima, a gost želi od njih da složi poruku.
Napisati program koji preko serijskog terminala prvo prima slova koja plivaju
u supi (najviše 60 karaktera), a zatim poruku koju gost želi da napiše
(najviše 30 karaktera). U oba unosa broje se samo slova, bez obzira na
veličinu; svi ostali karakteri se zanemaruju.

- Ako u supi ima dovoljno slova za celu poruku, ispisuje se
  „Moze! U tanjiru ostaje jos N slova za rucak.“
- Inače se ispisuju sva slova koja nedostaju, abecednim redom, svako sa brojem
  komada koji fali u zagradi, razdvojena zarezom. Zatim se ispisuje
  „Dodaj jos testenine!“

Nakon toga program ponovo traži slova za novu čorbu.

## Primer

```text
IZLAZ: Sta pliva u supi?
ULAZ:  volimeaaa
IZLAZ: Sta zelis da napises?
ULAZ:  Volim te!
IZLAZ: Nedostaju slova: t(1)
       Dodaj jos testenine!
IZLAZ: Sta pliva u supi?
ULAZ:  Zdravo svete
IZLAZ: Sta zelis da napises?
ULAZ:  voda
IZLAZ: Moze! U tanjiru ostaje jos 7 slova za rucak.
```

## Rešenje

U Serial Monitoru izaberite opciju **Newline**.

```cpp
int broj[26];

void setup() {
  Serial.begin(9600);
}

String ucitaj(int najvise) {
  while (Serial.available() == 0);
  String tekst = Serial.readStringUntil('\n');
  return tekst.substring(0, najvise);
}

// dodaje korak za svako slovo i vraca broj slova
int prebroj(String tekst, int korak) {
  int slova = 0;
  for (unsigned int i = 0; i < tekst.length(); i++) {
    if (isAlpha(tekst[i])) {
      broj[tolower(tekst[i]) - 'a'] += korak;
      slova++;
    }
  }
  return slova;
}

void loop() {
  memset(broj, 0, sizeof(broj));

  Serial.println("Sta pliva u supi?");
  int uSupi = prebroj(ucitaj(60), 1);

  Serial.println("Sta zelis da napises?");
  int uPoruci = prebroj(ucitaj(30), -1);

  bool fali = false;
  for (int i = 0; i < 26; i++) {
    if (broj[i] < 0) {
      Serial.print(fali ? ", " : "Nedostaju slova: ");
      Serial.print(char('a' + i));
      Serial.print("(");
      Serial.print(-broj[i]);
      Serial.print(")");
      fali = true;
    }
  }

  if (fali) {
    Serial.println("\nDodaj jos testenine!");
  } else {
    Serial.print("Moze! U tanjiru ostaje jos ");
    Serial.print(uSupi - uPoruci);
    Serial.println(" slova za rucak.");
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


    block.appendChild(button);
  });
});
</script>

