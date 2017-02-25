**instalacja nettemp:**  
`sudo su -`  
`mkdir -p /var/www/nettemp && cd /var/www`  
`git clone https://github.com/sosprz/nettemp`  
`cd nettemp`  
`git checkout beta`  
`./install_nettemp`  

**skrypt:**  
skrypt posredniczący (`test.py`) ten sam co do Domoticz, 
wiec ta czesc z opisu Domoticz o skrypcie jest aktualna 

w pliku konfiguracji skryptu trzeba podac Node-key z Settings/Node i adres ip dla nettempa.

**pierwsze uruchomienie:**  
uruchomić skrypt i przeklikać "zielone plusiki" (z bazami: `ip_Lucjan_id(1-16)_temp`) na stronie Devices aby dodały się do znanych urządzeń  
od tej pory gdy uruchomimy skrypt temperatury będą się dodawać do bazy danych - podgląd wykresów Charts/Hour
