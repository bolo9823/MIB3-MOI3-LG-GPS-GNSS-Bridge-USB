# MOI3 GNSS USB Bridge

**GPS z odbiornika USB dla radia VW MIB3 LG (MOI3), które nie ma własnego modułu GNSS ani gniazda anteny Fakra.**

🇬🇧 [English version](README.md)

Mostek czyta pozycję z taniego odbiornika u-blox podłączonego do portu USB radia i przekazuje ją do nawigacji tak, jakby pochodziła z fabrycznego modułu GNSS. Nawigacja pokazuje wtedy położenie auta, prowadzi po trasie i liczy pozycję razem z czujnikami kół, tak jak w aucie z fabrycznym GPS.

> 💚 **Darmowe dla wszystkich.** Projekt jest wolnym oprogramowaniem (licencja MIT). Nie jest na sprzedaż. Jeśli za niego zapłaciłeś, zostałeś oszukany.
>
> ⚠️ To nieoficjalna modyfikacja. Używasz jej na własną odpowiedzialność (szczegóły w sekcji [Zastrzeżenia](#zastrzeżenia)).

---

## Dla kogo to jest

Dla Ciebie, jeśli:

- masz **radio MIB3 LG (MOI3)**, najczęściej przełożone (retrofit) do auta na platformie **MQB** (np. Golf 7),
- radio **nie dostaje pozycji GPS**, bo nie ma modułu OCU albo anteny GNSS,
- radio **nie ma gniazda Fakra** do podłączenia anteny,
- chcesz mieć działającą nawigację bez rozbierania deski i dokładania modułów.

Nie jest to dla Ciebie, jeśli radio już ma GPS z fabrycznego modułu. Mostek do niczego Ci się wtedy nie przyda.

## Przetestowane na

| Element | Wersja |
|---|---|
| Radio | VW MIB3 LG, nr części **3G5035816** |
| Oprogramowanie | **0883** (pociąg `MOI3_EU_VW_R8830L`) |
| Sprzęt radia | **H57**, platforma MQB (nie MQB evo) |
| Auto | VW Golf 7 |
| Odbiornik | **u-blox 7** na USB (`1546:01a7`) |

Inne wersje oprogramowania (np. 0889 i 0890) i inne odbiorniki u-blox (np. u-blox 8, `1546:01a8`) **prawdopodobnie** zadziałają, ale nie były testowane. Jeśli sprawdzisz to u siebie, daj znać w *Issues*.

## Czego potrzebujesz

1. **Odbiornik GPS u-blox na USB.** Mostek szuka urządzenia producenta u-blox (VID `1546`). Najtańszy u-blox 7 działa, ale do auta lepszy będzie odbiornik z zewnętrzną anteną (np. u-blox M8 z anteną na szybie lub dachu), bo daje dokładniejszą i stabilniejszą pozycję.
2. **Pendrive** (FAT32) do wgrywania paczek.
3. Opcjonalnie **hub USB**, jeśli masz jeden port, a chcesz podłączyć jeszcze coś innego (np. adapter CarPlay lub Android Auto). Mostek znajduje odbiornik także za hubem. Do urządzeń, które pobierają dużo prądu, lepszy jest hub z osobnym zasilaniem.

Komputer ani program diagnostyczny nie są potrzebne. Wszystko instaluje się z pendrive'a przez menu aktualizacji radia.

## Instalacja

1. **Wypakuj** `MOI3-GNSS-BRIDGE-1.0.0-INSTALL.zip` na główny katalog pendrive'a. Na samej górze pendrive'a muszą być: `Data/`, `Meta/`, `gnss-bridge/`, `fix_hw_partnumber.sh`.
2. **Zainstaluj:** podłącz pendrive, **przytrzymaj MENU**, wejdź w *Aktualizacja oprogramowania / wersje*, wybierz USB i zatwierdź.
3. Instalacja trwa kilka sekund, potem radio samo się zrestartuje.
4. Sprawdź plik `GNSS-BRIDGE-INSTALL.txt` na pendrivie. Na końcu powinno być `RESULT=OK`.
5. **Dopiero teraz wepnij odbiornik u-blox** do portu USB (bezpośrednio albo przez hub).
6. Odjedź kawałek pod otwartym niebem. Pierwsza pozycja pojawia się zwykle po **1–2 minutach** od włączenia radia.

## Usuwanie

Wgraj paczkę **REMOVE** tak samo jak instalację. Mostek zostanie usunięty, a skrypt startowy wróci do stanu sprzed instalacji. Uruchom radio ponownie.

## Paczki

Każda paczka to zawartość pendrive'a (`Data/`, `Meta/`, `fix_hw_partnumber.sh`, `gnss-bridge/`). Znajdziesz je w folderze [`release/`](release/) i w zakładce *Releases*.

| Paczka | Do czego służy |
|---|---|
| `MOI3-GNSS-BRIDGE-1.0.0-INSTALL` | Instaluje mostek i włącza wysyłanie pozycji do nawigacji |
| `MOI3-GNSS-BRIDGE-1.0.0-COLLECT` | Kopiuje logi i stan mostka na pendrive (do diagnozy) |
| `MOI3-GNSS-BRIDGE-1.0.0-SENDOFF` | Wyłącza wysyłanie do nawigacji, a mostek dalej tylko loguje |
| `MOI3-GNSS-BRIDGE-1.0.0-REMOVE` | Usuwa mostek i przywraca skrypt startowy |

Nowszą wersję można wgrać na starszą. Wystarczy zainstalować nową paczkę **INSTALL**.

## Diagnoza

Wgraj paczkę **COLLECT**. Na pendrive pojawi się folder `GNSS-BRIDGE-LOGS` z plikami:

- `bridge.log`: dziennik pracy mostka (otwarcie odbiornika, fix, wysyłki),
- `status.json`: aktualny stan. Ważne pola:
  - `valid`, `used`, `hdop` – jakość fixu,
  - `hacc` – dokładność w metrach,
  - `locked` – czy pozycja jest już wysyłana,
  - `sent` – ile rekordów poszło do nawigacji.

## Jak to działa

```
u-blox (USB) ──NMEA──▶ bridge.py ──rekord pozycji──▶ navi-al (nawigacja)
                         │
                         └─ odczyt przez usbfs, konfiguracja odbiornika (UBX)
```

- Jądro radia **nie ma sterownika `cdc_acm`**, więc u-blox nie pojawia się jako port szeregowy. Mostek czyta go bezpośrednio przez **usbfs** (`/dev/bus/usb/...`, endpoint bulk IN).
- Z danych NMEA (`RMC`, `GGA`, `GSA`, `GSV`, `PUBX,00`) składany jest **rekord pozycji w tym samym formacie, którego używa fabryczny `gnssmgr-ocu`** (839 bajtów). Rekord trafia do nawigacji przez wewnętrzną szynę **KIPC** (`/dev/css`).
- Fabryczne usługi radia **nie są zmieniane ani wyłączane**. Mostek tylko podaje dane, które normalnie przyszłyby z modułu GNSS.
- Przy każdym podłączeniu odbiornik jest konfigurowany **tylko w jego pamięci RAM**, nic nie zapisuje się w nim na stałe:
  - model dynamiczny **automotive**,
  - **SBAS/EGNOS** (europejskie poprawki),
  - komunikat `PUBX,00` z rzeczywistą dokładnością pozycji.
- Żeby nawigacja nie „skakała”:
  - pozycja jest wysyłana dopiero po **dobrym fixie 3D** (co najmniej 5 satelitów, dokładność lepsza niż 20 m),
  - przy postoju i bardzo wolnej jeździe mostek **trzyma ostatni prawdziwy kurs**,
  - do nawigacji idzie **dokładność pozycji** (hAcc/vAcc) i **czas GPS**, więc nawigacja sama decyduje, ile ufać GPS, a ile czujnikom kół.
- Mostek startuje przy każdym normalnym uruchomieniu radia z istniejącego skryptu startowego (`/lge/app_rw/wlan/wlan_startup.sh`). Dopisany fragment jest odporny na błędy, więc nie może zatrzymać startu radia.

## Struktura repozytorium

```
README.md / README.pl.md   dokumentacja (EN / PL)
LICENSE                    licencja MIT
CHANGELOG.md               historia wersji
src/bridge.py              mostek (Python 2.7, działa na radiu)
src/fix_hw_partnumber.sh.example   skrypt z pendrive'a, który uruchamia bridge.py
release/                   gotowe paczki na pendrive (INSTALL, COLLECT, SENDOFF, REMOVE)
```

## Znane ograniczenia

- **Zimny start przy każdym uruchomieniu.** Tanie odbiorniki USB nie mają baterii podtrzymującej, więc po włączeniu radia szukają satelitów od zera. Do tego czasu nawigacja pokazuje ostatnią zapamiętaną pozycję. Po bardzo długim jeżdżeniu bez GPS może to być nawet miejsce obok drogi albo na wodzie, ale po złapaniu fixu pozycja sama się poprawia.
- **Dokładność zależy od odbiornika i anteny.** Odbiornik z anteną w obudowie, leżący w kabinie, w mieście daje rozrzut kilku metrów. Nawigacja wygładza to czujnikami kół, ale przy budynkach czasem przeskoczy na sąsiednią ulicę. Zewnętrzna antena wyraźnie poprawia sytuację.
- Lista satelitów nie jest przekazywana do nawigacji. Liczba satelitów jest.

## Zastrzeżenia

- Projekt **nie jest związany z Volkswagenem ani LG**. Wszystkie nazwy należą do ich właścicieli.
- Modyfikacja zmienia skrypt startowy na partycji zapisywalnej radia. Nie dotyka oprogramowania fabrycznego ani partycji systemowej.
- **Fabryczny proces `gnssmgr-ocu` nie może być zatrzymywany.** Jego usługa ma ustawiony restart radia przy awarii. Mostek go nie dotyka; nie rób tego ręcznie.
- Wszystko robisz **na własną odpowiedzialność**. Autorzy nie odpowiadają za uszkodzenia radia, auta ani za skutki błędnej nawigacji. Nie obsługuj nawigacji w czasie jazdy.

## Wsparcie i zgłoszenia

Jeśli coś nie działa, załóż *Issue* i dołącz:
- numer części i wersję oprogramowania radia,
- model odbiornika (VID:PID),
- pliki z paczki **COLLECT** (`bridge.log`, `status.json`).

## Licencja

[MIT](LICENSE). Darmowe dla wszystkich: używaj, udostępniaj, ulepszaj. Prosimy, nie sprzedawaj tego.
