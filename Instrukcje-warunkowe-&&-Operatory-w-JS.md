# Instrukcje warunkowe

Instrukcje warunkowe są podstawową konstrukcją prawie każdego języka programowania. Pozwalają one sterować naszym programem. Tak, to wy jesteście panem i władcą swojego kawałka kodu, korzystajcie z tej władzy mądrze. Hmm, czyli jak? Pisząc przemyślane instrukcje warunkowe.

## if

Magiczne słowo if, które bardzo często używane jest w rzeczywistości:

 > "jeśli będziesz miał same piątki w szkole, to będzie miał dobrą pracę"
- oczywiście z głównym naciskiem na przedmioty zawodowe ;). Jak takie zdanie wyglądało by w języku java script? A no tak:

```js
var mojaSrednia = 5;

if(mojaSrednia >= 5){
   alert('Super, masz świetną pracę!');
} else {
   alert('Dla nierobów nie mamy pracy, do roboty leniu!'
}

```

Po słowie kluczowym if (tak, tak, już powinniście wiedzieć co to znaczy słowo kluczowe, a jeśli nie, zobaczcie 
[https://pl.wikipedia.org/wiki/S%C5%82owo_kluczowe_(informatyka)](tutaj)) występuje warunek. Ale jak napisać dobry warunek? Hmm, potrzebujemy do tego operatorów. Tak, tak, znacie je z matematyki (nie uciekniecie przed nią, matematyka jest wszędzie :). W równaniu 2+3=5, "+" oraz "=" to właśnie operatory.

Na wielu stronach znajdziecie tabelki z operatorami. Ooo, np. [tutaj](http://kursjs.pl/kurs/super-podstawy/operatory.php), więc nie będę pokazywał, że potrafię korzystać z kombinacji klawiszy CTR+C i CTR+V- a po trafię, wierzcie mi). Przedstawię tylko listę operatorów, które ze swojego doświadczenia używam najczęściej (w kontekście instrukcji warunkowych- następne będziemy poznawać sukcesywnie).

## Operatory

### Porównania

```js

if(5 == 5){
  alert('Te liczby są równie, wysil się bardziej');
}

if(5 <= 6){
  alert('Tak mądralo, 6 jest mniejsze bądź równe 5');
}

if(5 < 5){
  alert('5 jest mniejsze bądź równe 5');
}

if(6 > 5){
  alert('Zgadzam się, 6 jest większe od pięciu');
}

if(5 >= 5){
  alert('5 jest większe bądź równe 5');
}

```





## Zadania
* 