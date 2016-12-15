Pierwsze uruchomienie „Lucjana” krok po kroku

Potrzebne elementy:
Arduino MEGA 2560 lub klon        
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/mega.jpg) 

Ethernet Shield  W5100

![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/eth.jpg)

Kabel USB

![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/usb.jpg)

Karta pamięci microSD wraz z czytnikiem
                                                                              
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/sd1.jpg)

1.	Montujemy Ethernet Shield do płytki MEGA (nie wkładamy karty pamięci)
2.	Podłączamy zestaw do komputera
3.	W Menadżer urządzeń w zakładce Porty (COM i LPT) pojawi się **Arduino MEGA 2560** i **port COM** do którego przypisane zostało nasze urządzenie (w moim przypadku COM4)
4.	Ściągamy program **XLoader** np stąd http://russemotto.com/xloader/XLoader.zip
5.	Wchodzimy na stronę  https://github.com/uzi18/sterownik.git
6.	Klikamy **Clone or Download** następnie **Download ZIP**
 
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/github.jpg)

7.	Wypakowujemy archiwa i uruchamiamy program **XLOADER**
 
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/Xloader.jpg)

8.	Wybieramy plik **sterownik_ac_plus_dc_fan.hex** z rozpakowanego wcześniej archiwum. Plik znajduje się w katalogu **sterownik-master/arduino/**
9.	Wybieramy Device czyli **Mega(ATMEGA2560)**, COM port w moim przypadku **COM4** oraz Baud rate **115200** 
10.	Klikamy Upload w trakcie flashowania pojawi się napis **Uploading…** a po zakończeniu w pasku postępu pojawi się **XXXXX bytes uploaded**
11.	Podłączamy kartę microSD do czytnika kart pamięci i kopiujemy na nią wszystkie pliki z katalogu **sterownik-master/arduino/www** – UWAGA pliki kopiujemy bezpośrednio na kartę pamięci bez tworzenia katalogów 

![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/katalog.jpg)

12.	Teraz czas na podłączenie do naszego Arduino MEGA czujników temperatury **DS18B20**. Schemat podłączenia dostępny jest w katalogu **sterownik-master/arduino/schematy**
13.	Po podłączeniu czujników ściągamy aplikację **PuTTY**  np. z www.putty.org
14.	W aplikacji putty wybieramy Connection type: **Serial**, Serial line: port COM w moim przypadku **COM4**, Speed: **115200** następnie klikamy **Open**

![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/putty.jpg)
 
15.	W terminalu pojawią się numery ID naszych czujników: (poniższe numery są dla moich czujników) <br />
_DALLAS 0 ID:28FF265C64160379 p:1 o:0 t:251 <br />_
_DALLAS 1 ID:28FF71286416031B p:1 o:0 t:242<br />_
_DALLAS 2 ID:28FF83D0631604AA p:1 o:0 t:228<br />_
_DALLAS 3 ID:28FF4301641603FF p:1 o:0 t:228<br />_
_DALLAS 4 ID:28FFA7016416033A p:1 o:0 t:243<br />_

16. Zapisujemy numery czujników i przechodzimy do konfiguracji pliku config.txt
16.	Przechodzimy do katalogu **sterownik-master/arduino/** szukamy pliku **config.txt** lub zmieniamy nazwę pliku **lista_parametrow_pliku_config.txt** na **config.txt**
17.	Otwieramy plik config.txt w Wordpad i rozpoczynamy konfiguracje sterownika
18.	Konfigurujemy podstawowe parametry sieci (plik config.txt): <br />
_NET_IP= adres IP naszego sterownika<br />_
_NET_BRAMA= brama domyślna<br />_
_NET_MASKA= maska podsieci<br />_
_NET_DNS= serwer dns<br />_

   W moim przypadku<br />
_NET_IP=192.168.100.100<br />_
_NET_MAC=1A1B1C1D1E1F<br />_
_NET_BRAMA=192.168.100.1<br />_
_NET_MASKA=255.255.255.0<br />_
_NET_DNS=192.168.100.1<br />_

19.	Sprawdzamy ID czujników temperatury które wyświetlone zostały w aplikacji  putty. 

 ![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/putty1.jpg)

20.	Dopisujemy do pliku config.txt poniższe wartości<br />
_TPIEC=DALLAS[28FF265C64160379] <br />_
_TPODAJNIK=DALLAS[28FF83D0631604AA]<br />_
_TZEW=DALLAS[28FF4301641603FF]<br />_
_TWEW=DALLAS[XXXXXXXXXXXXXXXX]<br />_
_TCWU=DALLAS[28FFA7016416033A]<br />_
_TPOWROT=DALLAS[XXXXXXXXXXXXXXXX]<br />_
  
 Jeżeli mamy **zawód 4D** i chcemy regulować temperaturę za nim dopisujemy mapowanie czujnika za zaworem 4D:<br />
_T1=DALLAS[28FF71286416031B]<br />_

   UWAGA – powyższe numery ID są numerami moich czujników każdy użytkownik będzie miał inne numery czujników. 

21.	Zmieniamy typ algorytmu pieca (w pliku config.txt)<br />
_**PIEC_ALGORYTM = ECOAL** zamieniamy na **PIEC_ALGORYTM = RR**<br />_

22.	Zapisujemy plik config.txt i kopiujemy go na kartę pamięci do głównej lokalizacji (bez katalogu)
 
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/sd1.jpg)

23.	Klikamy prawym przyciskiem myszy na **index.htm**  i wybieramy otwórz za pomocą Notatnik. Wyszukujemy adres **192.168.2.4** i zamieniamy go na adres który podaliśmy jako **NET_IP=** w pliku config.txt i zapisujemy zmiany
W moim przypadku będzie to: 192.168.100.100
 
24.	Wyciągamy kartę z czytnika i wkładamy ją do gniazda microSD w Ethernet shield i podłączamy Arduino do zasilania. 
25.	Podłączamy kabel sieciowy do routera i Ethernet Shield
26.	W przeglądarce wpisujemy adres który nadaliśmy w pliku.
 
![github](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/strona.jpg)








