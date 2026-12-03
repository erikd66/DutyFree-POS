# DutyFree POS

**DutyFree POS** je studentska desktop aplikacija za simulaciju prodaje u zračnoj duty-free trgovini. Izrađena je u **Lazarusu 4.8 / Free Pascalu 3.2.2**, a koristi **SQLite** bazu podataka. Sastoji se od administratorskog i kupčevog dijela.

## 1. Preuzimanje

1. Otvorite [GitHub repozitorij](https://github.com/erikd66/DutyFree-POS).
2. Otvorite ZIP datoteku projekta (`DutyFree_Ujdeninjeno_TEST.zip`) i kliknite **Download raw file**. Možete i odabrati **Code → Download ZIP** za cijeli repozitorij; tada raspakirajte i ZIP projekta koji je unutar njega.
3. Raspakirajte projekt i **nemojte mijenjati raspored mapa**.

Struktura projekta:

- `admin/` – administratorska aplikacija (`DutyFreePOS.lpi`, `DutyFreePOS.exe`, `sqlite3.dll`)
- `kupac/` – kupčeva aplikacija (`DutyFreePOS.lpi`, `DutyFreePOS.exe`, `sqlite3.dll`)
- `data/dutyfree.db` – zajednička SQLite baza podataka

## 2. Potrebni programi

- **Windows 11 (64-bit)** – okruženje na kojem je projekt razvijan.
- [Lazarus IDE](https://www.lazarus-ide.org/) **4.8 (64-bit)** s Free Pascalom **3.2.2** – za otvaranje i kompajliranje projekata.
- [DB Browser for SQLite](https://sqlitebrowser.org/) – neobavezno, za pregled baze.

Biblioteka `sqlite3.dll` već je priložena uz oba programa.

## 3. Pokretanje i povezivanje baze

**Administratorski dio**

1. U Lazarusu kliknite **Project → Open Project** i otvorite `admin/DutyFreePOS.lpi`.
2. Na formi za prijavu označite komponentu **`SQLite3Connection1`**. U **Object Inspectoru** pronađite svojstvo **`DatabaseName`**.
3. Upišite **punu putanju** do svoje raspakirane baze, primjerice `C:\DutyFree_Ujdeninjeno_TEST\data\dutyfree.db` (putanju prilagodite mjestu na svojem računalu).
4. Spremite promjenu (**Ctrl+S**) i pritisnite **F9**. Nakon uspješnog kompajliranja možete pokretati `admin/DutyFreePOS.exe`.

**Kupčev dio**

1. U Lazarusu otvorite `kupac/DutyFreePOS.lpi` putem **Project → Open Project**.
2. Pritisnite **F9**. Kupčev dio automatski koristi `data/dutyfree.db`; nakon kompajliranja može se pokretati i preko `kupac/DutyFreePOS.exe`.

**Važno:** u administratorskom projektu iz ZIP-a spremljena je izvorna putanja baze s autorova računala, zato je potrebno napraviti korake 2–4. Oba programa moraju koristiti **istu datoteku** `data/dutyfree.db`.

## 4. Kako koristiti aplikaciju

**Administrator** – prijavite se testnim računom **`admin` / `admin123`** iz priložene demonstracijske baze. U aplikaciji možete upravljati artiklima, zalihama i narudžbama, letovima, putnicima, avionskim kartama, DFC bonovima i računima. Za probnu kupnju izdajte putniku kartu i zapišite njezin **14-znamenkasti barkod**. Po potrebi izdajte i DFC bon.

**Kupac** – unesite barkod avionske karte, kliknite **Provjeri kartu**, odaberite proizvode i po potrebi nadoplatite DFC saldo kodom bona. Zatim kliknite **Naplati**, potvrdite kupnju i pregledajte račun.

U administratorskom dijelu osvježite **Račune**, **Zalihe** i **DFC** kako biste vidjeli rezultate kupnje. U ovoj simulaciji letovi unutar EU-a imaju PDV prema stopi artikla, a letovi izvan EU-a 0 %.

## Napomene

Projekt je namijenjen **učenju i demonstraciji**: DFC je virtualna valuta, a naplata nije stvarna. Priloženi korisnički podaci služe samo za testiranje.

GitHub **ne sinkronizira SQLite bazu** između različitih računala. Ako baza nije pronađena, provjerite raspored mapa i svojstvo `DatabaseName`; za pogrešku SQLite biblioteke provjerite postoji li odgovarajući 64-bitni `sqlite3.dll` uz `.exe`.
