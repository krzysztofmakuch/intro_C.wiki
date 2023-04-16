Do tej pory pracowaliście z prostymi typami danych. Teraz spróbujemy je zorganizować w tablice - `array[]`. 


Tablice w C zawierają tylko jeden typ zmiennych. Najprościej zadeklarować je w taki sposób:

    int array[] = {1, 4, 11, -8}

Powyżej zadeklarowano jednowymiarową tablicę liczb całkowitych o stałej długości 4 elementów - **tablice w C mimo pozornego podobieństwa nie odpowiadają typowi `list` z Pythona!**.

Żeby wyciągnąć jakiś element z tablicy wołamy na niego numerem - przy czym numerację zaczynamy od 0. Np. 
* `printf("%d", array[0])` zwróci 1
* `printf("%d", array[1])` zwróci 4
* itd. do `array[3]`

Można też utworzyć tablicę o określonej wielkości, ale bez początkowych wartości:

`float arr[5]; `

Tablica `float`-ów o wielkości 5 elementów. Teoretycznie taka tablica powinna być wypełniona zerami. W praktyce czasami mogą pojawić się losowe liczby, które akurat były w pamięci. Dlatego warto samemu zadbać o wartości początkowe np. tak:

`float arr[5] = {0} `

## Tablica jako wskaźnik
Znamy już 3 sposoby prostej inicjalizacji tablic. Ale sama tablica nie jest typem zmiennej, a jedynie zbiera zmienne, ułożone w pamięci jedna po drugiej. Wołając na tablicę tak na prawdę wołamy na adres pierwszego elementu w pamięci. Dzięki temu, że w tablicy jest tylko jeden typ zmiennych to `arr[3]` typu `int` (załózmy, że int ma 2B wielkości) zawsze wskaże na adres pierwszego elementu + 3*2B.

<img src="https://github.com/krzysztofmakuch/intro_C/blob/master/wskaznik%2Btablica.png" width="600" height="450" >
  
Adresy w pamięci opisane są przez tzw. wskaźniki, które w kodzie C oznaczone są gwiazdkami `*` . Więcej o nich dowiecie się w dalszej części kursu, na razie warto zapamiętać, że pierwszy element tablicy to wskaźnik na tablicę. Dlatego tablicę można zapisać zamiast nawiasami to w taki sposób:

`int* arr = {2,1,5}`

lub

`int * arr = {2,1,5}`

`int *arr = {2,1,5}`

Pozycja gwiazdki nie ma znaczenia, kompilator rozumie, że chodzi o wskaźnik. Ograniczenie jest tutaj oczywiste - nie można utworzyć np. 3-elementowej tablicy wypełnionej zerami. Niemniej jest to bardzo ważne, ponieważ tablice można tworzyć jeszcze w inny, bardziej przydatny sposób.



