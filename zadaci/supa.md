# Supa sa slovima

U tanjiru je supa sa slovima, a gost želi od njih da složi poruku. Napisati program koji preko serijskog terminala 
prvo prima slova koja plivaju u supi (najviše 60 karaktera), a zatim poruku koju gost želi da napiše (najviše 30 karaktera). 
U oba unosa broje se samo slova, bez obzira na veličinu; svi ostali karakteri se zanemaruju. 
Ako u supi ima dovoljno slova za celu poruku, ispisuje se "Moze! U tanjiru ostaje jos N slova za rucak." 
Inače se ispisuju sva slova koja nedostaju, abecednim redom, svako sa brojem koliko komada fali u zagradi, razdvojena zarezom. 
Zatim se ispisuje "Dodaj jos testenine!" Nakon toga program ponovo traži slova za novu čorbu. 

## Primer

```text
IZLAZ: 	Sta pliva u supi?
ULAZ: 	volimeaaa
IZLAZ: 	Sta zelis da napises?
ULAZ: 	Volim te!
IZLAZ: 	Nedostaju slova: t(1)
        Dodaj jos testenine!
IZLAZ: 	Sta pliva u supi?
ULAZ:   Zdravo svete!
IZLAZ:  Sta zelis da napises?
ULAZ:   voda
IZLAZ:  Moze! U tanjiru ostaje jos 7 slova za rucak.
...
```

## Rešenje

```cpp
#define MAX_PORUKA 30
#define MAX_SUPA 60
#define RAZLIKUJ_MALA_I_VELIKA_SLOVA 0
#define BROJ_SLOVA 26

char poruka[MAX_PORUKA] = "";
char supa[MAX_SUPA] = "";

char pokrivenost_poruke[MAX_PORUKA];
char iskoriscenost_slova_supe[MAX_SUPA];
char nedostaju[MAX_PORUKA];
char broj_svakog_velikog_slova_abecede_koji_nedostaje[BROJ_SLOVA];
char broj_svakog_malog_slova_abecede_koji_nedostaje[BROJ_SLOVA];

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  while(Serial.available())
    Serial.read();

  for(int i = 0; i < MAX_PORUKA; i++){
    pokrivenost_poruke[i] = 0;
    nedostaju[i] = 0;
    poruka[i] = 0;
  }

  for(int i = 0; i < MAX_SUPA; i++){
    iskoriscenost_slova_supe[i] = 0;
    supa[i] = 0;
  }

  for(int i = 0; i < BROJ_SLOVA; i++){
    broj_svakog_malog_slova_abecede_koji_nedostaje[i] = 0;
    broj_svakog_velikog_slova_abecede_koji_nedostaje[i] = 0;
  }

  Serial.println("Sta pliva u supi?");
  while(Serial.available() == 0);
  delay(200);

  int supa_indx = 0;
  while(Serial.available()){
    char tmp = Serial.read();
    if(supa_indx < MAX_SUPA){
      if(tmp >= 'A' && tmp <= 'Z'){ 
        if(RAZLIKUJ_MALA_I_VELIKA_SLOVA)
          supa[supa_indx++] = tmp;
        else
          supa[supa_indx++] = tmp + 32;
      }else if(tmp >= 'a' && tmp <= 'z'){
        supa[supa_indx++] = tmp;
      }
    }
  }

  Serial.println("Sta zelis da napises?");
  while(Serial.available() == 0);
  delay(200);

  int poruka_indx = 0;
  while(Serial.available()){
    char tmp = Serial.read();
    if(poruka_indx < MAX_SUPA){
      if(tmp >= 'A' && tmp <= 'Z'){ 
        if(RAZLIKUJ_MALA_I_VELIKA_SLOVA)
          poruka[poruka_indx++] = tmp;
        else
          poruka[poruka_indx++] = tmp + 32;
      }else if(tmp >= 'a' && tmp <= 'z'){
        poruka[poruka_indx++] = tmp;
      }
    }
  }

  for(int i = poruka_indx; i < MAX_PORUKA; i++){
    pokrivenost_poruke[i] = 1;
  }

  for(int i = 0; i < poruka_indx; i++){
    for(int j = 0; j < supa_indx; j++){
      if(supa[j] == poruka[i] && !pokrivenost_poruke[i] 
         && !iskoriscenost_slova_supe[j]){
        iskoriscenost_slova_supe[j] = 1;
        pokrivenost_poruke[i] = 1;
        break;
      }
    }
  }

  bool pogodak = true;
  for(int i = 0; i < poruka_indx; i++){
    if(!pokrivenost_poruke[i]){
      pogodak = false;
    }
  }
  if(pogodak){
    Serial.print("Moze! U tanjiru ostaje jos ");
    int n = 0; 
    for(int i = 0; i < supa_indx; i++){
      if(iskoriscenost_slova_supe[i] == 0)
        n++;
    }
    Serial.print(n);
    Serial.println(" slova za rucak.");
  }else{
    Serial.print("Nedostaju slova: ");
    for(int i = 0; i < poruka_indx; i++){
      if(pokrivenost_poruke[i] == 0){
        nedostaju[i] = poruka[i];
      }
      for(int slovo = 0; slovo < BROJ_SLOVA; slovo++){
        if(nedostaju[i] >= 'A' && nedostaju[i] <= 'Z'){
          if(slovo == nedostaju[i] - 65){
            broj_svakog_velikog_slova_abecede_koji_nedostaje[slovo]++;
          }
        }else if(nedostaju[i] >= 'a' && nedostaju[i] <= 'z'){
          if(slovo == nedostaju[i] - 97){
            broj_svakog_malog_slova_abecede_koji_nedostaje[slovo]++;
          }
        }
      }
    }
    for(int slovo = 0; slovo < BROJ_SLOVA; slovo++){
      if(broj_svakog_velikog_slova_abecede_koji_nedostaje[slovo]){
        Serial.write(' ');
        Serial.write(slovo + 65);
        Serial.write('(');
        Serial.print((int)broj_svakog_velikog_slova_abecede_koji_nedostaje[slovo]);
        Serial.write(')');
      }
    }
    for(int slovo = 0; slovo < BROJ_SLOVA; slovo++){
      if(broj_svakog_malog_slova_abecede_koji_nedostaje[slovo]){
        Serial.write(' ');
        Serial.write(slovo + 97);
        Serial.write('(');
        Serial.print((int)broj_svakog_malog_slova_abecede_koji_nedostaje[slovo]);
        Serial.write(')');
      }
    }
    Serial.println("\nDodaj jos testenine!");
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
