# Instrukcje warunkowe

Instrukcje warunkowe są podstawową konstrukcją prawie każdego języka programowania. Pozwalają one sterować naszym programem. Tak, to wy jesteście panem i władcą swojego kawałka kodu, korzystajcie z tej władzy mądrze. Hmm, czyli jak? Pisząc przemyślane instrukcje warunkowe.

## if

Magiczne słowo if, które bardzo często używane jest w rzeczywistości:

 > "jeśli będziesz miał same piątki w szkole, to będzie miał dobrą pracę"

oczywiście z głównym naciskiem na przedmioty zawodowe ;). Jak takie zdanie wyglądało by w języku java script? A no tak:

```js
var mojaSrednia = 5;

if(mojaSrednia >= 5){
   alert('Super, masz świetną pracę!');
} else {
   alert('Dla nierobów nie mamy pracy, do roboty leniu!'
}

```

Po słowie kluczowym if (tak, tak, już powinniście wiedzieć co to znaczy słowo kluczowe, a jeśli nie, zobaczcie 
[https://pl.wikipedia.org/wiki/S%C5%82owo_kluczowe_(informatyka)](tutaj)) występuje warunek (jeśli nie zostanie spełniony, uruchamiają się instrukcję zawarte bloku **else**. Ale jak napisać dobry warunek? Hmm, potrzebujemy do tego operatorów. Tak, tak, znacie je z matematyki (nie uciekniecie przed nią, matematyka jest wszędzie :) ). W równaniu 2+3=5, "+" oraz "=" to właśnie operatory.

Na wielu stronach znajdziecie tabelki z operatorami. Ooo, np. [tutaj](http://kursjs.pl/kurs/super-podstawy/operatory.php). Nie będę pokazywał, że potrafię korzystać z kombinacji klawiszy CTR+C i CTR+V- a potrafię, wierzcie mi). Przedstawię tylko listę operatorów, które ze swojego doświadczenia używam najczęściej (w kontekście instrukcji warunkowych- następne będziemy poznawać sukcesywnie).

## Operatory

Oprócz standardowych operatorów znanych z matematyki ("+","=","/","*"), mamy:

### Operatory porównania

```js

if(5 == 5){
  alert('Te liczby są równie, wysil się bardziej');
}

if(6 !== 5){
  alert('PRAWDA, 6 to nie 5, dlatego staraj się!');
}

if(5 <= 6){
  alert('Tak mądralo, 6 jest mniejsze bądź równe 5');
}

if(5 <= 5){
  alert('5 jest mniejsze bądź równe 5');
}

if(6 > 5){
  alert('Zgadzam się, 6 jest większe od pięciu');
}

if(5 >= 5){
  alert('5 jest większe bądź równe 5');
}

```

### Operatory logiczne

Tutaj zaczyna się prawdziwa zabawa, warunki logiczne pozwalają łączyć kilka warunków w jeden. Działa to wszystko na algebrze Boole`a ([dla ciekawych](https://pl.wikipedia.org/wiki/Algebra_Boole%E2%80%99a)). Wprowadza ważne słowa **i** (&&), **lub**(||) oraz zaprzeczenie jakiemuś warunkowi (!). 

### Operatory przypisania

Pamiętacie ostatnią lekcję? Tworzyliśmy na niej zmienne. Oprócz podstawowego operatora przypisania ("="), mamy jeszcze kilka ciekawych opcji:

```js
var suma = 5;
suma += 5;
```
Jaki liczba znajdzie się w zmiennej suma? Nie wiecie, naprawdę? To sprawdźcie sami. Otwieramy konsolę i patrzymy :) 

## else if

Poznaliśmy już dwie kosntrukcje (if..., if..else...). Czas na kolejną "else if". Umożliwia nam sprawdzenie kilku warunków (jeden po drugim- kolejność ma znaczenie!). Rozbudujmy nasz pierwszy warunek o inne możliwości:

```js
var mojaSrednia = 5;

if(mojaSrednia >= 5){
   alert('Super, masz świetną pracę!');
} else if(mojaSrednia > 4 && mojaSrednia < 5) {
   alert('No dobrze, przyjmiemy Cię na płatny staż!');
} {
   alert('Dla nierobów nie mamy pracy, do roboty leniu!'
}
```  

## zapis skrócony

Jak wiemy dobrze, ludzie są lenniwi (a w szczególności programiści :P). Czym krócej tym lepiej, dlatego powstała wersja skrócona instrukcji if...else.. 

```js
(wyrażenie) ? zwróć_jeżeli_wyrażenie_true : zwróć_jeżeli_wyrażenie_false
``` 

Czyli nasz pierwszy warunek wygląda tak:

```js
var mojaSrednia = 5;
var result = (mojaSrednia >= 5) ? 'Super, masz świetną pracę!') : 'Dla nierobów nie mamy pracy, do roboty leniu!'
``` 
Jak pewnie zauważyłeś, skrócona forma ma jedną wadę, może wykonywać tylko skrócone instrukcje (to nie błąd,specjalnie użyłem stwierdzenia typu "masło maślane)". Najczęściej służy do zwracania jakieś wartości i zapisywania jej do zmiennej (ale nie zawsze).

## Zadania
Wszystkie wartości początkowe (język, wiek ucznia...) wprowadzone są przez użytkownika przy pomocy okna prompt. (Pamiętaj aby użyć funkcji parseInt w przypadku operacji liczbowych). 

Wyświetlić wynik można przy pomocy funkcji alert(), console.log() lub document.write().

**Napisz program który:**
1. w zależności od języka ('en','pl','es'), wyświetli tekst przywitania w danych języku ('Hello', 'Witaj', 'Hola'). W przypadku nieprawidłowego języka, wyświetl tekst 'Nie znam twojego języka, jeszcze się uczę'.
2. tłumaczy polskie oceny na angielskie ('A', 'B', 'C', 'D', 'F'). Polska ocena którą chcemy przetłumaczyć znajduje się w zmiennej.
3. sprawdza, czy dany uczeń uczy się jeszcze w technikum, czy już nie. Użytkownik podaje swój wiek (przyjmijmy że uczeń technikum może mieć 16-20 lat)
4. sprawdza, czy podana liczba jest dodatnia, ujemna, czy równa zero
5. sprawdza, czy liczba zawarta w zmiennej jest parzysta
6. wyświetla największą liczbę wśród zbioru 3 liczb (przypisanych do zmiennych)
7. sprawdza czy podana data urodzenia jest prawidłowa, czyli czy rok jest pomiędzy 1920 a 2000, dzień pomiędzy 28 a 31, oraz czy miesiąc jest pomiędzy 1-12 (Wskazówka. Poproś użytkownika aby osobno podał rok, miesiąc, dzień). Oczywiście jest to bardzo uroszczony walidator, który stwierdzi, że 30 lutego to poprawna data :)
8. (instrukcja switch...case) pokazuje, czy dany dzień tygodnia jest dniem roboczym czy nie (oznacz dni tygodnia cyframi od 1 (poniedziałek) do 7 (niedziela)
9. (instrukcja switch...case) wyświetla uczniowi jego ocenę, w zależności od zdobytych procentów:
   * 90% - 100% - ocena bardzo dobra
   * 80% -89% - ocena dobra
   * 70 - 79% - ocena dostateczna
   * 60% - 69% - ocena dopuszczająca
   * 0% - 59% - ocena niedostateczna


