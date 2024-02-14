# RESET/PROGRAMM predkolo 🔁 MCU 
MCLR pin obezbjedjuje 2 funkcionalnosti: 
  1. RESET uredjaja
  2. PROGRAMIRANJE i DEBAGOVANJE uredjaja

### Normalan rezim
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
### Rezim programiranja i debagovanja
Tokom programiranja uredjaja potrebno je imati nesto drugaciju konfiguraciju zastitog predkola. Tako je na primjer potrebno izolovati kondenzatore od MCLR pina tokom ovog rezima. <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/5d3749dc-d65d-4b91-843b-3b0eea6bffe4) <br />
U nasem slucaju, ova funkcionalnost je realizovana preko slide-switcha. 
Postavljanjem slide-switcha u NO polozaj, povezali smo MCLR sa VDD preko 10k. <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/91b981ec-c727-402f-bc36-e1a55ef043bf) <br />
# WiFi socket 🔁 MCU
Povezivanje WiFi socketa i MCU je odradjeno u skladu sa zahtjevima WRL-17146 plocice sa ESP8266 cipom kao na slici ispod <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/66d229f8-f576-41cb-8057-e0f96e3b27f9)  <br />
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/918aca6d-18c1-4056-8667-6726f4348a77)  <br />
RESTART WiFi modula je takodje realizovan preko tastera. 
  - Prikljucci 1&2 su na GND
  - Prikljucci 3&4 su na VDD preko 10K
Pritiskom na taster, svi prikljucci bivaju spojeni na MASU (GND), cime se i prikljucak WiFi modula za RESET(NO 6) vodi na nizak logicki nivo, <br />
sto ce rezultovati resetom uredjaja.
# Edge connector 🔁 MCU
Preko edge connector-a dovodice se
  - VDD 3.3V
  - GND <br />
Te se sa MCU vode 2 linije ka edge connector-u i to za I2C komunikaciju preko I2C modula 1
  - SCL
  - SDA

# PCB Layout
![pcb](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/306f9997-5569-4991-85db-bdb45e95c725)

# PCB 3D View 
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/03a2bfcc-cf46-42e1-b7aa-dab7c68e95dd)
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/87cb87e2-eaeb-418d-8b88-63a1cbdf9dd2)
