# Instalator NetScope — Ubuntu Server 26.04 LTS

[English installation guide](INSTALL.en.md)

Instalator obsługuje nową instalację oraz odtworzenie przenośnej kopii `.nsb`
na nowej maszynie. Paczka zawiera backend, gotowy panel Quasar i konfigurację
usług. Na serwerze nie trzeba instalować Node.js ani budować frontendu.

Od 0.15.0 aplikacja używa **PostgreSQL**. `sudo ./update.sh` migruje dotychczasową instalację SQLite na tym samym serwerze: wykonuje kopię, instaluje lokalną bazę, przenosi i weryfikuje wszystkie dane oraz przełącza usługę. `install.sh` tworzy nową instalację PostgreSQL lub odtwarza do niej kopię `.nsb`, również ze starszych wydań. [Instrukcja migracji i sprawdzenia wyniku](doc/Migracja_PostgreSQL.md).

## Język instalatora i aktualizatora

W terminalu po uruchomieniu `sudo ./install.sh` albo `sudo ./update.sh`
wybierz polski lub angielski. Domyślna odpowiedź korzysta kolejno z ustawień
`LC_ALL`, `LC_MESSAGES` i `LANG`.
Możesz od razu podać `--lang pl` albo `--lang en`. Zmienna
`NETSCOPE_INSTALLER_LANGUAGE` ustala język przy braku argumentu `--lang`,
gdy środowisko przekazywane przez `sudo` ją zachowa. Pomoc i tryb
`--dry-run` pomijają pytanie o język. Własne komunikaty `sudo` i poleceń
systemowych korzystają z ustawień systemu.

## Przed uruchomieniem

- Przygotuj Ubuntu Server 26.04 LTS z systemd i kontem administracyjnym `sudo`.
- Zalecane zasoby: 2 vCPU, 4 GB RAM i co najmniej kilka GB wolnego miejsca na
  instalację oraz odpowiedni zapas na dane i odtwarzanie kopii.
- Serwer potrzebuje dostępu do repozytoriów Ubuntu i pakietów Pythona oraz źródła
  czasu. To instalator z dostępem do internetu, nie paczka offline.
- Ustal docelową nazwę DNS lub IPv4 panelu. Zapewnij dostęp użytkowników do portu
  443 oraz dostęp serwera do urządzeń przez SSH. Dla odczytu wirtualizacji
  potrzebny jest dostęp z NetScope do TCP 443 (ESXi) i TCP 8006 (Proxmox).
  SNMP wymaga dostępu do UDP 161 (lub ustawionego portu), ping odpowiedzi ICMP,
  a powiadomienia dostępu do serwera SMTP, zwykle TCP 587 lub 465.
- Wybierz certyfikat: Let's Encrypt, własny PEM lub lokalny certyfikat do sieci
  wewnętrznej. Let's Encrypt w tym instalatorze wymaga publicznego DNS, dostępu
  z internetu do portu 80 i adresu e-mail. Własny certyfikat musi pasować do nazwy
  panelu i mieć niezaszyfrowany klucz prywatny dla automatycznego startu Nginx.

Instalator nie nadpisuje istniejącej instalacji ani baz i kluczy. Jest przeznaczony
do świeżej instalacji lub odtworzenia na przygotowanym, pustym serwerze.
Nie zmienia reguł zapory, portu SSH ani innych witryn Nginx. Istniejącą instalację aktualizuj poleceniem `sudo ./update.sh` z nowej paczki;
aktualizator najpierw tworzy kopię danych i zachowuje poprzedni kod.

## Pobranie i uruchomienie

Pobierz pliki `netscope-0.20.0-ubuntu.tar.gz` oraz
`netscope-0.20.0-ubuntu.tar.gz.sha256` z zaufanego miejsca udostępnienia wydania.
Umieść je na serwerze w tym samym katalogu, np. przez SCP. Nie ma konieczności
klonowania repozytorium.

```bash
sha256sum -c netscope-0.20.0-ubuntu.tar.gz.sha256
tar -xzf netscope-0.20.0-ubuntu.tar.gz
cd netscope-0.20.0
```

Weryfikacja sumy musi się powieść. Suma wykrywa uszkodzenie pobrania; pobieraj
samą paczkę i sumę z zaufanego źródła. Instalator dodatkowo sprawdza manifest
plików przed rozpoczęciem pracy.

Jeżeli przygotowujesz nowy serwer lub odtwarzasz kopię na pustym serwerze,
uruchom `sudo ./install.sh`.

Kreator poprosi o tryb, adres panelu i rodzaj HTTPS. Przy odtwarzaniu wskażesz
także plik `.nsb` i wpiszesz jego hasło. Hasło nie jest argumentem polecenia
i nie trafia do historii terminala.

Dla adresu IPv4 lub nazwy bez domeny kreator proponuje opcję **2 — własny PEM**
albo **3 — certyfikat lokalny**. Enter wybiera certyfikat lokalny. Nie pyta wtedy
o e-mail do Let's Encrypt. Dla pełnej nazwy DNS dostępne są wszystkie trzy opcje.

Instalator dodaje potrzebne pakiety Ubuntu (w tym `iputils-ping` do wykrywania urządzeń), tworzy odizolowane środowisko Pythona,
sprawdza zależności i uruchamia testy. Następnie przygotowuje dane i klucze,
HTTPS, Nginx i automatyczny start NetScope. Na końcu sprawdza API i gotowy panel
po HTTPS. Nie uznaje instalacji za zakończoną po błędzie któregoś z tych etapów.

Wersja 0.15.0 zachowuje poprawkę raportowania odczytów: oddziela zapis konfiguracji, przetwarzanie i błędy poszczególnych sekcji. Dodaje diagnostykę odczytu, dłuższy odczyt konfiguracji SG350, profil D-Link DGS-1510-52X i ping jako domyślną metodę dostępności. [Zmiany i ustawienia po aktualizacji](doc/Odczyty_diagnostyka_i_dostepnosc.md). [Opis i wybór profilu](doc/Poprawka_odczytu_SG350_TPLink_Barracuda.md). Zachowuje odczyt SNMP v2c/v3, cykliczne monitorowanie przez SNMP, ping lub TCP i alarmy e-mail. [Konfiguracja SNMP i monitorowania](doc/SNMP_i_monitorowanie.md). Przy aktualizacji z wydania starszego niż 0.13.0 pobierane są także nowe zależności SNMP; potrzebny jest dostęp do internetu. Zachowuje poprawki pustego widoku mapy fizycznej i oceny kandydatów LLDP/CDP.
Pokazuje przyczyny wykluczenia obserwacji. Zawiera odczyt zbiorczy wszystkich dostępnych urządzeń lub wybranej
grupy, postęp w tle, zatrzymanie kolejki i pobranie zapisanych odczytów w ZIP.
[Odczyt zbiorczy](doc/Odczyt_zbiorczy.md). Zachowuje ocenę fizycznych połączeń
LLDP/CDP i osobny widok wszystkich obserwacji.
[Topologia fizyczna i MikroTik](doc/Topologia_fizyczna.md).

Zawiera także poprawkę odczytu 512-bitowych kluczy serwera DSA w starszych
TP-Linkach (np. T2600G-28MPS V1). Tryb DSA nadal wybiera się ręcznie dla jednego
urządzenia, z kontrolą podpisu i odcisku klucza serwera.
Zawiera tryb zgodności ze starszym SSH i szczegółowe błędy połączeń. Zawiera też poprawki ekranu powitalnego i Enter
dla HP ProCurve i TP-Link JetStream. Zachowuje formularz dodawania ze skanu, automatyczną
aktualizację danych katalogowych, katalog NAS, analizę VLAN, topologię oraz odczyt
ESXi i Proxmox. Wymagane pakiety, w tym PostgreSQL, instaluje kreator lub aktualizator.
[Starsze SSH TP-Link i diagnostyka](doc/Starsze_SSH_TP_Link.md).
[Poprawka CLI i wymagania kont](doc/Obslugiwane_urzadzenia.md).
[Przygotowanie kont i pierwszy odczyt](doc/Typy_urzadzen_i_wirtualizacja.md).
[NAS, VLAN i układ mapy](doc/NAS_VLAN_i_uklad_mapy.md).
[Dodawanie ze skanu i aktualizacja danych](doc/Dodawanie_z_wykrywania_i_dane_urzadzen.md).

## Aktualizacja istniejącej instalacji

Rozpakuj nową paczkę poza `/opt/netscope` i uruchom aktualizator z katalogu `netscope-0.20.0`.

```bash
sudo ./update.sh
```

Przed zatrzymaniem usługi ustaw i potwierdź hasło do zaszyfrowanej kopii.
Aktualizator pozwoli wpisać hasło ponownie, jeśli ma mniej niż 12 znaków lub
potwierdzenie się różni. Następnie panel będzie chwilowo niedostępny na czas
aktualizacji. Zachowaj hasło oraz plik `.nsb`, którego ścieżkę aktualizator
wyświetli na końcu. Domyślny katalog kopii to `/var/backups/netscope`.

Jeśli instalacja działa już na PostgreSQL, aktualizacja wykorzysta tę samą bazę
i klucze oraz doda tabelę repozytorium kopii konfiguracji przy starcie backendu.
Jeśli instalacja wciąż używa SQLite, aktualizator przygotuje lokalny PostgreSQL
i przeniesie dane. [Migracja i kontrola PostgreSQL](doc/Migracja_PostgreSQL.md).

Po aktualizacji sprawdź stan usługi poleceniem `sudo netscope-admin check`,
zaloguj się i otwórz **Panel administratora → Kopie konfiguracji**.

## Nowa instalacja

Można użyć kreatora albo podać parametry od razu:

```bash
sudo ./install.sh --mode fresh --host netscope.firma.pl --tls self-signed
```

Przykład dla serwera w sieci lokalnej:

```bash
sudo ./install.sh --mode fresh --host 10.10.100.124 --tls self-signed
```

Po instalacji panel będzie dostępny pod `https://10.10.100.124`. Wariant
Let's Encrypt w tym instalatorze wymaga pełnej publicznej nazwy DNS; dla
prywatnego adresu LAN użyj certyfikatu lokalnego lub własnego PEM.
Jeśli starsza paczka zakończyła pracę komunikatem „Let's Encrypt wymaga nazwy DNS”,
walidacja zatrzymała ją przed instalacją. Możesz ponowić powyższe polecenie
z tej samej paczki, bez czyszczenia serwera.

Po zakończeniu otwórz wyświetlony adres HTTPS. Wpisz **kod pierwszej instalacji**
z terminala, utwórz konto właściciela i skonfiguruj 2FA. Zapisz kody odzyskiwania.
Kod instalacyjny działa tylko przed utworzeniem pierwszego konta. Nie istnieje
domyślny login ani hasło. W razie zamknięcia terminala kod odczytasz jako administrator:

```bash
sudo netscope-admin setup-code
```

Lokalny certyfikat jest ważny 365 dni. Przeglądarki nie ufają mu automatycznie:
dodaj go do zaufanych na komputerach użytkowników lub zastąp certyfikatem firmowym.
Instalator nie konfiguruje automatycznego odnowienia certyfikatu lokalnego lub własnego.

Przykład z własnym certyfikatem:

```bash
sudo ./install.sh --mode fresh --host netscope.firma.pl --tls provided \
  --certificate /sciezka/fullchain.pem --private-key /sciezka/privkey.pem
```

Przykład z Let's Encrypt, z akceptacją warunków usługi certyfikacji:

```bash
sudo ./install.sh --mode fresh --host netscope.firma.pl --tls letsencrypt \
  --email administrator@firma.pl
```

Instalator włącza odnawianie Certbot i przeładowanie Nginx po odnowieniu.
Zachowaj dostęp do walidacji HTTP-01. Dla panelu wyłącznie wewnętrznego można
zamiast tego przekazać certyfikat firmowy lub uzyskany oddzielnie przez DNS-01.

## Odtworzenie po zmianie serwera

Skopiuj na nowy serwer paczkę instalatora i kopię `.nsb`. Nie twórz nowych kluczy
ani konta właściciela przed odtworzeniem. Uruchom:

```bash
sudo ./install.sh --mode restore --backup /sciezka/kopia.nsb \
  --host netscope.firma.pl --tls self-signed
```

Pozostałe warianty HTTPS działają tak samo jak przy nowej instalacji. Program
poprosi o hasło do kopii i odtworzy dane PostgreSQL oraz oba klucze. Konta, 2FA, grupy,
uprawnienia, urządzenia, odciski SSH, migawki i hasła SSH zostaną zachowane.
Zaloguj się dotychczasowym kontem i aplikacją 2FA. Aktywne sesje są unieważniane.
Nie jest wymagany dostęp do starego serwera ani jego systemowego magazynu kluczy.

Jeżeli zmienił się adres panelu, instalator ustawi nowe dozwolone hosty i origin.
Zaktualizuj DNS, zaporę i trasy do urządzeń. Przy przełączeniu wyłącz starą
instancję. Kopia `.nsb` odtwarza klucze AI zapisane w zaszyfrowanym sejfie przez
panel administratora. Klucze podane w środowisku serwera wprowadź do
`/etc/netscope/netscope.env` na nowej maszynie.

## Kopia i obsługa po instalacji

Od wersji 0.3.0 kopię można również utworzyć i pobrać w **Panel administratora →
Kopie systemu**. Podaj hasło do kopii i potwierdź dostęp hasłem administratora
oraz 2FA. Pobrany plik `.nsb` odtworzysz tym samym instalatorem.
Szczegóły i aktualizacja istniejącego serwera: [Kopie systemu](doc/Kopie_systemu.md).

```bash
sudo netscope-admin status
sudo netscope-admin logs
sudo netscope-admin check
sudo netscope-admin backup /sciezka/nowa-kopia.nsb
```

Katalog docelowy kopii musi istnieć. Podasz i potwierdzisz osobne hasło do kopii.
Polecenie zatrzyma działającą usługę na czas eksportu i uruchomi ją ponownie także
w razie błędu. Nie uruchamia usługi, która przed kopią była zatrzymana.
Zachowaj plik i hasło poza serwerem oraz regularnie sprawdzaj odtworzenie.

Kod instaluje się w `/opt/netscope`, dane w `/var/lib/netscope`, konfigurację
i klucze w `/etc/netscope`. Usługa działa na osobnym koncie `netscope-svc`,
bez możliwości logowania, z własną grupą `netscope-svc`. Konto administratora
serwera może nazywać się `netscope`; instalator zachowuje jego ustawienia.
Użytkownicy łączą się przez Nginx i HTTPS, a backend nasłuchuje tylko na
`127.0.0.1:8000`.

Jeśli instalator 0.2.0 zakończył się komunikatem „Konto netscope już istnieje”,
pobierz i rozpakuj aktualne wydanie, a następnie uruchom instalację z nowego katalogu.
Ten błąd występował przed utworzeniem katalogów aplikacji, danych i kluczy.
Nie usuwaj ani nie zmieniaj swojego konta logowania. Nowa paczka używa
`netscope-svc`. Ewentualny konflikt tej nazwy sprawdzany jest przed instalacją
pakietów, a poprawne konto usługi pozostałe po nieudanej próbie można wykorzystać
ponownie.

Wydanie 0.2.2 naprawia uruchamianie z kluczami przekazanymi przez ACL systemd.
Starsza walidacja mogła odrzucić bezpieczną kopię klucza w katalogu poświadczeń
komunikatem „Klucz i sejf wymagają uprawnień 0600 lub 0400”. Jeżeli wystąpił
ten błąd i instalator poprawnie wycofał instalację, rozpakuj nową paczkę i ponów
instalację z jej katalogu. Źródłowe klucze nadal mają właściciela root i prawa
0600. Obsługiwany ACL kopii systemd przyznaje odczyt wyłącznie root i kontu usługi.

Jeżeli instalacja się nie powiedzie, instalator usuwa dane, kod i konfigurację
utworzone w danej próbie. Nie usuwa pobranej paczki ani źródłowej kopii `.nsb`.
Zainstalowane pakiety, konto systemowe oraz ewentualny certyfikat Let's Encrypt
pozostają w systemie. Sprawdź błąd i uruchom ponownie. Przy nieudanym sprzątaniu
program wskazuje pozostałości wymagające sprawdzenia. Przy błędzie uruchamiania
usługi wyświetla jej status i końcówkę dziennika przed wycofaniem zmian. Dziennik
można odczytać również po wycofaniu:

```bash
sudo journalctl -u netscope.service -n 120 --no-pager -o cat
```

## Przygotowanie paczki przez autora projektu

Z katalogu repozytorium, na komputerze z Pythonem 3.11+ oraz Node.js/npm:

```bash
make release
```

Powstaną pliki archiwum i sumy SHA-256 w `dist/`. Budowanie używa `npm ci` oraz
`npm run build`. Jeżeli panel jest już poprawnie zbudowany, można użyć:

```bash
python3 scripts/build_release.py --skip-frontend-build
```

Paczka jest tworzona z jawnej listy plików. Nie obejmuje bazy, kluczy, kopii,
`.env`, środowiska Pythona, `node_modules` ani historii Git. Gotowe pliki można
udostępnić użytkownikom na własnym serwerze lub jako wydanie repozytorium.
Samo zbudowanie paczki niczego nie publikuje w internecie.

Plan bez zmian systemu można obejrzeć z rozpakowanej paczki:

```bash
python3 installer/install.py --dry-run --mode fresh --host netscope.firma.pl --tls self-signed
```

Instrukcje uzupełniające: [klucze i migracja](doc/Zarzadzanie_kluczami.md),
[ręczny scenariusz Ubuntu](doc/Scenariusz_instalacji_Ubuntu_26.04.md).

## Wykrywanie urządzeń

Po aktualizacji wybierz **Wykrywanie urządzeń** w menu administratora.
Skan TCP działa bez dodatkowych zależności. Jeżeli starszy serwer nie ma
programu ping, opcjonalnie doinstaluj `sudo apt install iputils-ping`.
[Instrukcja skanowania, grup i przygotowania analizy](doc/Wykrywanie_urzadzen.md).
