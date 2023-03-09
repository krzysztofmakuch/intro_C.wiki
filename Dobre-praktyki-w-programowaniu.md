## Dzielimy kod na funkcje!
Prostym przykładem funkcji wbudowanej, już zdefiniowanej w C jest `printf`, który wykorzystujecie do wypisywania tekstu na ekran. Tak samo Wy piszecie swoje funkcje, które robią coś powtarzającego się. Na przykład wiecie, że w kodzie 3 razy wykonacie mnożenie wszystkich liczb w tablicy. Nie ma sensu pisać 3 razy ten sam kod do mnożenia - piszecie funkcję jedne raz i używacie jej za każdym razem jak mnożycie.

Dodatkowo kod napisany w postaci funkcji łatwiej jest debugować - znajdywać błędy - oraz modyfikować swój kod. Mały kawałek kodu będzie zachowywał się w sposób przewidywalny.

## Zmienne i funkcje nazywamy tak żeby od razu było wiadomo co robią.

| | Źle | Dobrze |
| --- | --- | --- |
| funkcja: | `int f(): {}` | `int matrix_add(): {}` |
| zmienna: | `int a` | `int suma` |

Wyjątkiem są np. oczywiste iteratory. Zwyczajowo jeżeli zmienna nazywa się `i`,`j`, `k` to programista spodziewa się, ze będzie to iterator

## W nazwach zmiennych i funkcji używamy jeżyka angielskiego
Jeżeli napiszecie po polsku to programista patrząc w Wasz kod od razu powie, że jest źle. Po polsku mogą być komentarze - jak już muszą. Ale też nie jest to zalecane.

## Absolutnie zawsze korzystamy z komentarzy do objaśnienia funkcji, bloków które mają jakąkolwiek szansą być niejasne itd

Komentarze znajdują się albo wewnątrz `/* ... */` albo po `//`

    float fun_example(void):
    /* to jest przykladowy komentarz
    znajduje sie w wielu linijkach i jest po polsku
    ale NIE MA polskich znakow!!! */
        {
        //tutaj jest jakis blok kodu - komentarz 1 linijkowy
        return -3.5;
        }

## Mimo, że w C kompilator tego nie wymaga to robimy wcięcia - przykładem jest kod wyżej z komentarzami



