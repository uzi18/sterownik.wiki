## Ze względu na bardzo duże zainteresowanie projektem, a tym samym ilość propozycji, proszę się trzymać poniższych reguł:
  * Wszelkie błędy, propozycje zmian i dodatkowe funkcje zgłaszamy w [Issues](https://github.com/uzi18/sterownik/issues)
  * [Issues](https://github.com/uzi18/sterownik/issues) zgłaszane przez osoby wspierające Lucjana będą rozpatrywane z pierwszeństwem.  
  * Na [stronie wsparcia](https://www.paypal.me/wsparcieDlaLucjana) w uwagach prosze podawać nr. [issue](https://github.com/uzi18/sterownik/issues), którego sie tyczy.    



#Ważne linki:
[Najnowszy wsad do procesora](https://github.com/uzi18/sterownik/raw/master/arduino/sterownik_ac_plus_dc_fan.hex)

[Lista zmian w programie procesora](https://github.com/uzi18/sterownik/commits/master/arduino/sterownik_ac_plus_dc_fan.hex)

[Lista zmian w projekcie](https://github.com/uzi18/sterownik/commits/master)

[Schemat połączeń sterownika](https://github.com/uzi18/sterownik/raw/master/arduino/schematy/schemat_sterownika.pdf)

### Lista funkcji sterownika - Hardware:
* Sterowanie dmuchawą
  - [x]  DC - poprzez wyjscie pwm
  - [x]  AC - poprzez wyjscie pwm
  - [X]  AC - triak + [detekcja zera](https://raw.githubusercontent.com/uzi18/sterownik/master/arduino/img/pierwsze_uruchomienie/mega.jpg) 
* Sterowanie wyjsciami:
  - [x] podajnikiem
  - [x] pompa CO
  - [x] pompa CWU1
  - [x] pompa CWU2
  - [x] pompa Cyrkulacji CWU
  - [x] zawór 4D
* Pomiar temperatur z czujników:
  - [x] DS1820, DS18B20, DS18S20
  - [X] MAX31855K, MAX6675K
  - [ ] KTY81-210
  - [ ] LM35
* Sterowanie wyjściami w formie:
  - [x] modułu triaków
  - [X] modułu przekaźników
* Strona www sterownika:
  - [x] na karcie SD w module EthernetShield
  - [ ] w module ESP8266 - w opracowaniu
  - [X] wykres on-line
  - [X] status on-line
  - [X] edycja konfiguracji on-line
  - [X] restart sterownika on-line
  - [X] stan zasobnika i przewidywany czas do zasypu
  - [ ] wsparcie dla Domoticz - w opracowaniu
  - [ ] wsparcie dla NetTemp - w opracowaniu

* Interfejs przy sterowniku:
  - [x] obsługa LCD 4x20 - na razie to samo co na 2x16
  - [x] obsługa LCD 2x16
  - [x] obsługa enkodera/impulsatora z przyciskiem

### Lista funkcji sterownika - Software:
- [X] konfiguracja sterownika poprzez plik konfiguracyjny
- [ ] konfiguracja sterownika poprzez stronę www - częściowa
- [X] samodzielne utrzymywanie temperatury CO zgodnie z algorytmem spalania
- [X] wybór algorytmu spalania
- [X] ulepszenia dla jakości spalania - **czyste spalanie**
- [X] wsparcie dla starych sterowników bruli/ecoal (+ rozszerzenie ich funkcjonalności)
- [X] wykres działania algorytmu na stronie www
- [X] wyliczanie zużycia
- [X] wyliczanie średniego spalania
- [X] pomiar czasu pracy podajnika
- [X] uzupełnianie stanu zasobnika - do pełna oraz w kg. zasypu
- [X] wyliczanie czasu do następnego zasypu
- [X] zegar czasu rzeczywistego
- [ ] powiadomienie o alarmie
- [X] programatory dla pracy pompy cyrkulacji CWU
- [ ] programatory dla ogrzewania tygodniowego
- [X] tryb pracy ręcznej - możliwość uruchamiania poszczególnych urządzeń z menu na wyświetlaczu LCD
- [X] możliwość uruchomienia algorytmu tła zamiast podtrzymania
- [X] możliwość uruchomienia algorytmu dopalania przed wejściem w tryb podtrzymania
- [X] możliwość uruchomienia algorytmu wielomocowego w trybie grzania - 6 mocy
- [X] możliwość zdalnego podglądu terminala procesora przy użyciu ESP8266 z wsadem esp-link
- [X] możliwość zdalnego programowania procesora przy użyciu ESP8266 z wsadem esp-link
- [X] możliwość zdalnej aktualizacji wsadu w ESP8266


## Podoba Ci się projekt, kliknij i wesprzyj Lucjana: [![Wesprzyj Lucjana](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.me/wsparcieDlaLucjana)

