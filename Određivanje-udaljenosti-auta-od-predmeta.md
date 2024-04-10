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
_Slika 1.2_ Raspored pinova na IR Distance Click

Pločica može da radi i na naponu 3.3V i na 5V, a za biranje sa kojim naponom se radi, koristi se PWR SEL jumper