MCLR pin obezbjedjuje 2 funkcionalnosti: 
  1. RESET uredjaja
  2. PROGRAMIRANJE i DEBAGOVANJE uredjaja

Ako trenutno nismo u rezimu PROGRAMIRANJA i DEBAGOVANJA, dovoljno bi bilo i povezivanje MCLR pina na VDD ali je bolja praksa imati zastitne komponente u vidu otpornika i kondenzatora koji bi smanjili osjetljivost ulaza MCU na lazna resetovanja koja se desavaju usljed naglih promjena napona. <br />
Tipicna konfiguracija bi u tom slucaju bila kao na slici ispod <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/df5d6276-abe8-4772-8316-30b0cb289d2c) <br />
Za RESET uredjaja potrebno je na MCLR pin dovesti VSS(GND) te je u tu svrhu koristen NO taster.
Ovaj taster je preko svojih kratko-spojenih ulaza 1&2 spojen na VSS(GND), a na kratko-spojene prikljucke 3&4 povezan je MCLR(Za normalan polozaj slide-switcha koji odgovara normalnom radu MCU). <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/f4cb625f-61f7-4c71-8f43-198a8f139938) <br />
Pritiskom na taster dolazi do kratkog spoja svih prikljucaka cime se priključci 3&4 vode na GND, a samim tim i na MCLR ulaz biva doveden nizak logicki nivo. <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/e3afb865-5bd1-4a7d-addd-3fd4a10b23f7)
 <br />
 <br />
Tokom programiranja uredjaja potrebno je imati nesto drugaciju konfiguraciju zastitog predkola. Tako je na primjer potrebno izolovati kondenzatore od MCLR pina tokom ovog rezima. <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/5d3749dc-d65d-4b91-843b-3b0eea6bffe4) <br />
U nasem slucaju, ova funkcionalnost je realizovana preko slide-switcha. 
Postavljanjem slide-switcha u NO polozaj, povezali smo MCLR sa VDD preko 10k. <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/91b981ec-c727-402f-bc36-e1a55ef043bf) <br />
 <br />
 <br />


