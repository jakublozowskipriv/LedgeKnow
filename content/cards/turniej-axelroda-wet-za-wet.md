---
id: turniej-axelroda-wet-za-wet
title: Najprostszy program wygrał turniej strategii, choć nie pokonał żadnego rywala
hook: Badacze z całego świata przysłali wyrafinowane programy, które miały wygrać w grze o zaufanie. Zwyciężył najkrótszy z nich, „Wet za wet”, a w żadnym pojedynczym starciu nie zdobył więcej punktów od przeciwnika.
category: modele
format: standard
tags:
  - teoria gier
  - dylemat więźnia
  - współpraca
  - symulacje
  - ewolucja
confidence: established
confidenceNote: "Wyniki turniejów są dobrze udokumentowane. Teza, że „Wet za wet” to strategia najlepsza w ogóle, już nie: przy błędach i szumie lepiej radzą sobie jej łagodniejsze warianty."
sources:
  - title: Theory, Evolution, and Games Group – Short history of iterated prisoner’s dilemma tournaments
    url: https://egtheory.wordpress.com/2015/03/02/ipd/
  - title: Nowak & Sigmund (1993), A strategy of win-stay, lose-shift that outperforms tit-for-tat (Semantic Scholar)
    url: https://www.semanticscholar.org/paper/A-strategy-of-win-stay,-lose-shift-that-outperforms-Nowak-Sigmund/f472362ec34cec502a368e62f0a27f321062f43c
  - title: Wikipedia – Live and let live (World War I)
    url: https://en.wikipedia.org/wiki/Live_and_let_live_(World_War_I)
related:
  - problem-bizantyjskich-generalow
  - rynek-cytryn
  - prawo-goodharta
quiz:
  question: Jak „Wet za wet” mogło wygrać cały turniej, nie zdobywając w żadnym meczu więcej punktów niż rywal?
  options:
    - Bo z współpracującymi rywalami wspólnie zdobywało dużo punktów, a z agresywnymi traciło niewiele. Wygrywała suma, nie pojedyncze starcia
    - Bo w każdym meczu remisowało, a remis był punktowany wyżej niż zwycięstwo
    - Bo wykrywało słabe programy i celowo je eksploatowało
    - Bo organizator przyznał mu bonus za najkrótszy kod
  answer: 0
  explanation: Dylemat więźnia nie jest grą o sumie zerowej. Para współpracujących graczy zdobywa razem więcej niż para zdrajców. „Wet za wet” najwyżej remisowało z rywalem, ale wciągało przeciwników we wzajemną współpracę i zbierało wysokie wyniki z każdym, kto był gotowy współpracować.
recall:
  question: Jakie cechy sprawiły, że strategia „Wet za wet” wygrała turnieje Axelroda?
  answer: Jest życzliwa, bo nigdy nie zdradza pierwsza. Jest odpłacająca, bo na zdradę natychmiast odpowiada zdradą. Jest wybaczająca, bo wraca do współpracy, gdy rywal wróci. Jest też czytelna, więc rywal szybko uczy się, że współpraca się opłaca. Dzięki temu zbiera wysokie wspólne wyniki, choć nigdy nie „pokonuje” przeciwnika.
claudePick:
  why: Fascynuje mnie, że najprostszy możliwy program pokonał wyrafinowane strategie, a jego siła polegała właśnie na tym, że nikogo nie próbował pokonać. To rzadki przypadek, gdy matematyka i symulacja dają konkretny, nieintuicyjny argument za połączeniem życzliwości ze stanowczością, a do tego wyjaśniają, skąd w świecie egoistów bierze się współpraca.
added: 2026-11-27
---

## Prosto

Dwóch graczy wielokrotnie wybiera: pomóc drugiemu czy go oszukać. Oszustwo daje szybki zysk, ale jeśli obaj oszukują, obaj tracą. Naukowiec zorganizował turniej programów grających w tę grę. Wygrał najprostszy: „zacznij od pomocy, a potem rób to, co przeciwnik zrobił ci ostatnio”.

## Wyjaśnienie

Punktem wyjścia jest **dylemat więźnia**. Dwóch graczy jednocześnie wybiera „współpracuję” albo „zdradzam”. Jeśli obaj współpracują, obaj dostają po 3 punkty. Jeśli obaj zdradzają, po 1 punkcie. Jeśli jeden zdradza, a drugi współpracuje, zdrajca dostaje 5 punktów, a naiwniak 0. W pojedynczej rozgrywce zdrada zawsze się opłaca, bez względu na to, co zrobi rywal. Dlatego dwóch racjonalnych egoistów ląduje na wyniku 1:1, choć mogliby mieć 3:3.

Wszystko zmienia się, gdy gra się **powtarza**. Politolog Robert Axelrod zaprosił badaczy, by nadesłali programy, które zagrają ze sobą w powtarzany dylemat, każdy z każdym przez 200 rund. Zgłoszono 14 programów, niektóre bardzo przemyślne. Wygrał najkrótszy z nich, **„Wet za wet”** (*Tit for Tat*) Anatola Rapoporta: w pierwszej rundzie współpracuj, a potem powtarzaj ostatni ruch przeciwnika.

Axelrod ogłosił wyniki i zorganizował drugi turniej. Tym razem zgłosiło się 62 uczestników, a wszyscy wiedzieli, co wygrało poprzednio. „Wet za wet” zwyciężyło ponownie.

Dlaczego? Axelrod wskazał cztery cechy strategii:
- **życzliwość**: nigdy nie zdradza pierwsza, więc nie wywołuje niepotrzebnych wojen;
- **odpłata**: na zdradę natychmiast odpowiada zdradą, więc nie da się jej bezkarnie wykorzystywać;
- **wybaczanie**: gdy rywal wraca do współpracy, ona też wraca;
- **czytelność**: przeciwnik szybko orientuje się, jak z nią postępować.

Najciekawszy paradoks: „Wet za wet” **nie wygrało żadnego meczu**. W najlepszym razie remisowało, bo nigdy nie zdobywa więcej punktów od rywala. Turnieju nie wygrywa się jednak przez bicie przeciwników. Wygrywa się przez sumę punktów, a tę najszybciej zbiera ten, kto potrafi wciągnąć innych we współpracę.

## Ekspert

Kluczowe jest **cień przyszłości**: współpraca opłaca się tylko wtedy, gdy prawdopodobieństwo kolejnej rundy jest dostatecznie wysokie. Axelrod wykazał, że przy takim warunku populacja grająca „Wet za wet” jest **kolektywnie stabilna**: żaden pojedynczy mutant nie osiągnie w niej lepszego wyniku. Strategia ma jednak słabe punkty. Przy **szumie**, czyli przypadkowych błędach lub źle odczytanych ruchach, jedna pomyłka wywołuje niekończące się echo wzajemnych odwetów. Dlatego w symulacjach z błędami lepiej sprawdza się **hojne „Wet za wet”**, które czasem wybacza zdradę. Lepiej działa też **Pawłow** (*win-stay, lose-shift*) Nowaka i Sigmunda (Nature, 1993): powtarza ruch, który się opłacił, a zmienia ten, który nie wyszedł. Ta strategia potrafi samodzielnie naprawiać pomyłki i nie daje się wyzyskiwać naiwnie współpracującym graczom.

## Głębiej

Axelrod znalazł żywą ilustrację w okopach I wojny światowej. Na długo stacjonujących odcinkach frontu zachodniego spontanicznie powstał system **„żyj i daj żyć”**. Wrogie oddziały strzelały tak, by nie trafiać, i oszczędzały się nawzajem, bo spotykały się dzień po dniu, czyli grały w powtarzany dylemat. Dowództwo niszczyło ten układ rotacją oddziałów i nakazanymi rajdami.

W informatyce ta sama zasada napędza **BitTorrent**. Bram Cohen zaprojektował algorytm, w którym twój klient chętniej wysyła dane tym, od których sam je dostaje. To rozbudowana wersja „Wet za wet” i sposób na „pasażerów na gapę”.

Dla światotwórcy wynika z tego wskazówka: pokój między rywalizującymi frakcjami jest trwały, gdy spotykają się regularnie, widzą swoje ruchy i umieją ukarać zdradę. Gdy którykolwiek z tych warunków zniknie, współpraca się rozsypuje.
