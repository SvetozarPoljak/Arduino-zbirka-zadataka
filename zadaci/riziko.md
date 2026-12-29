# Riziko – bitka kockicama

Napisati program koji simulira bitku kockicama po uzoru na društvenu igru
Riziko. Prvi igrač je **napadač**, a drugi **branilac**.

## Izbor broja kockica

Napadač u gornjem redu displeja tasterima **UP** i **DOWN** bira broj kockica
(od 1 do 10) i potvrđuje izbor tasterom **SELECT**.

## Bacanje kockica

Na poslednjoj poziciji u redu smenjuju se slučajni brojevi od 1 do 6, na
svakih 100 ms. Pritiskom na **SELECT** kockica se zaustavlja, njena vrednost
se ispisuje uz poruku `poslednja:` i prelazi se na sledeću.

Kada napadač baci sve kockice, branilac u donjem redu na isti način bira broj
kockica i baca ih.

## Rezultat bitke

Kada su bačene sve kockice, pritiskom na **SELECT**:

1. Kockice oba igrača sortiraju se od najveće ka najmanjoj i prikazuju na
   displeju tri sekunde.
2. Porede se parovi: najveća sa najvećom, druga sa drugom i tako redom.
   Neuparene kockice se zanemaruju.
3. U svakom paru igrač sa manjim brojem gubi jedan tenkić. Ako su brojevi
   jednaki, tenkić gubi **napadač**.
4. Na displeju se ispisuju gubici oba igrača.

Pritiskom na taster **RIGHT** počinje nova runda.

## Primer

Napadač je dobio `6 4 2`, a branilac `5 4`.

| Par | Napadač | Branilac | Gubi tenkić |
|---|---|---|---|
| 1 | 6 | 5 | branilac |
| 2 | 4 | 4 | napadač |

Kockica `2` nema par, pa se zanemaruje. Ispis na displeju:

```text
|Prvi: -1        |
|Drugi: -1       |
```

## Rešenje

```cpp
#include <LiquidCrystal.h>
#define SELECT 1
#define LEFT 2
#define UP 3
#define DOWN 4
#define RIGHT 5
#define NONE 0

#define SHIELD 0

#define MAX 10

// Digitalni pinovi koje display koristi
// 8-RS, 9-E, 4-DB4, 5-DB5, 6-DB6, 7-DB7
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

//promenljive za softversko diferenciranje
byte stara_vrednost, nova_vrednost;

//broj kockica prvog i drugog igraca
int broj_kockica_prvog, broj_kockica_drugog;

//indikator da je prvi igrac izabrao broj kockica
bool prvi_odabrao = false;

//indikator da je drugi igrac izabrao broj kockica
bool drugi_odabrao = false;

bool runda_je_evaluirana = false;

//SELECT u programu ima vise uloga, potrebni su nam 
//indikatori za svaki od njih
//  1. prvi_je_bacio_kockice
bool prvi_je_bacio_kockice = false;
int trenutno_se_baca_kockica_prvog_broj = 0;
//  2. drugi_je_bacio_kockice
bool drugi_je_bacio_kockice = false;
int trenutno_se_baca_kockica_drugog_broj = 0;

//za sortiranje ce biti potrebni nizovi u koje cemo sortitati kockice
int kockice_prvog[MAX];
int kockice_drugog[MAX];

void setup() {
  // inicijalizacija displeja
  lcd.begin(16, 2);
  randomSeed(analogRead(A1));
  
  stara_vrednost = NONE;
  nova_vrednost = NONE;
  
  broj_kockica_prvog = 1;
  broj_kockica_drugog = 1;
  
  for(int i = 0; i < MAX; i++){
    kockice_prvog[i] = 0;
    kockice_drugog[i] = 0;
  }
  lcd.print(broj_kockica_prvog);
}
void loop() {

  //softversko diferenciranje
  nova_vrednost = ocitajTaster();
  /******za fizicke plocice treba da se doda mali delay nakon ocitavanja******/
  delay(50);
 
  if(nova_vrednost != stara_vrednost){
   
    switch(nova_vrednost){
      
      /*U gornjem redu LCD displeja ispisuje se broj kockica koje baca 
      prvi igrač (napadač) i 
      */
      /*broj kockica se podešava pritiskom na tastere 
      UP i DOWN.
      */
      case UP:
      {
        //ukoliko prvi igrac jos nije odabrao broj kockica
        if(prvi_odabrao == false){
          lcd.setCursor(0,0);
          if(broj_kockica_prvog < MAX)  
            broj_kockica_prvog++;
          lcd.print(broj_kockica_prvog);
        }else if(drugi_odabrao == false) //ukoliko drugi igrac jos nije izabrao broj kockica
        {
          lcd.setCursor(0, 1);
          if(broj_kockica_drugog < MAX)
            broj_kockica_drugog++;
          lcd.print(broj_kockica_drugog);
        }else{
          // ne radimo nista!
        }
        break;
      }// UP
      case DOWN:
      {
        //ukoliko prvi igrac jos nije odabrao broj kockica
        if(prvi_odabrao == false){
          lcd.setCursor(0,0);
          if(broj_kockica_prvog > 1)
            broj_kockica_prvog--;
          lcd.print(broj_kockica_prvog);
          lcd.print(' ');
        }else if(drugi_odabrao == false) //ukoliko drugi igrac jos nije izabrao broj kockica
        {
          lcd.setCursor(0, 1);
          if(broj_kockica_drugog > 1)
            broj_kockica_drugog--;
          lcd.print(broj_kockica_drugog);
          lcd.print(' ');
        }else{
          // ne radimo nista!
        }
        break;
      }// DOWN
      case SELECT:
      {
        /*
        Nakon izbora broja kockica, pritiskom tastera SELECT počinje 
        bacanje kockica. Prilikom bacanja, na odgovarajudoj poziciji 
        na displeju se smenjuju cifre 1-6 frekvencijom od 10Hz 
        (tj. pauza između dve uzastopne promene iznosi 100ms).
        */
        
        /*Pritiskom na taster SELECT, zaustavlja se "obrtanje" kockice, 
        na displeju ostaje vrednost koja je bila u trenutku 
        pritiska tastera i prelazi se na bacanje sledede kockice.
        */
        if(!prvi_odabrao){
          prvi_odabrao = true;
        }
        else if(prvi_je_bacio_kockice){
          if(!drugi_odabrao){
            drugi_odabrao = true;
          }
        }
        if(prvi_je_bacio_kockice == false){
          while(!prvi_je_bacio_kockice){
            int tmp = 0;
            //loop je dovoljno brz da je povratna vrednost ocitajTaster() idalje daje SELECT
            //stoga cekamo da se taster otpusti, pre nego sto cekamo sledeci 
            //njegov pritisak. bez sledeceg while-a, prva kockica se baca
            //pritiskom SELECT tastera koji je samo trebalo da zapocne bacanje
            while(ocitajTaster() != NONE);
            //delay(50);
            while(ocitajTaster() != SELECT){
              lcd.setCursor(15, 0);
              tmp = random(1,6+1);
              lcd.print(tmp);
              delay(100);           
            }
            kockice_prvog[trenutno_se_baca_kockica_prvog_broj] = tmp;
            
            //prikaz poslednje bacene
            lcd.setCursor(3,0);
            lcd.print("poslednja: ");
            lcd.setCursor(13,0);
            lcd.print(kockice_prvog[trenutno_se_baca_kockica_prvog_broj]);
            
            trenutno_se_baca_kockica_prvog_broj++;
            if(prvi_je_bacio_kockice == false 
               && trenutno_se_baca_kockica_prvog_broj == broj_kockica_prvog)
            {
              prvi_je_bacio_kockice = true;
              lcd.setCursor(0,1);
              lcd.print(broj_kockica_drugog);
            }
          }//while prvi nije bacio kockice
        }else if(drugi_je_bacio_kockice == false){
          while(!drugi_je_bacio_kockice){
            int tmp = 0;
            //loop je dovoljno brz da je povratna vrednost ocitajTaster() idalje daje SELECT
            //stoga cekamo da se taster otpusti, pre nego sto cekamo sledeci 
            //njegov pritisak. bez sledeceg while-a, prva kockica se baca
            //pritiskom SELECT tastera koji je samo trebalo da zapocne bacanje
            while(ocitajTaster() != NONE);
            //delay(50);
            while(ocitajTaster() != SELECT){
              lcd.setCursor(15, 1);
              tmp = random(1,6+1);
              lcd.print(tmp);
              delay(100);
            }
            kockice_drugog[trenutno_se_baca_kockica_drugog_broj] = tmp;
            
            //prikaz poslednje bacene
            lcd.setCursor(3,1);
            lcd.print("poslednja: ");
            lcd.setCursor(13,1);
            lcd.print(kockice_drugog[trenutno_se_baca_kockica_drugog_broj]);
            
            trenutno_se_baca_kockica_drugog_broj++;
            if(drugi_je_bacio_kockice == false 
               && trenutno_se_baca_kockica_drugog_broj == broj_kockica_drugog)
              drugi_je_bacio_kockice = true;
          }//while drugi nije bacio kockice
        }//if nisu bacene kockice
        /*
         Nakon bacanja za oba igrača, nakon ponovnog pritiska 
         tastera SELECT, program automatski računa rezultat bitke 
         na sledeci način: kockice se za oba igrača sortiraju po veličini
         od vedih ka manjim brojevima i posmatraju se parovi brojeva 
         koje su dobili različiti igrači, pri čemu se neuparene kockice 
         zanemaruju.
        */
        else if(!runda_je_evaluirana){
          //za sortitanje se koriste algoritmi za sortitanje
          //jedan od jednostavnijih je selection sort
          // 1. sortiranje prvog niza:
          for(int i = 0; i < broj_kockica_prvog - 1; i++){
            int temp = 0;
            //za svaki element ce se pogledati susedni sa desne strane,
            //ukoliko je element desno veci, zamenice se
            for(int j = i+1; j < broj_kockica_prvog; j++){
              temp = kockice_prvog[i];
              if(kockice_prvog[j] > kockice_prvog[i]){
                kockice_prvog[i] = kockice_prvog[j];
                kockice_prvog[j] = temp;
              }
            }
          }//selection sort prvog
          
          // 2. sortiranje drugog niza:
          for(int i = 0; i < broj_kockica_drugog - 1; i++){
            int temp = 0;
            //za svaki element ce se pogledati susedni sa desne strane,
            //ukoliko je element desno veci, zamenice se
            for(int j = i+1; j < broj_kockica_drugog; j++){
              temp = kockice_drugog[i];
              if(kockice_drugog[j] > kockice_drugog[i]){
                kockice_drugog[i] = kockice_drugog[j];
                kockice_drugog[j] = temp;
              }
            }
          }//selection sort drugog
          
          //kratak prikaz na lcdu se nije trazio u zadatku:
          lcd.clear();
          int x = 0;
          for(int i = 0; i < broj_kockica_prvog; i++){
            lcd.setCursor(x, 0);
            lcd.print(kockice_prvog[i]);
            x++;
          }
          x = 0;
          for(int i = 0; i < broj_kockica_drugog; i++){
            lcd.setCursor(x, 1);
            lcd.print(kockice_drugog[i]);
            x++;
          }
          delay(3000);
          
          // nakon sortiranja:
          /*posmatraju se parovi brojeva koje su dobili različiti igrači,
            pri čemu se neuparene kockice zanemaruju. 
            Za svaki par kockica, igrač koji je dobio manji broj gubi 
            jedan tenkid, a u slučaju nerešenog ishoda 
            pobeđuje igrač koji se brani (odnosno napadač gubi tenkid)
          */
          int prvi_izgubio = 0;
          int drugi_izgubio = 0;
          int za_posmatranje = min(broj_kockica_prvog, broj_kockica_drugog);
          for(int i = 0; i < za_posmatranje; i++){
            if(kockice_prvog[i] <= kockice_drugog[i])
              prvi_izgubio--;
            else
              drugi_izgubio--;
          }
          lcd.clear();      
          lcd.print("Prvi: ");
          lcd.setCursor(6, 0);
          lcd.print(prvi_izgubio);
          lcd.setCursor(0,1);
          lcd.print("Drugi: ");
          lcd.setCursor(7,1);
          lcd.print(drugi_izgubio);
          
          runda_je_evaluirana = true;
        }// else kada oba bace kockice
        break;
      }// SELECT
                
      //neki mehanizam povratka na pocetak
      case RIGHT:
      {
        runda_je_evaluirana = false;
        broj_kockica_prvog = 1;
        broj_kockica_drugog = 1;
  
        for(int i = 0; i < MAX; i++){
          kockice_prvog[i] = 0;
          kockice_drugog[i] = 0;
        }
        prvi_odabrao = false;
        drugi_odabrao = false;
        
        drugi_je_bacio_kockice = false;
        prvi_je_bacio_kockice = false;
        trenutno_se_baca_kockica_prvog_broj = 0;
        trenutno_se_baca_kockica_drugog_broj = 0;
        
        lcd.clear();
        lcd.print(broj_kockica_prvog);
        
        break;
      }
      default:
        break;
      
    }//switch
    stara_vrednost = nova_vrednost;
    
  }//if
}

byte ocitajTaster()
{
  int tmp = analogRead(0); //procitaj vrednost analognog ulaza A0
  byte pritisnuto = NONE;

  switch(SHIELD){
    case 0:
    {
      if (tmp > 635 && tmp < 650) //SELECT
        pritisnuto = SELECT;
      if (tmp > 405 && tmp < 420) //LEFT
        pritisnuto = LEFT;
      if (tmp > 95 && tmp < 110) //UP
        pritisnuto = UP;
      if (tmp > 252 && tmp < 270) //DOWN
        pritisnuto = DOWN;
      if (tmp < 10) //RIGHT
        pritisnuto = RIGHT;
      break;
    }
    case 1:{
      if (tmp > 800 && tmp < 840) //SELECT
        pritisnuto = SELECT;
      if (tmp > 610 && tmp < 630) //LEFT
        pritisnuto = LEFT;
      if (tmp > 195 && tmp < 210) //UP
        pritisnuto = UP;
      if (tmp > 400 && tmp < 420) //DOWN
        pritisnuto = DOWN;
      if (tmp < 5) //RIGHT
        pritisnuto = RIGHT;
      break;
    }
  }
  return pritisnuto;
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
