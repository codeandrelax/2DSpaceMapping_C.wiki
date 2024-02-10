Na ovoj wiki stranici se nalazi kratak opis i izgled kućišta svih komponenti korištenih za izradu štampane ploče. Detaljniji opis bitnijih kompomnenata se nalazi na njihovoj wiki stranici.

## Mikrokontroler

Mikrokontroler koji koristimo na našoj štampanoj ploči je PIC24FJ64GA002-I/SP i on je through-hole komponenta. Riječ je o 16-bitnom mikrokontroleru sa 28 pinova, a detaljnije o njemu se može pročitati na [linku](https://github.com/codeandrelax/2DSpaceMapping_C/wiki/PIC24FJ64GA002-MCU#osnovna-svojstva-28-pin-mcu)
![uc_kuciste](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/84765d4e-04f2-4e27-bde4-3ba6ec86f429)    
_Slika 1.1_ Kućište mikrokontrolera

## Wi-Fi modul - 802.11

Wi-Fi modul koji koristimo je WRL-17146 i on je modularna komponenta, koju ćemo sa našom pločicom spajati pomoću ženskih pinova. Za komunikaciju sa njim može se koristiti SPI, SDIO i UART komunikacija, a mi ćemo koristiti UART komunikaciju. Detaljnije o Wi-Fi modulu, njegovim osobinama i načinima komunikacije na [linku](https://github.com/codeandrelax/2DSpaceMapping_C/wiki/8266-Wi%E2%80%90Fi-Modul-%E2%80%90-WRL%E2%80%9017146)
![wifi_kuciste](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/d622313c-9a84-4f3a-925d-21bb83d70c6c)  
_Slika 1.2_ Wi-Fi modul

## Ostale komponente

### Soket za mikrokontroler

Da bismo postigli modularnost na pločici i lakše uklapanje komponenti, za spajanje mikrokontrolera ćemo koristiti soket. Ovaj soket će se trough-hole tehnologijom zalemiti za štampanu pločicu, te će se u taj soket umetati mikrokontroler. Model soketa je 1-2199298-9.

![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/9e603a1d-554b-4e6c-a7a5-7f59b5dceb06)   
_Slika 1.3_ Izgled soketa za mikrokontroler

### Ženski pin header

Na našoj pločici ćemo kosititi određeni broj ženskih pin header-a, koji će nam takođe omogućiti modularnost. On se lemi trough-hole tehnologijom i njegov model je HDR100IMP40F-G-V-TH
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/59ccb598-3f5a-4413-9ef6-bbc60bbf10bd)   
_Slika 1.4_ Ženski pin header

### Muški pin header

Uz ženski pin header, koristićemo i određeni broj muških pin header-a, koji se takođe lemi trough-hole tehnologijom. Njegov model je HDR100IMP40M-G-V-TH

![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/515176ec-7d2f-4c3e-b81c-615faac08399)   
_Slika 1.5_ Muški pin header

### Prekidač

Koristićemo prekidač koji ima 2 stanja i 3 izvoda, da bismo mogli da odredimo da li će nam MCLR pin omogućavati reset mikrokontrolera ili programibilni način rada. Prekidač je trough hole komponenta koja se pomjera iz jednog stanja u drugo pomoću takozvanog klizanja (slide switch). Model komponente je SLW-883935-2A-D.

![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/431a8a5c-7f71-4db8-ade1-aa0e036b9e29)  
_Slika 1.6_ Kućište prekidača

### Dugme

Da bismo fizički resetovali mikrokontroler, na ploču ćemo staviti dugme, koje pomoću pritiska spaja grane kola na koje je spojen. Koristimo dugme sa 4 pina koja se leme trough hole tehnologijom, a model dugmeta je TS02-66-50-BK-100-SCR-D. 
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/75744734/5346f558-1f8a-4054-b207-ddd40ab401c1)   
_Slika 1.7_ Kućište dugmeta

### Otpornik

...

### Kondenzator

...
