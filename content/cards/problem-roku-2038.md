---
id: problem-roku-2038
title: "Problem roku 2038: dzień, w którym część komputerów cofnie się do 1901"
hook: 19 stycznia 2038 r. o 3:14:07 UTC licznik czasu w wielu starszych systemach osiągnie swoje maksimum. Sekundę później te systemy uznają, że jest grudzień 1901 roku. Pierwsze awarie z tego powodu zdarzyły się już w 2006.
category: informatyka
format: standard
tags:
  - czas uniksowy
  - przepełnienie
  - liczby binarne
  - systemy wbudowane
  - y2k38
confidence: established
sources:
  - title: Year 2038 problem – Wikipedia
    url: https://en.wikipedia.org/wiki/Year_2038_problem
  - title: Linux 5.6 Is The First Kernel For 32-Bit Systems Ready To Run Past Year 2038 – Phoronix
    url: https://www.phoronix.com/news/Linux-5.6-32-bit-Past-Y2038
  - title: "Lucky 13: a look at Debian trixie – LWN.net"
    url: https://lwn.net/Articles/1033474/
related:
  - dlaczego-0-1-plus-0-2
  - plot-chestertona
  - efekt-lindyego
quiz:
  question: Dlaczego po przepełnieniu 32-bitowego licznika czasu uniksowego data przeskakuje akurat do 1901 roku, a nie do 1970?
  options:
    - "Bo licznik jest liczbą ze znakiem: po maksimum przechodzi na najmniejszą liczbę ujemną, czyli ok. 2,1 mld sekund PRZED 1970 rokiem"
    - Bo system automatycznie odejmuje 137 lat jako zabezpieczenie
    - Bo 1901 to początek XX wieku i domyślna data w BIOS-ie
    - Bo licznik zeruje się i liczy od nowa od 1 stycznia 1901
  answer: 0
  explanation: W kodzie uzupełnień do dwóch liczba 2 147 483 647 + 1 daje −2 147 483 648. Licznik oznacza sekundy od 1 stycznia 1970, więc tak duża wartość ujemna wskazuje 13 grudnia 1901 roku.
recall:
  question: Czym różni się problem roku 2038 od pluskwy milenijnej (Y2K) i jak się go naprawia?
  answer: Y2K wynikał z zapisu roku dwiema cyframi dziesiętnymi, więc „00” było niejednoznaczne. Problem 2038 dotyczy binarnego licznika sekund od 1970 roku, któremu w 32 bitach ze znakiem kończy się zakres. Naprawa polega na przejściu na 64-bitowy licznik, co zrobiły już jądro Linuksa i główne dystrybucje. Ryzyko zostaje w starych urządzeniach wbudowanych, formatach plików i bazach danych.
onThisDay: 01-19
onThisDayNote: 19 stycznia 2038 r. o 03:14:07 UTC 32-bitowy czas uniksowy osiągnie maksymalną wartość.
added: 2026-12-03
---

## Prosto

Wiele komputerów mierzy czas, licząc sekundy od 1 stycznia 1970 roku. Problem w tym, że część z nich zapisuje ten licznik w „pudełku” o ograniczonej pojemności. W styczniu 2038 roku to pudełko się zapełni, a licznik „przekręci się” jak stary licznik kilometrów w samochodzie. Taki komputer uzna wtedy, że jest rok 1901.

## Wyjaśnienie

Systemy z rodziny Unix, a za nimi Linux, Android, macOS i ogromna liczba urządzeń, przechowują czas w prosty sposób: jako liczbę sekund od północy 1 stycznia 1970 r. UTC. To **czas uniksowy**. Przez dekady zapisywano go jako **32-bitową liczbę całkowitą ze znakiem**, czyli typ `time_t`.

32 bity mieszczą około 4,3 mld wartości, ale jeden bit oznacza znak (plus albo minus). Największa możliwa liczba to więc **2 147 483 647**. Tyle sekund od 1970 roku upłynie 19 stycznia 2038 r. o 3:14:07 UTC.

Co stanie się sekundę później? Procesory zapisują liczby ujemne w **kodzie uzupełnień do dwóch**, więc dodanie jedynki do maksimum daje najmniejszą liczbę ujemną: −2 147 483 648. To około 68 lat *przed* 1970 rokiem, czyli 13 grudnia 1901 r. Nie ma błędu ani komunikatu, jest po prostu nagle inna data.

Skutki zależą od tego, do czego program używa czasu: certyfikaty mogą wyglądać na nieważne, terminy płatności i harmonogramy mogą się rozjechać, a pomiary czasu trwania wyjść ujemne.

To nie jest problem wyłącznie przyszłości. Każdy program, który liczy daty *naprzód*, trafia na barierę wcześniej. Najsłynniejszy przykład to AOLserver. Domyślny limit czasu oczekiwania ustawiono w nim na miliard sekund, czyli „praktycznie nigdy”. W maju 2006 r. „teraz + miliard sekund” wypadło już po 2038 roku i serwery zaczęły się wysypywać.

Naprawa jest koncepcyjnie prosta: **64-bitowy licznik**, który wystarczy na mniej więcej 292 miliardy lat. Trudność leży gdzie indziej. Ten sam 32-bitowy zapis tkwi w milionach urządzeń wbudowanych, w formatach plików, protokołach i bazach danych, których nikt nie aktualizuje.

## Ekspert

Problem przypomina Y2K, ale ma inne źródło. Y2K wynikał z dziesiętnego zapisu roku o stałej szerokości dwóch cyfr, a Y2038 z binarnego licznika o stałej szerokości 32 bitów. Na 64-bitowych systemach `time_t` od dawna ma 64 bity. Trudniejsze były 32-bitowe architektury, głównie ARM w urządzeniach wbudowanych. Jądro Linux 5.6 (2020) było pierwszym, na którym 32-bitowy system mógł działać po 2038 roku, pod warunkiem że przestrzeń użytkownika skompilowano z 64-bitowym `time_t`. glibc obsługuje to od wersji 2.34 przez makro `_TIME_BITS=64`. Debian 13 „trixie” przeszedł na 64-bitowe `time_t` na wszystkich architekturach poza i386, bo zakłada, że część urządzeń z tym systemem będzie wciąż działać w 2038 roku. Zmiana typu łamie jednak ABI, więc trzeba było przebudować tysiące pakietów. Gdyby zamiast tego użyć 32 bitów bez znaku, problem przesunąłby się na rok 2106, ale daty sprzed 1970 roku stałyby się niemożliwe do zapisania.

## Głębiej

Problem 2038 to podręcznikowy przykład **długu technicznego**. Decyzja sensowna w latach 70., kiedy każdy bajt był drogi, a rok 2038 wydawał się abstrakcją, zamieniła się w bombę z opóźnionym zapłonem. Łączy się to z efektem Lindy'ego: oprogramowanie i formaty danych żyją dużo dłużej, niż przewidywali ich autorzy, a im dłużej przetrwały, tym głębiej siedzą w infrastrukturze.

Najwięcej obaw budzą nie laptopy, tylko „niewidzialne” komputery: sterowniki przemysłowe, routery, systemy w samochodach i urządzenia medyczne, które mogą działać dekadami bez aktualizacji.

Jest też lekcja z Y2K. Pluskwa milenijna wywołała mało katastrof, bo włożono ogromną pracę, by jej zapobiec. Potem część ludzi uznała, że cały problem był wymyślony. To **paradoks prewencji**: dobrze wykonana naprawa wygląda jak niepotrzebny alarm. Rok 2038 może zakończyć się tak samo, jeśli ktoś wykona tę niewidoczną pracę.
