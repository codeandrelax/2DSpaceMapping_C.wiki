Za potrebe našeg projekta, da bismo mogli da određujemo udaljenost auta od predmeta i izvršili skeniranje prostora, koristićemo 2 modula, a to su: 
* IR Distance Click 
* Microservo motor

# IR Distance Click

![izgled](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/e2bdbe9c-bb30-4107-9ecd-87d471688fc9)     
_Slika 1.1_ Izgled komponente IR Distance Click


IR Distance Click je kompaktni modul koji se koristi za određivanje baziranu na infracrvernoj emisiji. Na pločici se nalazi senzor za mjerenje udaljenosti kompanije _Sharp_ (GP2Y0A60SZ0F).

### GP2Y0A60SZ0F

Senzor se sastoji od 
* PSD (position sensitive detector) - detektora osjetljivog na razdaljinu, 
* IR LED - infracrvena LE dioda
* Kola za procesuiranje signala
 
![naponi](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/7fbda657-2328-4dfd-873c-a32f26a0bede)      
_Slika 2.1_ Preporučeni naponi za rad sa senzorom

![vremena](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/3d92fdbe-672a-4245-8391-2aefc73f0755)       
_Slika 2.2_ Prikaz vremena odziva senzora i prijema podataka


Udaljenost nekog objekta od IR Distance Click-a može se proračunati korištenjem analogno-digitalnog konvertora. 
Ova komponenta komunicira za mikrokontrolerom ponovu analognih vrijednosti preko OUT pina. OUT pin daje informaciju mikrokontroleru o postojanju objekta i njegove udaljenostim gdje je izlaz udaljenosti inverzno proporcionalna veličina, to jest, kako udaljenost raste, izlaz opada. 
Glavnom kontrolnom pinu senzora se može pristupiti preko pina EN, tako da preko tog pina obezbjeđujemo rad senzora. 

![pinovi](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/8c4f32f2-8034-45f4-89d7-a558c8cb9118)    
_Slika 2.3_ Raspored pinova na IR Distance Click

Pločica može da radi i na naponu 3.3V i na 5V, a za biranje sa kojim naponom se radi, koristi se PWR SEL jumper

![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/176ae6ba-f03f-46a0-b836-e620b02b5094)

_Slika 2.4_ Zavisnost izlaznog napona senzora od udaljenosti

Na slici 2.4 prikazana je zavisnost izlaznog napona senzora od udaljenosti predmeta od senzora. Postoje dvije krive za napajanje od 3,3V i 5V, respektivno. U našem slučaju posmatraćemo krivu za 3,3V. Uočljivo je da je karakteristika nelinearna, te da je izlazni napon za udaljenost od 10cm približno 1,9V.


# Servo motor- Servo High End Micro 

Servo motor je elektromehanički uredjaj. Prima [PWM](https://blog.wokwi.com/explore-pwm-with-logic-analyzer/) (Pulse Width Modulation) signale <br> i mjeri "on-time pulse width". Posjeduje takodje i potenciometar. <br> <br>
Na slici ispod, moye se vidjeti uobicajen hobi servo motor. Posjeduje 3 pina: <br>
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/a4bc88a0-884b-46af-a773-250f33cb7ed3)
<br>
<br>
# Kako kontrolisati servo motor?
Za kontrolu servo motor, šaljemo PWM signal fekvencije _**40Hz - 400Hz**_ na izlazni pin. <br> <br>
Kako se povecava frekvencija PWM signala, vrijeme potrebno da servo motor dostigne novu poziciju se smanjuje.<br>
_**400 Hz implicira kasnjenje od 2.5 ms**_ VS _**25 ms kasnjenje ( 40 Hz )**_.<br>
Ovo je ILI-ILI situacija izmedju veće preciznosti( 40 Hz ) i bržeg operisanja/reagovanja( 400 Hz ). <br> <br>
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/2b72b3d7-27f0-43d9-889c-1f748eaa7c63)
<br> <br>
![](https://cdn.getmidnight.com/84f7b02a8128f5f5775611244c24b941/2023/02/ServoGif.gif)
<br>
<br>
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/34f68b57-a811-4390-bcd2-a3a3a3cf28df)
<br>
## Servo motor ugao jedino zavisi od "ON time" signala 
Čak iako promijenimo frekvenciju sa 50 Hz na 100 Hz, servo motor ugao će ostati isti.<br>
Servo motor ipak nije pravi PWM-kontrolisani uređaj. <br> <br>

_**Primjer**_ <br>
A PWM signal with 2 ms on time and 2.5 ms period ( 80% dutycycle), delivers more power than a PWM signal with 2 ms on time and a 50 ms period ( 5% duty cycle).<br>
But the servo would resond in the same way for both PWM signals.
<br> <br>

`DUTY = ON_TIME * 100% / PERIOD` 
Model servo motora je Jamara, a poznati su po pouzdanosti, preciznosti i velikoj brzini odziva. Ovaj mali analogni servo motor može da se rotira približno 180 stepeni, to jest, po 90 stepeni u oba smjera. Uprkos svojoj veličini, ovaj servo motor ima jačinu kao većina servo motora standardne veličine. 
Servo motor ima tri izvoda: 
* Crveni - napajanje
* Narandžasti - upravljački PWM signal
* Smeđi - Uzemljenje

Radni napon servo motora je 4.8V, tj priblizno 5V, a napon može ići do 6V.
Frekvencija PWM signala je 50Hz, a ugao zakretanja zavisi od faktora popune signala. Da bismo motor okrenuli u početni ugao od 0 stepeni, to jeste da motor bude na sredini, potrebno je da pulsni signal traje 1.5ms, odnosno faktor popune treba biti 7.5%. Da bismo motor okrenuli za 90 stepeni u desno, potreban je signal koji traje 2ms, odnoso faktor popune treba biti 10%, dok je za okretanje motora za 90 stepeni u lijevo potreban signal trajanja 1ms, odnoso faktor popune je 5%.

 
![servo1](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/b50eb075-1cdf-4e6d-9025-7040378ab09c)

_Slika 3.1_ Izgled servo motora i komponenti koje dolaze uz njega