Za izradu projektnog zadatka autonomnog auta koristi je modularni edukacioni komplet kompanije Joy-Car. Komplet se sastoji iz odgovarajućih komponenti za sklapanje auta, odgovarajućih senzora, baterije, motora, te glavne pločice. 
![pločica](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/66cb2fce-3206-4560-938d-ce002f7a5f76)
                                _Slika 1. Postojeća štampana pločica iz kompleta_

Pločica na sebi ima odgovarajuće pinove za odgovarajuće senzore, motore, te napajanje.
Motori se kontrolišu pomoću ugrađenog PWM kontrolera, pomoću koga se pože kontrolisati brzina, smjer, kao i način kočenja.

![pwm](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/932e6185-96af-4c26-9dcd-b285efcb6ce0)      
                        _Slika 2. Funkcije i način dobijanja istih pomoću PWM signala_

I2C komunikacija na pločici se koristi za kontrolu infracrvenog senzora, te kontrolu motora (PWM kontroler). 
Za kontrolu sistema pomoću I2C  se koriste adrese 0x70 (za PWM kontroler), te 0x38 za (IR senzor).

Za napajanje se koristi naponski izvor u opsegu od 4.5V do 9V, koji se veže na BAT terminal, sa odgovarajućom polarizacijom. 

Na postojećoj pločici se takođe nalazi i edge-konektor na koji se priključuje micro:bit pločica sa odgovarajućim naznačenim pinovima. Pločica koju mi pravimo treba da ima takav raspored pinova. 

![microbit](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/09ef8ad6-4599-4401-b042-5828035af488)    
_Slika 3. Raspored pinova koje treba imati nova pločica_

Na ovoj slici vidimo koji pinovi se koriste za SPI i I2C komunikaciju, te ostali pinovi su, na primjer za napajanje, za uzemljenje, i tako dalje.