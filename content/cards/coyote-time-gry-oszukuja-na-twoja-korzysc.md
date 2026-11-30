---
id: coyote-time-gry-oszukuja-na-twoja-korzysc
title: "Coyote time: gry po cichu oszukują – na twoją korzyść"
hook: W wielu platformówkach możesz skoczyć, choć już nie stoisz na krawędzi. Ostatni kawałek paska zdrowia w Doomie jest „grubszy”, niż wygląda. To nie błędy, tylko starannie ukryte projektowanie.
category: popkultura
format: standard
tags:
  - gry wideo
  - projektowanie gier
  - percepcja
  - game feel
confidence: established
confidenceNote: Mechanizmy opisali sami twórcy gier. Część przykładów pochodzi z ich wpisów w mediach społecznościowych, a nie z dokumentacji technicznej.
sources:
  - title: Appreciating the magic (and power) of hidden game mechanics – Game Developer
    url: https://www.gamedeveloper.com/design/appreciating-the-magic-and-power-of-hidden-game-mechanics
  - title: Developers share their hidden mechanics on Twitter – PC Gamer
    url: https://www.pcgamer.com/developers-share-their-hidden-mechanics-on-twitter/
  - title: Maddy Thorson, Celeste & Forgiveness
    url: https://maddythorson.medium.com/celeste-forgiveness-31e4a40399f1
related:
  - efekt-kuleszowa
  - efekt-placebo-bez-oszustwa
quiz:
  question: Dlaczego projektanci platformówek dodają „coyote time”?
  options:
    - Żeby utrudnić grę doświadczonym graczom
    - Żeby gra była wierna prawdziwej fizyce spadania
    - Bo gracz ocenia moment skoku własnym oczami i refleksem i często naciska przycisk minimalnie za późno, choć jest przekonany, że zrobił to w porę
    - Żeby ukryć błędy w wykrywaniu kolizji
  answer: 2
  explanation: Coyote time zmniejsza różnicę między tym, co gracz zamierzał i widział, a tym, co gra zarejestrowała co do klatki. Gra jest ściśle mówiąc mniej „uczciwa”, ale za to sprawia wrażenie bardziej sprawiedliwej.
recall:
  question: Czym różni się sprawiedliwość „odczuwana” od „obliczonej” w grach i jak wykorzystują to twórcy?
  answer: "Obliczona sprawiedliwość to dokładne trzymanie się reguł co do klatki i punktu życia. Odczuwana to wrażenie gracza, że sukcesy i porażki są zasłużone. Twórcy po cichu naginają reguły na korzyść gracza: pozwalają skoczyć chwilę po zejściu z krawędzi, zapamiętują zbyt wcześnie wciśnięty przycisk, a ostatnia część paska zdrowia mieści więcej punktów, niż sugeruje grafika. Dzięki temu gra wydaje się sprawiedliwa i daje emocje typu „ledwo się udało”."
added: 2026-12-01
---

## Prosto

Kiedy w grze zbiegasz z krawędzi platformy, przez ułamek sekundy wciąż możesz skoczyć, jakbyś nadal na niej stał(a). Nazywa się to „coyote time”, od Kojota z kreskówek, który wisi w powietrzu nad przepaścią, dopóki nie spojrzy w dół. Gry robią takich sztuczek więcej. Po cichu pomagają ci, żebyś czuł(a), że to ty jesteś świetny(-a), a nie że gra jest niesprawiedliwa.

## Wyjaśnienie

Gra sprawdza twoje ruchy z dokładnością do pojedynczej klatki obrazu, a ty działasz oczami, refleksem i kciukiem. Między tym, co zamierzasz, a tym, co gra rejestruje, zawsze jest szczelina. Jeśli gra rozstrzygnie każdą wątpliwość przeciwko tobie, odbierzesz to jako oszustwo, nawet gdy według kodu wszystko było w porządku. Projektanci odpowiadają na to **ukrytymi mechanikami**, które celowo naginają reguły.

Najsłynniejsza z nich to **coyote time**. Przez kilka klatek po zejściu z krawędzi skok nadal działa. W „Celeste” takich klatek jest pięć, czyli około 1/12 sekundy. Bez tego gracze wciąż „spadaliby, choć przecież wcisnęli skok”.

Jej lustrzanym odbiciem jest **buforowanie wejścia** (jump buffering). Gdy naciśniesz skok tuż przed lądowaniem, gra zapamięta to polecenie i wykona skok dokładnie w klatce, w której dotkniesz ziemi.

Podobne triki dotyczą emocji, a nie tylko zręczności:
- W Assassin's Creed i Doomie ostatni fragment paska zdrowia jest wart więcej punktów niż reszta. Dlatego tak często „przeżywasz na włosku”.
- Ken Levine, twórca BioShocka, napisał, że w założeniu pierwszy strzał przeciwnika miał zawsze chybiać. Atak z zaskoczenia daje wtedy dreszcz, ale też czas na reakcję.

Te przykłady zebrała projektantka Jennifer Scheurle. Zapytała na Twitterze innych twórców o ukryte mechaniki budujące konkretne odczucia, a potem zrobiła z odpowiedzi wykład na Game Developers Conference zatytułowany „Dobry projekt gry jest jak sztuczka magiczna”.

Najważniejszy wniosek: gra nie musi być sprawiedliwa w obliczeniach, tylko w odczuciu. Liczy się to, co gracz uważa za uczciwe. Jest jedno ryzyko: gdy gracze odkryją sztuczkę, mogą poczuć się oszukani, tak jak widz, który zobaczył, gdzie iluzjonista schował kartę.

## Ekspert

Maddy Thorson opisała zestaw „mechanik wybaczania” z „Celeste”, zaznaczając, że studio raczej ich nie wymyśliło. W zestawie są: coyote time, buforowanie skoku, o połowę słabsza grawitacja na szczycie skoku przy przytrzymanym przycisku (więcej czasu na celowanie lądowaniem) oraz **korekcja narożników**. Ta ostatnia działa tak, że gdy zahaczysz głową lub dashem o róg, gra przesuwa postać o kilka pikseli, zamiast ją zatrzymać. Według wiki społeczności coyote time w „Celeste” trwa 5 klatek, a bufor wejścia 4 klatki. Okna te dobiera się względem typowego czasu reakcji i opóźnień sprzętu (telewizor, kontroler), które potrafią dodać kilkadziesiąt milisekund. W przypadku BioShocka projektant SI zaznaczył, że w praktyce reguła „pierwszy strzał pudłuje” była bardziej złożona, niż opisał to Levine. To dobry przykład, że anegdoty twórców warto traktować ostrożnie.

## Głębiej

Te same zasady działają poza grami. Interfejsy dotykowe mają **powiększone niewidzialne strefy kliknięcia** wokół małych przycisków, a klawiatury w telefonach po cichu poprawiają literówki według tego, co prawdopodobnie chciałeś(-aś) wpisać. To ta sama filozofia: system zgaduje intencję, zamiast karać za nieprecyzyjne wykonanie.

W filmie podobną rolę pełni efekt Kuleszowa. Widz „widzi” emocję, której na ekranie nie ma, bo dopowiada ją montaż. W grach dopowiada ją kod.

Pozostaje otwarte pytanie etyczne. Gdzie kończy się życzliwe „game feel”, a zaczyna manipulacja? Te same narzędzia, czyli ukryte prawdopodobieństwa i dostosowywanie trudności, wykorzystują mechanizmy monetyzacji, by podtrzymać złudzenie „prawie wygranej”. Różnica polega na tym, czy sztuczka służy przyjemności gracza, czy cudzemu portfelowi.

Jeśli piszesz własną grę: dodaj kilka klatek coyote time i bufora skoku. Mało kto zauważy różnicę, za to wielu poczuje, że sterowanie jest wreszcie „responsywne”.
