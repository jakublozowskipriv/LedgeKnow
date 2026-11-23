---
id: czy-pi-zawiera-kazdy-ciag-cyfr
title: Czy w liczbie π jest twój numer telefonu? Matematyka nie wie
hook: Mówi się, że w nieskończonych cyfrach π ukryty jest każdy numer telefonu i każda książka. Problem w tym, że nikt nie umie nawet udowodnić, że siódemka pojawia się w π nieskończenie wiele razy.
category: matematyka
format: open-question
tags:
  - liczba pi
  - liczby normalne
  - nieskończoność
  - teoria liczb
  - otwarte problemy
confidence: mainstream
confidenceNote: Niemal wszyscy matematycy podejrzewają, że π jest liczbą normalną, i dane liczbowe to wspierają, ale dowodu nie ma. Nie wiadomo nawet, czy każda cyfra występuje w π nieskończenie wiele razy.
sources:
  - title: The Conversation – Why bother calculating pi to 62.8 trillion digits?
    url: https://theconversation.com/why-bother-calculating-pi-to-62-8-trillion-digits-its-both-useless-and-fascinating-166271
  - title: Normal numbers and normality measure (arXiv)
    url: https://arxiv.org/pdf/1302.1919
  - title: Wikipedia – Six nines in pi
    url: https://en.wikipedia.org/wiki/Six_nines_in_pi
related:
  - prawo-benforda
  - problem-collatza
  - paradoks-dnia-urodzin
quiz:
  question: Dlaczego z faktu, że π ma nieskończenie wiele cyfr, które nigdy nie wpadają w cykl, NIE wynika, że zawiera ona każdy ciąg cyfr?
  options:
    - Bo nieskończony, niepowtarzający się ciąg może całkowicie omijać niektóre kombinacje – np. 0,1010010001… nie zawiera ani jednej dwójki
    - Bo komputery policzyły tylko skończenie wiele cyfr π, więc reszta jest nieznana z definicji
    - Bo π zapisana w systemie dwójkowym ma zupełnie inne cyfry niż w dziesiętnym
    - Bo udowodniono już, że w π brakuje niektórych krótkich ciągów cyfr
  answer: 0
  explanation: Niewymierność gwarantuje tylko brak cyklu, a nie „pełną różnorodność”. Aby π zawierała każdy ciąg, musiałaby być liczbą normalną, a tego nikt nie udowodnił. Nikt też nie wykazał, że czegoś w niej brakuje – po prostu nie wiemy.
recall:
  question: Czym jest liczba normalna i co wiemy o tym, czy π nią jest?
  answer: Liczba normalna to taka, w której każda cyfra pojawia się z częstością 1/10, każda para cyfr z częstością 1/100 itd., więc zawiera ona każdy skończony ciąg cyfr. Borel udowodnił, że prawie wszystkie liczby rzeczywiste są normalne, a niektóre umiemy wprost skonstruować (np. stałą Champernowne'a). O π, e i √2 tego nie wiemy. Biliony cyfr wyglądają losowo, ale to tylko poszlaka, nie dowód.
added: 2026-11-28
---

## Prosto

Liczba π ma nieskończenie wiele cyfr po przecinku i nigdy nie wpada w powtarzający się wzór. Wiele osób uważa, że w takim razie musi zawierać każdą możliwą kombinację cyfr, na przykład twoją datę urodzenia. To jednak nie wynika automatycznie. Matematycy przypuszczają, że tak jest, ale nikt jeszcze tego nie udowodnił.

## Wyjaśnienie

Popularny mem mówi, że skoro π ma nieskończenie wiele cyfr i nigdy się nie zapętla, to gdzieś w środku jest twój PESEL, numer telefonu i cały „Pan Tadeusz” zapisany liczbami. Brzmi logicznie, ale z samej nieskończoności to nie wynika.

Nieskończony i niepowtarzający się ciąg cyfr może być bardzo ubogi. Weź liczbę 0,1010010001… – jedynki przedzielone coraz dłuższymi ciągami zer. Nigdy nie wpada w cykl, więc jest niewymierna, a mimo to nie ma w niej ani jednej dwójki.

Żeby π zawierała „wszystko”, musiałaby być **liczbą normalną**. To liczba, w której każda cyfra zajmuje 1/10 miejsc, każda para cyfr 1/100, każda trójka 1/1000 i tak dalej. W takiej liczbie każdy skończony ciąg cyfr pojawia się, i to nieskończenie wiele razy.

**Co wiemy:**
- **Prawie wszystkie liczby są normalne.** Émile Borel udowodnił, że jeśli „na ślepo” wybierzesz liczbę rzeczywistą, to z prawdopodobieństwem 1 trafisz na normalną.
- Liczby normalne da się skonstruować. Przykładem jest **stała Champernowne'a** 0,123456789101112…, czyli sklejone po kolei liczby naturalne.
- Biliony policzonych cyfr π statystycznie wyglądają na losowe.

**Czego nie wiemy:** czy π jest normalna. Tego samego nie wiemy o e ani o √2. Co więcej, nikt nie umie nawet udowodnić, że w π każda cyfra od 0 do 9 występuje nieskończenie wiele razy. Teoretycznie od pewnego miejsca mogłyby się tam pojawiać same zera i jedynki.

Sytuacja jest dziwna: normalna jest prawie każda liczba, ale dla prawie żadnej „ważnej” liczby nie umiemy tego wykazać. Statystyka z bilionów cyfr to mocna poszlaka, ale nie dowód, bo nieskończoność może ukryć dowolną niespodziankę za ostatnią sprawdzoną cyfrą.

## Ekspert

Liczba x jest **normalna w bazie b**, gdy każdy blok k cyfr występuje w jej rozwinięciu z asymptotyczną częstością b⁻ᵏ. Jest **absolutnie normalna**, gdy spełnia ten warunek w każdej bazie. Borel (1909) wykazał, że zbiór liczb nienormalnych ma miarę Lebesgue'a zero. Jawne przykłady liczb normalnych podali Champernowne (1933), a później Copeland i Erdős (1946) – ich liczba powstaje ze sklejenia kolejnych liczb pierwszych: 0,2357111317… Wszystkie te konstrukcje są jednak „szyte na miarę”. Dla stałych zdefiniowanych w naturalny sposób (π, e, √2, ln 2) nie ma żadnego wyniku. Bailey i Crandall powiązali normalność π w bazie 2 z hipotezą o pewnych chaotycznych układach dynamicznych, wychodząc od wzoru BBP. To obiecujący trop, ale wciąż niedokończony. Normalność w bazie 10 nie pociąga za sobą normalności w bazie 2.

## Głębiej

Na 762. miejscu po przecinku π zaczyna się sześć dziewiątek z rzędu. To tak zwany **punkt Feynmana**: fizyk żartował, że chciałby nauczyć się π na pamięć dokładnie do tego miejsca, wyrecytować „999999” i dodać „i tak dalej”. W losowym ciągu taki układ pojawia się tak wcześnie z prawdopodobieństwem około 0,08%. Wygląda to podejrzanie, ale w nieskończonym ciągu takie przypadkowe zbiegi okoliczności muszą się zdarzać.

Idea liczby, która zawiera wszystko, przypomina „Bibliotekę Babel” Borgesa, czyli bibliotekę wszystkich możliwych książek. Wynika z niej ten sam haczyk: jeśli π zawiera twój życiorys, to zawiera też wszystkie jego fałszywe wersje. Bez wiedzy, gdzie szukać, taka „informacja” jest bezużyteczna, bo adres fragmentu byłby zwykle dłuższy niż sam fragment.

Carl Sagan w powieści „Kontakt” poszedł dalej. Wymyślił wiadomość od Stwórcy ukrytą głęboko w cyfrach π.
