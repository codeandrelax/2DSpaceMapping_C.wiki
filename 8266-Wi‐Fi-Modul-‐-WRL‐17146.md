### Osnovni podaci

![17146-WiFi_Module_-_ESP8266__4MB_-01](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/7905d943-8c28-49ed-9729-81dcbeee3e71)   
_Slika 1.0_ - Fizička ploča WRL-17146 modula

Za Wi-Fi komunikaciju koristi se WRL-17146 ploča na kojoj se nalazi ESP8266 čip koji je osnovna komponenta ovog modula. Ova ploča je u suštini ESP-01 modul, dok se realizacija proizvođača "SparkFun" naziva WRL-17146. ESP8266 omogućava spajanje mikrokontrolera sa Wi-Fi mrežom time omogućavajući bežični prenos podataka u vidu TCP/IP komunikacije.
Neke od karakteristika ESP8266 čipa su:
* L106 32-bit RISC microprocesor koji radi na 80 MHz ili 160 MHz;
* 32 KiB instrukcijskog RAM-a;
* 32 KiB instrukcijskog keš RAM-a;
* 80 MiB RAM-a za korisničke podatke;
* 16 KiB RAM-a za sistemske podatke;
* Eksterna fleš memorija - do 16 MiB podržano; 
* IEEE 802.11 b/g/n Wi-Fi;
* 17 GPIO pinova;
* Podržan SPI (Serial Peripheral Interface);
* Podržan I2C (Inter-Integrated Circuit);
* Podržan UART (Universal Asynchronous Receiver-Transmitter);
* 10-bitni A/D konvertor;



### Pinovi
   
![pinovi_wifi](https://github.com/codeandrelax/2DSpaceMapping_C/assets/128309520/9bcd35f9-f0d4-4ae5-a73a-b7f4fee6f52b)     
_Slika 1.1_ - Pinovi modula ESP-01

Na prethodnoj slici dati su pinovi korištenog Wi-Fi modula, a to su:
1. GND - masa;
2. TX0 - Linija za slanje podataka preko UART-a;
3. GPIO2 - GPIO pin broj 2;
4. CHPD - Chip Enable pin; Omogućavanje čipa se vrši spajanjem pina na VCC;
5. GPIO0 - GPIO pin broj 0;
6. RST - Pin za resetovanje modula;
7. RXI - Linija za primanje podataka preko UART-a;
8. 3V - Linija za napajanje; Nominalna vrijednost je 3.3V;

### Potrošnja

Modul se može napajati sa naponom od 3V do 3.6V pri čemu je nominalna vrijednost napona napajanja 3.3V. Struja koji modul vuče se razlikuje u zavisnosti u kojem je režimu rada, tako da se i potrošnja mijenja u zavisnosti od režima rada. Prema dokumentaciji proizvođača imamo sljedeće podatke o potrošnji struje:
* Standby režim ~ 0.9uA;
* Operacioni režim ~ 0.60mA - 215mA;
* Prosjek ~ 80mA;

