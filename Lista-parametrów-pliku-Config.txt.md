* [Parametry sieci](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-sieci)
* [Parametry dmuchawy](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-dmuchawy)
* [Detektor zera](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#detektor-zera)
* [Zegar RTC](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#zegar-rtc)
* Autolato
* Czujniki
* Parametry podajnika
* Parametry pracy pieca 
* Algorytm RR
* Algorytm RRM
* Algorytm RRM2
* Algorytm zasypowy
* Termostat, regulator 
* CO
* CWU
* Zawór Czterodrogowy


### Parametry sieci

`NET_IP=192.168.2.4`

`NET_MAC=1A1B1C1D1E1F`

`NET_BRAMA=192.168.2.1`

`NET_MASKA=255.255.255.0`

`NET_DNS=192.168.2.1`

Parametry sieci: adres IP Lucjana, adres MAC modułu ethernet shield, brama domyślna, maska podsieci i adres serwera DNS:

### Parametry dmuchawy


`DM_OFFSET = 0`

Offset dmuchawy. Może przybierać wartości dodatnie lub ujemne. Ustawić odpowiednią wartość, jeśli na najniższych biegach dmuchawa się zatrzymuje, lub osiąga maksymalne obroty zanim zostanie ustawiony najwyższy bieg. 

`DM_INWERSJA_PWM = 0`

Przyjmuje wartości 0 lub 1. Jeśli dmuchawa działa odwrotnie, tzn. na niskich biegach szybko, na wysokich wolno, to trzeba ustawić na 1. 

`DM_MODULACJA = 1`

Przyjmuje wartości 0 lub 1. Dla 0 nie ma modulacji prądu dla rozruchu silnika dmuchawy, dopalania, tła i podniesienia mocy. Jeśli ustawiono na 1, można zmieniać parametry: `DM_PLUS_CZAS =` `DM_PLUS_MOC =` `DM_DOPALANIE_CZAS =` `DM_DOPALANIE_MOC =` `DM_TLO_MOC =` ([Algorytm RRM](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-rrm)

`DM_TYP=0`

Algorytm regulacji mocy dmuchawy. Przyjmuje wartości 0 lub 1. 1 to tryb nowy, bardziej stabilny, ale nie z każdą dmuchawą działa poprawnie. 

`DM_ROZRUCH_CZAS =`

Przez jaki czas silnik dmuchawy wchodzi na zadane obroty. Wartość w sekundach. 

`DM_ROZRUCH_MOC =`

Jaką moc można podać na silnik podczas rozruchu nie ryzykując zbyt dużego obciążenia. Wartości od 0 do 100. 

### Detektor Zera

`DETEKTOR_TESTUJE_BEZPIECZNIK=1`

Jeśli zostanie przepalony bezpiecznik zabezpieczający peryferia – pompki, sterownik zaw. 4D, podajnik (na schemacie 1A, na szynie zasilającej moduł _RELAY, opcja 2 – wentylator AC z AVT1679), to włączy się alarm. Można ustawić na 0 jeśli nie ma tego bezpiecznika lub detektor zera został włączony przed nim. 


### Zegar RTC

`RTC_ZIMA=1`

Przełączenie zegara na czas zimowy. Przyjmuje wartości 0 lub 1, gdzie 1 to czas zimowy. 

`RTC=2017-04-07 12:13:14`

`RTC_DATA=2017-04-07`

`RTC_CZAS=12:13:14`

Jeśli zegar nie może pobrać czasu z Internetu, można ustawić datę i czas lub samą datę i sam czas ręcznie. 


### Autolato

`AUTOLATO_TEMP = 0`

Temperatura zewnętrzna po osiągnięciu której piec wchodzi w tryb lato. 

`AUTOLATO_HISTEREZA = 15`

Histereza powrotu sterownika do trybu zimowego. Wartość podawana w dziesiętnych °C (tutaj 1,5 °C). Domyślna histereza dla autolato to 1,5

`AUTOLATO_TWEW = 0`

Alternatywnie, można określić temperaturę wewnętrzną, po osiągnięciu której sterownik przejdzie w tryb lato. 

`AUTOLATO_TRYB = 0`

Może przyjmować wartości 0 lub WYL_ALGO. Jeśli ustawiono WYL_ALGO, to po wejściu w tryb lato piec zostanie wyłączony. 

### Czujniki

`T_MAPUJ_Z_ECOAL=1`

`T_MAPUJ_Z_BRULI=1`

Wartości 0 lub 1. Jeśli 1 – pobiera dane z czujników temperatury sterowników Ecoal lub Bruli po RS232.

`TPIEC=DALLAS[1234567891234567]`

`TZEW=DALLAS[1234567891234567]`

`TPIEC=DALLAS[1234567891234567]`

`TPOWROT=DALLAS[1234567891234567]`

`TPODAJNIK=DALLAS[1234567891234567]`

`TCWU=DALLAS[1234567891234567]`

`T1=DALLAS[1234567891234567]`

Przykład mapowania czujników dallas. Identyfikatory czujników dostępne pod adresem http://adres_ip_lucjana/dallas. 

`TSPALINY = MAX31855[0]`

Mapowanie czujnika temperatury spalin. Może przyjmować wartości `MAX31855[0]`, `MAX6675[0]`, `MAX6675[48.1]` (zmapowanie na pinie CS=48 i z włączonym filtrowaniem. Stosuje się w przypadku, gdyby trzeba było podłączyć drugą termoparę, np. czujnik żaru w retorcie). Ustawić w zależności od posiadanego modelu termopary. 

### Parametry podajnika
### Parametry pracy pieca 
### Algorytm RR
### Algorytm RRM

`DM_PLUS_CZAS =`

Wartość w sekundach. Dodaje podaną w następnym punkcie ilość mocy nadmuchu na podany czas. Przydaje sie podczas rozpalania nowej dawki gdyż ogranicza kopcenie. 

`DM_PLUS_MOC =`

Wartości 0-100. Dodaje podaną ilość mocy nadmuchu na czas określony w poprzednim punkcie.

`DM_DOPALANIE_CZAS =`

Czas dopalania, w sekundach. Po zakończeniu cyklu palenia dmuchawa podaje jeszcze przez podany tu czas powietrze. Poprawia to proces spalania, zmniejsza ilość spieków. 

`DM_DOPALANIE_MOC =`

Wartości 0-100. Moc z jaką będzie chodzić dmuchawa w dopalaniu. 

`DM_TLO_MOC =`

Możliwość ustawienia mocy nadmuchu dla tła. Parametr tło umożliwia poprawę parametrów spalania. Po zakończeniu pracy pieca przez pewien czas jest podawana większa ilość paliwa i powietrza niż wynikałoby to z podtrzymania. Cytat wyjaśniający działanie, za http://forum.bolecki.pl/index.php?topic=290.0: Jeśli nie ma problemu z "normalnym" paleniem. tj piec pracuje spokojnie w szerokim zakresie mocy, palnik się nie zapada i nie przesypuje to można się pobawić tłem. Ogólnie powinno poprawić jakość spalania, ilość sadzy na wymienniku powinna się zmniejszyć- na jej miejsce powinien pojawić się szary pył łatwiejszy do czyszczenia. Spalanie powinno pozostać na podobnym lub nieznacznie wyższym poziomie. W kwestii palenia w lecie to większość głosów jest za tym aby tło wyłączyć.   

### Algorytm RRM2
### Algorytm zasypowy

`ZASYPOWY_MOC=30`

Wartości 0-100. Parametr mocy dla kotłów zasypowych, bez podajnika. 


### Termostat, regulator 
### CO
### CWU
### Zawór Czterodrogowy
