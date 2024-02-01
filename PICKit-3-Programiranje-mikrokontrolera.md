### Osnovni podaci o PICKit-u    
  
![pickit jpg](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/57dc32b9-ea52-478c-9523-865d83dddca7)   
_Slika 1.0_ PICKit 3 uređaj

PICKit je uređaj koji služi za programiranje i dibagovanje PIC i dsPIC mikrokontrolera. Njime se upravlja preko računara koristeći MPLAB X IDE softver. PICKit 3 koristi "In-Circuit Serial Programming™(ICSP™)" i "Enhanced In-Circuit Serial Programming 2-wire" serijske interface za programiranje mikrokontrolera. Na slici 1.0 označeni su dijelovi PICKit-a 3:
1. Dio za privjesak;
2. USB port;
3. Oznaka za pin 1;
4. Konektor za programiranje;
5. Indikacione LED diode;
6. Taster;

### Spajanje PICKit-a


![pickit_pinout](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/7ee44b60-8e16-4789-9406-1cf81fec6288)     
_Slika 1.1_ Pinovi PICKit-a 3

Na slici 1.1 prikazani su pinovi PICKit-a. Označeni pinovi se prosto spajaju na pinove sa istim imenima na strani mikrokontrolera, tako da MCLR pin sa PICKit-a odgovara MCLR pinu na mikrokontroleru, pinovi VDD/VSS na PICKit-u odgovaraju pinovima VDD/VSS na mikrokontroleru, itd. Fizički razmak između pinova iznosi 2.54mm ili 0.1".

### Indikacione LED diode

LED diode služe kao indikator stanja procesa PICKit-a i to:
1. Power (zelena) - Omogućeno je napajanje uređaja preko USB porta;
2. Active (plava) - Uređaj je spojen na USB port računara i komunikacioni link je aktivan;
3. Status - može biti:
    * Uspješan (zelena) - Spreman za početak programiranja ili je programiranje uspješno završeno;
    * Zauzet (narandžasta) - Uređaj je zauzet sa nekim procesom, npr. programiranje mikrokontrolera;
    * Greška (crvena) - Greška je nastala;

### Programiranje mikrokontrolera

Za programiranje mikrokontrolera koristićemo tzv. "Programmer-to-go" u okviru MPLAB X IDE softvera. Nakon pisanja koda za mikrokontroler potrebno je odabrati opciju "Programmer-to-go PICKit3" u okviru softvera kao na sljedećoj slici.

![pickit_ss](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/7d85db0d-cfb5-4e42-8b0c-c2fb0dfaa8ce)   
_Slika 1.2_ Opcija "Programmer-to-go" u okviru MPLAB X IDE softvera

Za korišćenje ugrađenog programera potrebno je pratiti sljedeće korake.
1. Spojiti PICKit 3 sa računarom preko USB porta;
2. Uvjeriti se da "Power" LED dioda svijetli. "Active" LED dioda blinka samo jednom kada je uređaj u "Programmer-to-go" režimu rada i kada je spreman za programiranje.
3. Spojiti ICSP pinove PICKit-a i mikrokontrolera. Uređaj koji se programira treba biti spojen sa napajanjem ako se ne napaja iz PICKit-a.
4. Pritisnuti taster na PICKit-u da bi se započelo programiranje.

Tokom programiranje "Status" LED dioda će svijetliti narandžasto dok se izvršava opracija. Zeleno "Status" svjetlo signalizira uspješnu operaciju dok crveno svjetlo signalizira neuspješno programiranje. Pored toga postoje i kodovi na LED diodama koji ukazuju na druga stanja uređaja. Kodovi su dati na sljedećoj slici.

![pickit_feedback](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/78ed241d-097a-4e01-a5c6-e7abcdbe4c61)   
_Slika 1.3_ Povratni kodovi PICKit-a
