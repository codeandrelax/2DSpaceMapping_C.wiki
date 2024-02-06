### Zašto nam je potreban specifični konektor?

Na postojećoj ploćici koja dolazi u paketu Joy-Car nalazi se specifični ženski edge konektor sa 40 pinova (micro:bit edge connector).
Da bismo mogli da poveženo našu štampanu pločicu, moramo da imamo muški konektor sa isitm izvodom pinova, kao na postojećoj pločici. 
Pinovi su grupisani u određene sekcije, pa tako imamo 5 grupa po 4 spojena pina i 20 separatisanih pinova, kao što je prikazanon na slici ispod

  

![edge_pinout](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/a950baff-19d2-4bd9-963b-8740538755a7)

_Slika 1. Raspored pinova na edge konektoru_

### Realizacija konektora u KiCadu

Da bismo napravili pločicu koja će ispravno funckionisati, neophodno je da dimenzije i raspored pinova na konektoru na našoj plocici budu veoma precizni i da se podudaraju sa onima na postojećoj pločici.

Vodeći se tom idejom, pronašli smo specifičan otisak i simbol tog konektora za programski paket Eagle na [linku](https://github.com/proto-pic/micro-bit-eagle-libraries), te smo taj otisak i simbol uvezli u programski paket KiCad i provjerili njegovu funkcionalost. 


![simbol](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/5eddfc71-91ff-4cf2-9db2-c353ae8fc68f)

_Slika 2. Sibmol konektora i nazivi odgovarajućih pinova_

![otisak](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/0dde79ff-0323-4b93-8127-a93d21e8b096)

_Slika 3. Otisak konektora_