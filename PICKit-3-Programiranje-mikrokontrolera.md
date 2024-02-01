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
