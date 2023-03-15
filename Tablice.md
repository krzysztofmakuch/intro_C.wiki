Do tej pory pracowaliście z prostymi typami danych. Teraz spróbujemy je zorganizować w tablice - `array`. 


Tablice w C zawierają tylko jeden typ zmiennych. Najprościej zadeklarować je w taki sposób:
int array[] = {1, 4, 11, -8}
Powyżej zadeklarowano jednowymiarową tablicę liczb całkowitych o stałej długości 4 elementów - **tablice w C mimo pozornego podobieństwa nie odpowiadają typowi `list` z Pythona!**.

Żeby wyciągnąć jakiś element z tablicy wołamy na niego numerem - przy czym numerację zaczynamy od 0. Np. `printf("%d", array[1])` zwróci 4.
