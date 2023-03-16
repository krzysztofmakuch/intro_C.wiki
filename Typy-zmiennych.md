# Wpierw teoria
Zmienne zapisywane są w pamięci komputera. Zależnie od typu oraz maszyny na której kompilujecie kod mogą zajmować różną ilość pamięci i mieć różny zakres. Wielkość pamięci podajemy w Bitach lub bajtach, gdzie:
1 B = 8 b 
Dane w komputerze zapisywane są w systemie dwójkowym, tzn. coś jest albo nie ma - 1 albo 0. Dlatego jeżeli zmienna zajmuje 8b to można mieć 2^8=256 kombinacji. Czyli za pomocą 8 bitów (1 Bajta) można zapisać 256 różnych wartości. Poniżej zebrałem podstawowe typy zmiennych wraz z minimalną ilością pamięci zajmowaną przez nie.

## int 2B lub 4B printf/scanf: %d
Liczba całkowita. Wariacjami są `short` `long` `long long` o innych zakresach.

## float 4B printf/scanf: %f
Liczby zmiennoprzecinkowe. 6 miejsc po przecinku. Wariacje:
### double 8B
15 miejsc po przecinku.
### long double 10B
19 miejsc po przecinku!
 

## char 1B
Zmienna typu znakowego. W C nie ma 'słów', tylko pojedyncze znaki. Zmienna typu znakowego tak na prawdę jest int-em reprezentującym pewien kod ASCI.

## void
Specjalny typ zmiennych. Oznacza tyle, że nie ma wartości. Używany przy deklaracji funkcji i tablic - o czym w dalszej części kursu.

# Rzutowanie typów zmiennych (type conversion, type casting)
Jak widzicie w C mamy sporo typów zmiennych, które w zasadzie sprowadzają się do liczb. Nie powinno być zaskoczeniem, że możemy je między sobą zamieniać. Są dwa sposoby rzutowania:

### Implicit type casting - czyli niejawne
    float x = 5.6;
    int a = x;

### Explicit type casting - czyli jawne
    float x = 5.6;
    int a = (int)x + 3;

Przykłady mówią same za siebie. Należy pamiętać, że rzutując zmienne możemy tracić dane. Np. w/w przy zamianie float na int dochodzi do pewnego zaokrąglenia. Oczywiście nie każdy typ zmiennych można rzutować - np. `char` ma swoją reprezentację w `int`, ale nie we `float`.
Więcej na temat konwersji typów np. tutaj:
https://www.geeksforgeeks.org/type-conversion-c/

# Arytmetyka, a typy zmiennych
Jeżeli to możliwe to staramy się unikać działań na liczbach zmiennoprzecinkowych ponieważ są one przedstawiane w systemie dwójkowym, co może (ale nie musi) (ale jednak może) skutkować błędami w zaokrągleniach. 

Krótkie wyjaśnienie:
https://stackoverflow.com/questions/28512650/strange-output-when-using-float-instead-of-double

Długie (na prawdę długie) wyjaśnienie:
https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html