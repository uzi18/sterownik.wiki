**Sterowanie za pomocą Home Assistant sterownikiem "Lucjan"**<br><br>
Komunikacja ze sterownikiem odbywa się za pomocą API. Polecenie sterujące to IP_sterownika/setParametr=wartość<br>
Parametr – nazwa parametru w sterowniku Lucjan np. PIEC_ZADANA<br>
Wartość – wartość parametru np. 50 – to 50 °C<br>
1.	Do nastawy temperatury wykorzystałem noda Slider. Nazwałem go „Piec”
![Slider](https://user-images.githubusercontent.com/93834521/142280311-7b404c78-0b8c-49c2-95b3-b8a298b5b9c8.JPG)<br>


2.	Kolejny nod gauge zastosowałem do wizualizacji temperatury (jest on opcjonalny nie jest wymagany)). Nazwałem go Temp. Pieca 
![Gauge](https://user-images.githubusercontent.com/93834521/142280292-a176ec16-cbef-48cc-aec3-efed34c2c445.JPG)<br>



3.	Za pomocą noda http request, przesyłam polecenia API do sterownika
![http_request](https://user-images.githubusercontent.com/93834521/142280296-f6c89731-bfd2-4950-bd7f-fcfcc9e6f1dc.JPG)<br>

4.	Łączymy wszystko razem
![Flow_Lucjan](https://user-images.githubusercontent.com/93834521/142280291-0b56a3c4-540c-4ada-9044-20b561845495.JPG)<br>
Kolejny taki zestaw dla CWU
![Flow_Lucjan_CWU](https://user-images.githubusercontent.com/93834521/142281777-9ebdb14d-278f-4de0-9f43-816bc6784538.JPG)<br>

5.	Konfiguracja slider <br>
![slider_config](https://user-images.githubusercontent.com/93834521/142280312-6b250ec4-7095-4267-8a16-d5b9d2b78fa4.JPG)<br>
Konfiguruję zakresy temperatur pieca od 40 do 60. Zmieniam output na only on release aby zmiana została przesłana na wyjście dopiero po zakończeniu ustawiania temperatury.<br>
6.	Konfiguracja gauge <br>
![gauge_config](https://user-images.githubusercontent.com/93834521/142280294-51805edd-5df7-45bc-946e-2fe70c98330c.JPG)<br>
7.	Konfiguracja noda www request.<br>
W sekcji url podajemy: http://192.168.1.150/setPIEC_ZADANA={{{payload}}}<br>
Wartość {{{payload}}} pochodzi z nastawy slider<br>
![http_request_config](https://user-images.githubusercontent.com/93834521/142280299-b7d77bd5-abf8-4fe5-a0c1-747f4ad42345.JPG)<br>
8.	Przechodzimy do dashboard w node-red<br>
![node-red_dashboard](https://user-images.githubusercontent.com/93834521/142280307-ddd1c7b4-5679-4833-9926-73ae957d191e.JPG)<br>
9.	Tworzymy grupę np. Ustawienia Pieca >> Sterownik Pieca<br>
![dashboard_grupa](https://user-images.githubusercontent.com/93834521/142280234-515283d3-fa79-48fb-9aaf-4e562d0a069c.JPG)<br>
Dodajemy grupę, edytujemy i zmieniamy nazwę jak na zdjęciu <br>
![group_3](https://user-images.githubusercontent.com/93834521/142283738-4c8ae731-327e-489b-9843-62b0f24a4181.JPG)
![Ustawienie grupy](https://user-images.githubusercontent.com/93834521/142280313-828aeea2-3202-40ed-a9b1-9594fc2bb276.JPG)<br>
10.	Następnie możemy dostosować wygląd wchodząc na ustawienia pieca >> layout<br>
![layout_rozmiary](https://user-images.githubusercontent.com/93834521/142280306-70bb6817-ba48-417b-a975-8b87c335ebdc.JPG)<br>
Podgląd layout, adresu oraz działania mamy klikając<br>
![layout_podgląd](https://user-images.githubusercontent.com/93834521/142280303-9843ee1f-bb2e-4b8f-8832-69c81cb631bc.JPG)<br>
![layout_podgląd_chrome](https://user-images.githubusercontent.com/93834521/142280304-a2e69591-e665-407b-a110-8dfd1feb6707.JPG)<br>
Integracja gotowa. Pozostało dodać integrację do dasboarda jako adres witryny podając odpowiednie powiększenie.<br>
Dodatkowo zrobiłem analogicznie dla CWU.<br>
Wchodzimy na dashboard ale nie node-red tylko HA i dodajemy Strona Web - jak na zdjęciu<br>
![dodawanie_dashboard](https://user-images.githubusercontent.com/93834521/142280288-c0558c36-58de-4a39-8bd3-b2a7c4fc1f1d.JPG)<br>
W moim przypadku adres który wkleiłem dodając do głównego widoku HA to: http://192.168.1.161:1880/endpoint/ui/#!/0?socketid=K7CdTHZy8CCpON3KAAAn<br>
skopiowany z przeglądarki jak na widoku powyżej.<br>
Efekt końcowy<br>
![Lucjan_Home Assistant_CO_CWU](https://user-images.githubusercontent.com/93834521/142288495-c258ac64-9542-4171-9922-cbc2948bb0a8.jpg)<br>
Powodzenia !!!<br>