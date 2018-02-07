* [Parametry sieci](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-sieci)
* [Parametry dmuchawy](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-dmuchawy)
* [Detektor zera](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#detektor-zera)
* [Zegar RTC](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#zegar-rtc)
* [Autolato](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#autolato)
* [Czujniki](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#czujniki)
* [Parametry podajnika](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-podajnika)
* [Parametry pracy pieca](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#parametry-pracy-pieca) 
* [Algorytm Ecoal](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-ecoal)
* [Algorytm RR](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-rr)
* [Algorytm RR2](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-rr2)
* [Algorytm RRM](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-rrm)
* [Algorytm zasypowy](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-zasypowy)
* [Termostat, regulator](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#termostat-regulator)
* [CO](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#co)
* [CWU](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#cwu)
* [Zawór Czterodrogowy](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#zawór-czterodrogowy)


### Parametry sieci

`NET_IP = 192.168.2.4`

`NET_MAC = 1A1B1C1D1E1F`

`NET_BRAMA = 192.168.2.1`

`NET_MASKA = 255.255.255.0`

`NET_DNS = 192.168.2.1`

Parametry sieci: adres IP Lucjana, adres MAC modułu ethernet shield, brama domyślna, maska podsieci i adres serwera DNS:

### Parametry dmuchawy


`DM_OFFSET = 0`

Offset dmuchawy. Może przybierać wartości dodatnie lub ujemne. Ustawić odpowiednią wartość, jeśli na najniższych biegach dmuchawa się zatrzymuje, lub osiąga maksymalne obroty zanim zostanie ustawiony najwyższy bieg. 

`DM_INWERSJA_PWM = 0`

Przyjmuje wartości 0 lub 1. Jeśli dmuchawa działa odwrotnie, tzn. na niskich biegach szybko, na wysokich wolno, to trzeba ustawić na 1. 

`DM_MODULACJA = 1`

Przyjmuje wartości 0 lub 1. Dla 0 nie ma modulacji prądu dla rozruchu silnika dmuchawy, dopalania, tła i podniesienia mocy. Jeśli ustawiono na 1, można zmieniać parametry: `DM_PLUS_CZAS =` `DM_PLUS_MOC =` `DM_DOPALANIE_CZAS =` `DM_DOPALANIE_MOC =` `DM_TLO_MOC =` ([Algorytm RR2](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#algorytm-rrm)

`DM_TYP = 0`

Algorytm regulacji mocy dmuchawy. Przyjmuje wartości 0 lub 1. 1 to tryb nowy, bardziej stabilny, ale nie z każdą dmuchawą działa poprawnie. 

`DM_ROZRUCH_CZAS =`

Przez jaki czas silnik dmuchawy wchodzi na zadane obroty. Wartość w sekundach. 

`DM_ROZRUCH_MOC =`

Jaką moc można podać na silnik podczas rozruchu nie ryzykując zbyt dużego obciążenia. Wartości od 0 do 100. 

### Detektor Zera

`DETEKTOR_TESTUJE_BEZPIECZNIK = 1`

Jeśli zostanie przepalony bezpiecznik zabezpieczający peryferia – pompki, sterownik zaw. 4D, podajnik (na schemacie 1A, na szynie zasilającej moduł _RELAY, opcja 2 – wentylator AC z AVT1679), to włączy się alarm. Można ustawić na 0 jeśli nie ma tego bezpiecznika lub detektor zera został włączony przed nim. 


### Zegar RTC

`RTC_ZIMA = 1`

Przełączenie zegara na czas zimowy. Przyjmuje wartości 0 lub 1, gdzie 1 to czas zimowy. 

`RTC = 2017-04-07 12:13:14`

`RTC_DATA = 2017-04-07`

`RTC_CZAS = 12:13:14`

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

`T_MAPUJ_Z_ECOAL = 1`

`T_MAPUJ_Z_BRULI = 1`

Wartości 0 lub 1. Jeśli 1 – pobiera dane z czujników temperatury sterowników Ecoal lub Bruli po RS232.

`TPIEC = DALLAS[1234567891234567]`

`TZEW = DALLAS[1234567891234567]`

`TWEW = DALLAS[1234567891234567]`

`TPIEC = DALLAS[1234567891234567]`

`TPOWROT = DALLAS[1234567891234567]`

`TPODAJNIK = DALLAS[1234567891234567]`

`TCWU = DALLAS[1234567891234567]`

`T1 = DALLAS[1234567891234567]`

Przykład mapowania czujników dallas. Identyfikatory czujników dostępne pod adresem http://adres_ip_lucjana/dallas. 

`TSPALINY = MAX31855[0]`

Mapowanie czujnika temperatury spalin. Może przyjmować wartości `MAX31855[0]`, `MAX6675[0]`, `MAX6675[48.1]` (zmapowanie na pinie CS = 48 i z włączonym filtrowaniem. Stosuje się w przypadku, gdyby trzeba było podłączyć drugą termoparę, np. czujnik żaru w retorcie). Ustawić w zależności od posiadanego modelu termopary. 

`T4 = SR04T[]`

Do czujnika T4 można przypisać czujnik ultradźwiękowy poziomu węgla w zasobniku JSN-SR04T v. 2.0. Podłączamy TX czujnika pod RX2 na płytce Mega w pole R27 modułu wstawiamy rezystor 47k. 

`TPIEC=KTY81[1]`

Mapuje czujnik KTY81-210 na wejście A1 Arduino. Można podłączyć czujniki analogowe KTY81-210, każdy do oddzielnego wejścia. 

`OFFSET_T1 = -100`

Do każdego czujnika można dodać offset. Tutaj przykładowo dla czujnika T1 obniżenie odczytywanej temperatury o 10 °C. 

### Parametry podajnika

`PODAJNIK_CZAS_WYRZUTU = 5`

`PODAJNIK_T_MAX = 60`

Zabezpieczenie przed cofaniem sie żaru. Jeśli TPODAJNIK wzrośnie powyżej T_MAX, uruchamia sie podajnik na czas wyrzutu paliwa z podajnika 5min. i uruchamia sie alarm. 

`PODAJNIK_CZAS_PODNOSZENIA = 30`

`PODAJNIK_T_WYSOKA_POWTORKI = 0`

`PODAJNIK_T_WYSOKA = 50`

Jeśli TPODAJNIK wzrośnie powyżej T_WYSOKA, uruchamia sie cykle 30 sek.  (razy ilość powtórek jeśli ustawiono) podnoszenia żaru. 

`PODAJNIK_TLOKOWY = 1`

`TLOK_CZAS_CYKLU = 40`

Parametry dla kotła z podajnikiem tłokowym. Czas pełnego ruchu tłoka w sekundach. 

`PODAJNIK_CZAS_DO_OPROZNIENIA = 69000`

Czas w sekundach potrzebny do opróżnienia pełnego zasobnika. 

`PODAJNIK_CZAS_PODAJNIKA = 34500`

Aktualny czas pozostały do opróżnienia zasobnika w sekundach. UWAGA! po uruchomieniu zliczamy od tej wartości (domyślnie 50% zasobnika) i tracimy poziom zasobnika!! Poziom zasobnika ustawiać najlepiej przez WWW. Poziom jest zapisywany na bieżąco w EEPROM i nie znika po odłączeniu zasilania. 

`PODAJNIK_ALARM_MIN = 15`

Procent poniżej którego ma wystąpić alarm pustego zasobnika. 

`PODAJNIK_PREDKOSC_PODAWANIA = 240`

Stała zależna od opału w g./min. Należy sprawdzić doświadczalnie. 

### Parametry pracy pieca 

`PIEC_T_MAX = 90`

Zabezpieczenie przed zbyt wysoka temperatura pieca. 

`PIEC_T_MIN = 40`

Temperatura załączenia pomp. 

`PIEC_ALARM_T_MIN = 45`

Po spadku temperatury poniżej 45 generowany jest alarm. 

`PIEC_ZADANA = 50`

Tempertura zadana pieca

`PIEC_HISTEREZA = 0`

Histereza temperatury zadanej, 1 = 0.1 °C

`PIEC_TRYB = RECZNY`

`OUT_PODAJNIK = 1`

`OUT_POMPACO = 0`

`OUT_POMPACWU = 0`

`OUT_POMPACWU2 = 0`

`OUT_POMPACYRK = 0`

moc wentylatora 50%:

`OUT_WENTYLATOR = 50`

Tryb pracy pieca RECZNY, AUTO. jeśli piec ma automatycznie startować po uruchomieniu - ustawiamy AUTO. W trybie ręcznym można włączać (1) lub wyłączać urządzenia (0). Dmuchawę można ustawiać na dowolną moc. 

### Algorytm Ecoal

`PIEC_ALGORYTM = ECOAL`

Algorytm sterowania piecem taki jak w fabrycznym sterowniku Ecoal.

### Algorytm RR

`PIEC_ALGORYTM = RR`

Tryb podstawowy. Piec nagrzewa się do zadanej temperatury wykorzystując parametry `RR_PRACA`. Gdy osiągnie zadaną temperaturę, przechodzi w podtrzymanie, zgodnie z parametrami `RR_PODTRZYMAIE`. Działają poniższe parametry: 

`RR_PODTRZYMANIE_CZAS = 10`

Czas podtrzymania, w minutach. W tym czasie piec tylko kontroluje parametry.

`RR_PODTRZYMANIE_PODANIE = 10`

Czas podawania węgla w podtrzymaniu, w sekundach.

`RR_PODTRZYMANIE_POSTOJ = 30`

Czas nadmuchu po podaniu węgla w podtrzymaniu, w sekundach. 

`RR_PODTRZYMANIE_MOC = 40`

Moc dmuchawy w podtrzymaniu. 

`RR_PODTRZYMANIE_CZAS_LATO = 0`

Gdy piec jest w trybie lato `CO_TRYB = LATO` (sekcja [CO](https://github.com/uzi18/sterownik/wiki/Lista-parametr%C3%B3w-pliku-Config.txt#co)) i parametr ma wartość inną niż 0 to podtrzymanie nie będzie trwać 10min  (tak jak określono w `RR_PODTRZYMANIE_CZAS = 10`) a tyle ile tu sie wpisze. Parametr podawany w minutach. 

`RR_PRACA_PODANIE = 10`

Czas podawania węgla gdy piec pracuje, w sekundach. 

`RR_PRACA_POSTOJ = 30`

Czas postoju pomiędzy kolejnymi podaniami węgla w czasie pracy. 

`RR_PRACA_MOC = 40`

### Algorytm RR2

`PIEC_ALGORYTM = RR2`

W tym algorytmie działają polepszacze spalania - tło, dopalanie, plus. Sterowany parametrami z algorytmu RR (`RR_PODTRZYMANIE_CZAS = `, `RR_PODTRZYMANIE_PODANIE = `, `RR_PODTRZYMANIE_POSTOJ = `, `RR_PODTRZYMANIE_MOC = `, `RR_PODTRZYMANIE_CZAS_LATO = `, `RR_PRACA_PODANIE = `, `RR_PRACA_POSTOJ = `, `RR_PRACA_MOC = `) oraz następującymi parametrami: 

`DM_PLUS_CZAS =`

Wartość w sekundach. Dodaje podaną w następnym punkcie ilość mocy nadmuchu na podany czas. Przydaje sie podczas rozpalania nowej dawki gdyż ogranicza kopcenie. 

`DM_PLUS_MOC =`

Wartości 0-100. Dodaje podaną ilość mocy nadmuchu na czas określony w poprzednim punkcie.

`DM_DOPALANIE_CZAS =`

Czas dopalania, w sekundach. Po zakończeniu cyklu palenia dmuchawa podaje jeszcze przez podany tu czas powietrze. Poprawia to proces spalania, zmniejsza ilość spieków. 

`DM_DOPALANIE_MOC =`

Wartości 0-100. Moc z jaką będzie chodzić dmuchawa w dopalaniu. 

`DM_TLO_MOC =`

Możliwość ustawienia mocy nadmuchu dla tła. Parametr tło umożliwia poprawę parametrów spalania. Po zakończeniu pracy pieca przez pewien czas jest podawana większa ilość paliwa i powietrza niż wynikałoby to z podtrzymania. Cytat wyjaśniający działanie, za http&#58;//forum.bolecki.pl/index.php?topic=290.0: Jeśli nie ma problemu z "normalnym" paleniem. tj piec pracuje spokojnie w szerokim zakresie mocy, palnik się nie zapada i nie przesypuje to można się pobawić tłem. Ogólnie powinno poprawić jakość spalania, ilość sadzy na wymienniku powinna się zmniejszyć- na jej miejsce powinien pojawić się szary pył łatwiejszy do czyszczenia. Spalanie powinno pozostać na podobnym lub nieznacznie wyższym poziomie. W kwestii palenia w lecie to większość głosów jest za tym aby tło wyłączyć.   

### Algorytm RRM

`PIEC_ALGORYTM = RRM`

Jest to poprawiony i rozbudowany tryb RR2. Sterowany jest parametrami z prefiksem `RRM_` oraz `RRW_` jeśli jest włączona opcja `RM_WIELE_MOCY = 1`. Jeżeli parametry `RRM_` i `RRW_` tego nie określają, algorytm może korzystać także z parametrów z wcześniejszych algorytmów, tj. z prefiksem `RR_` i `DM_`. 

`RRM_TLO_WLACZONE = 0`

Włączenie tła i dopalania dla trybu wielomocowego. 1- tło włączone, 2-włączone dopalanie

`RRM_TLO_MOC = 20`

Moc dmuchawy dla włączonego tła. 

`RRM_TLO_CZAS_PODANIE = 10`

Czas podawania węgla dla włączonego tła. 

`RRM_TLO_CZAS = 15`

Czas trwania tła, w minutach. 

`RRM_MAX_PRZEBICIE_TLO = 5`

Jeśli tło podbije TPIEC 5 °C ponad zadaną kończy tło i przechodzi w podtrzymanie. 

`RRM_DOPALANIE_MOC = 30`

Po zakończeniu pracy wchodzi w dopalanie, moc dmuchawy 30%. 

`RRM_DOPALANIE_CZAS = 150`

Czas dopalania 150 sek. 

`RRM_NAWEGLANIE_CYKL = 5`

`RRM_NAWEGLANIE = 60`

Opcja nawęglania - po 5 cyklach podtrzymania powoduje podanie paliwa przez 60s. (max 240s). Opcja przydatna, jeśli zdarza się, że w podtrzymaniu wypala się krater w retorcie lub temperatura podajnika wzrasta. Węgiel jest podawany bez włączania dmuchawy. 

`RRM_OPOZNIENIE_PODANIA = 30`

Opcja opóźnienia podania paliwa po przejściu w grzanie podajemy 30 sek. później. 

`RRM_T_WYL_TLO = 2`

Jeśli temperatura zewnętrzna wzrośnie powyżej podanego progu, to zostanie wyłączone tło (w tym przykładzie tło wyłącza się, jeśli na dworze jest cieplej niż 2 °C). 

`RRM_WIELE_MOCY = 1`

Właściwy tryb wielomocowy. Jest możliwość ustawienia do 10 różnych mocy. Piec w zależności od zapotrzebowania na energię wybiera sobie najbardziej odpowiednią moc. W każdej z mocy można dowolnie modyfikować czasy podania i postoju, moc dmuchawy i histerezę. 

`RRW_PODANIE0 = 10`

`RRW_POSTOJ0 = 100`

`RRW_NADMUCH0 = 30`

Moc 0, domyślna. 

`RRW_PODANIE1 = 10`

`RRW_POSTOJ1 = 50`

`RRW_NADMUCH1 = 40`

`RRW_HISTEREZA1 = 20`

Przykładowa Moc 1. 

`RRW_PODANIE2 = 10`

`RRW_POSTOJ2 = 50`

`RRW_NADMUCH2 = 40`

`RRW_HISTEREZA2 = 20`

Przykładowa Moc 2, itd.. Można ustawić do 10 mocy. (0-9). 
  
### Algorytm zasypowy

`PIEC_ALGORYTM = ZASYPOWY`

tryb dla kotłów zasypowych

`ZASYPOWY_MOC = 30`

Wartości 0-100. Parametr mocy dla kotłów zasypowych, bez podajnika. 


### Termostat, regulator 

`TERMOSTAT1_ZADANA = 20`

`TERMOSTAT1_HISTEREZA = 10`

`TERMOSTAT1_CZUJNIK = TWEW`

`TERMOSTAT1_WYJSCIE = CO`

Przykład termostatu dla czujnika TWEW. W przykładzie temperatura zadana 20.0 °C,  histereza 1.0 °C, steruje pompą CO. 

### CO

Parametry dla pompy centralnego ogrzewania:

`CO_TRYB = ZIMA`

Tryb pracy pompy co (ECOAL, BRULI, ZIMA, LATO)

`CO_ALGORYTM = CIAGLY`

algorytm pracy pompy CO (CIAGLY, CYKLICZNY)

`CO_CZAS_WLACZ = 30`

`CO_CZAS_WYLACZ = 30`

Parametry dla trybu cyklicznego. 

### CWU

Parametry dla pomp Ciepłej Wody Użytkowej: 

`CWU_TRYB = WYLACZ`

Tryb pracy pompy cwu (ECOAL, BRULI, WLACZ, WYLACZ)

`CWU_ALGORYTM = CIAGLY`

Algorytm pracy pompy cwu (CIAGLY, CYKLICZNY). Uwaga - algorytm cykliczny jeszcze nie działa. 

`CWU_PRIORYTET = WYLACZ`

Użyj priorytetu CWU względem CO - WLACZ,WYLACZ

`CWU_ZADANA = 40`

Temperatura zadana dla CWU

`CWU_HISTEREZA = 0`

Histereza grzania CWU

`CWU_T_MAX = 0`

Zabezpieczenie przed zbyt wysoką temperaturą CWU2. Gdy CWU2 przekroczy ten parametr włącza się MIESZANIE. Gdy temperatura spadnie poniżej (CWU_T_MAX + CWU2_HISTEREZA) to wyłącza się mieszanie. 

`CWU2_TRYB = WYLACZ`

`CWU2_ALGORYTM = CIAGLY`

`CWU2_ZADANA = 0`

`CWU2_HISTEREZA = 0`

`CWU2_CZUJNIK = TCWU`

Można zdefiniować parametry pracy dla drugiej pompki CWU. Parametry analogiczne jak wyżej. Dodatkowo można ustawić tryb CWU2_TRYB  = MIESZANIE (opcja dla paneli solarnych). 

`CYRKULACJA_ALGORYTM = WYLACZONY`

Praca pompki cyrkulacyjnej cwu: algorytm CIAGLY, CYKLICZNY, WYLACZONY.

`CYRKULACJA_TMIN = 40`

Minimalna temperatura CWU przy której będzie działać cyrkulacja.

`CYRKULACJA_CZAS_WLACZ = 1`

`CYRKULACJA_CZAS_WYLACZ = 10`

Parametry dla trybu cyklicznego w minutach.

`PROG_CYRK_PO = 6:0-8:0`

`PROG_CYRK_PO = 10:00-12:00`

`PROG_CYRK_*=18:00-`

### Zawór Czterodrogowy

Parametry sterowania zaworem 4-drogowym

`KRZYWA_GRZANIA-30 = 55`

`KRZYWA_GRZANIA-20 = 55`

`KRZYWA_GRZANIA-10 = 48`

`KRZYWA_GRZANIA-0 = 45`

`KRZYWA_GRZANIA+5 = 45`

`KRZYWA_GRZANIA+15 = 30`

Krzywa grzania dla zaworu 4D (uwaga: temperatura za zaworem 4D min.30 °C max 60 °C)

`ZAWOR4D-TRYB = WYLACZONY`

Tryb pracy: WYLACZONY, ZADANA, KRZYWA (nastawa z krzywej grzania). 

`ZAWOR4D-ZADANA = 0`

Jeśli `ZAWOR4D-TRYB = ZADANA` - to tutaj ustawiamy wartość.

`ZAWOR4D-CZAS_OTWARCIA = 120`

`ZAWOR4D-CZAS_KROK = 2`

`ZAWOR4D-CZAS_POMIARU = 50`

Parametry zaworu 4-drogowego:  120s pełne otwarcie, krok 2 sek. pomiar co 50 sek. Parametry ustawić zgodnie z zaleceniami producenta zaworu/siłownika. 

`ZAWOR4D-CZUJNIK = T1`

Który czujnik położony jest za zaworem 4-D i należy użyć go do pomiaru

`ZAWOR4D-HISTEREZA = 0`

Histereza na + i na - od zadanej przy której ma działać korekcja zaworu (w 0,1 °C)

`ZAWOR4D-OBNIZONA = 3`

O ile °C ma być obniżona temperatura za zaworem 4-D jeśli A6 zwarte do GND

`ZAWOR4D-PRESET = 0`

Pozycja startowa dla zaworu w % po uruchomieniu

`WWW_AUTH = 0`

Autoryzacja ww<span></span>w. 0 - brak, 1 - autoryzacja strony, 2 - autoryzacja api, 3 - autoryzacja api i strony

`WWW_HASLO = dXNlcjphZG1pbg==`

Login i hasło zakodowane w base64 np.: user:admin