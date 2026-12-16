### Repository ###
* Link: https://github.com/YankielG/Smart_TV

### Information ###
* Version: 1.0
* Author: Grzegorz Jankowicz
* Date: Dec 05, 2026
* Contact: GJ mean, Poland

### SMART TV
 ESPHome i moj ekranik tv.
 Klon popularnego zegara GeekMagic SmallTV, ale w ulepszonej sprzętowo wersji (płytka z datą 2024/01/02 V2.6 posiada wbudowany konwerter USB-UART CH340C oraz pamięć flash 4 MB – 25QH32), co ogromnie ułatwia sprawę, bo możesz go programować bezpośrednio kablem USB-C bez użycia zewnętrznego programatora.

Ponieważ jest to klon z 2024 roku, wyprowadzenia wyświetlacza (ST7789 240x240) mogą się nieznacznie różnić od oryginału. W standardowych klonach GeekMagic najczęściej spotyka się dwa układy pinów:
• SPI (stałe dla ESP8266): CLK = GPIO14, MOSI = GPIO13.
• Sterowanie (DC / RST / Podświetlenie): Najczęściej jest to DC = GPIO0, RST = GPIO2, Podświetlenie = GPIO5 (czasami odwrotnie lub z CS = GPIO15).


### Generate bin ###

kopia
```cmd
.\esptool.exe --port COM11 --baud 115200 read_flash 0 0x400000 backup_SD_V2.5.7.bin
```

wgranie
```cmd
.\esptool.exe --port COM11 --baud 115200 write_flash 0x00000 nazwa_pliku.bin

 .\esptool.exe --port COM11 --baud 115200 write_flash 0x00000 .esphome\build\monitor-pieca\.pioenvs\monitor-pieca\firmware.bin

```

wyczyszczenie
```cmd
.\esptool.exe --port COM11 erase_flash
```

```cmd
python -m pip install esphome
```

instalacja esphome
```cmd
python -m pip install esphome
```

kompilacja na podstawie gotowego yaml
```cmd
python -m esphome compile ekranik.yaml
```

wgranie i kopilacja
```cmd
python -m esphome run ekranik.yaml --device COM11
```

wgrywanie po OTA
```cmd
python -m esphome run ekranik.yaml
python -m esphome run ekranik.yaml --device monitor-pieca.local --no-logs
```



Tak, istnieje kilka bardzo dopracowanych projektów stworzonych przez hobbystów, które zastępują fabryczny soft, zachowują oryginalny wygląd (zegar, pogoda, animacje), a dodatkowo oferują bezpośrednią integrację z Home Assistantem i MQTT.
Najlepsze gotowe projekty open-source na ESP8266 (Twój układ), które nie wymagają pisania kodu od zera:

1. smalltv-mod (Najlepszy i najbardziej aktywny projekt)

To obecnie najbogatsze oprogramowanie zastępcze, rozwijane specjalnie dla ekraników na ESP8266 (4 MB flash) i ich chińskich klonów.
• Co potrafi: Zachowuje zegar i pogodę, dodaje własne motywy (themes), a przede wszystkim posiada wbudowaną obsługę Home Assistanta i MQTT (w repozytorium są nawet gotowe Blueprints do HA). Możesz wysyłać na ekran dowolne wartości czujników (np. temperaturę kotła i pokoju) oraz ustawiać ekrany alarmowe.
• Link: GitHub – giovi321/smalltv-mod (pobierz wersję smalltv-mod-firmware.bin z zakładki Releases).

2. geekmagic-tv-esp8266 (Lekki zamiennik z obsługą HA)

Projekt napisany w C++ (PlatformIO), który odtwarza oryginalne funkcje zegarka, ale dodaje bezpieczny panel WWW, aktualizacje OTA oraz pobieranie danych z Home Assistanta.
• Co potrafi: Wyświetla czas, pogodę, obrazki/GIF-y oraz dane z encji HA na czytelnym interfejsie ST7789.
• Link: GitHub – iodn/geekmagic-tv-esp8266 (lub starszy pierwowzór: bvweerd/geekmagic-tv-esp8266).

3. GeekMagic-Open-Firmware (Baza do własnych modyfikacji)

Jeśli wolisz napisać własny lekki program w Arduino/PlatformIO, ten projekt to świetny punkt startowy.
• Co potrafi: Zawiera rozpracowaną inicjalizację wyświetlacza ST7789, mapowanie pinów dla klonów i gotowe funkcje do rysowania na ekranie. Nie ma gotowego MQTT, ale bardzo łatwo dopisać do niego bibliotekę PubSubClient.
• Link: GitHub – Times-Z/GeekMagic-Open-Firmware

4. Glance Box (Ekran jako mini-monitor stron HTML)

Ciekawe podejście: na ekranik wgrywasz lekki wsad odbierający obrazki, a na swoim serwerze (np. tam, gdzie masz HA) uruchamiasz mały kontener Docker.
• Co potrafi: Projektujesz wygląd ekranu w zwykłym HTML/CSS (np. zegar + wielki kafelek z temperaturą kotła, który robi się czerwony poniżej 53°C), a serwer renderuje to do obrazka 240x240 i wysyła po Wi-Fi na ekranik.
• Link: GitHub – robinlanger/glancebox

-------------------------

Tak, na GitHubie istnieje gotowy generator kluczy licencyjnych (reverse-engineering algorytmu producenta) opublikowany w repozytorium iodn/ESP8266-smart-weather-clock.
Dla Twojego adresu MAC (F8:B3:B7:86:7F:6F) wyliczony według tego algorytmu 12-znakowy klucz licencyjny to:

B2649F6475A8

-------------------------

Metoda 1: Przygotowanie pliku .bin w Home Assistant (Najszybsza)

Skoro masz już uruchomiony Home Assistant:
1. Wrzuć czcionki: Za pomocą dodatku File Editor lub Samba wejdź do folderu /config/esphome/, utwórz tam podfolder fonts i wrzuć do niego pliki arial.ttf oraz arialbd.ttf (skopiowane z C:\Windows\Fonts\ na Twoim komputerze).
2. Utwórz projekt: Wejdź w panel ESPHome w Home Assistant -> kliknij + NEW DEVICE -> Continue -> wpisz nazwę monitor-pieca -> wybierz ESP8266 -> kliknij Skip.
3. Wklej kod: Kliknij EDIT przy nowym kafelku monitor-pieca, usuń domyślny tekst i wklej kod YAML z poprzedniej wiadomości (uzupełniając w nim swoje Wi-Fi, hasło oraz pełny adres URL Pilota R, np. http://192.168.1, oraz pełny adres API Open-Meteo: http://open-meteo.com).
4. Pobierz gotowy plik .bin: Kliknij SAVE -> INSTALL -> wybierz Manual download -> kliknij Modern format. Po ok. minucie kompilacji przeglądarka pobierze plik monitor-pieca.factory.bin.

1. Utwórz plik monitor-pieca.yaml w folderze D:\DOWNLOAD\zegar:
	• Otwórz Notatnik, wklej kompletny kod YAML (pamiętaj o uzupełnieniu nazwy Wi-Fi, hasła oraz adresu IP swojego sterownika Pilot R WiFi, np. http://192.168.1 oraz adresu pogody http://open-meteo.com).
	• Zapisz plik jako D:\DOWNLOAD\zegar\monitor-pieca.yaml (wybierz Zapisz jako typ: Wszystkie pliki, aby Notatnik nie dodał .txt na końcu).
2. Skompiluj i wgraj bezpośrednio przez COM11:
W PowerShellu wpisz jedno polecenie, które jednocześnie skompiluje kod i wgra go na zegarek przez USB:powershell
esphome run monitor-pieca.yaml --device COM11
Używaj kodu z rozwagą.
(Pierwsza kompilacja potrwa około 2–3 minut, ponieważ PlatformIO pobierze środowisko dla ESP8266; kolejne zajmą już kilkanaście sekund i możesz je wysyłać bezprzewodowo po Wi-Fi).
Daj znać, gdy uruchomisz kompilację lub wklej log z konsoli po wgraniu — sprawdzimy od razu, czy ekran zaświecił się poprawnie i czy pobiera dane z Pilota R.