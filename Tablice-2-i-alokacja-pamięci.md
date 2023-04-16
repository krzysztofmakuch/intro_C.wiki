Dotychczas zajmowaliśmy się tablicami statycznymi o z góry zadanej wielkości `int A[4] = {1,2,3,4}`. Teraz wprowadzimy dwa dodatkowe sposoby tworzenia tablic:
1. VLA - variable length array
1. Tablice z dynamicznie alokowaną pamięcią

### VLA
Możliwe, że niektórzy z Was nieswiadomie użyli już tablic w ten sposób. VLA to nic innego jak tablica zainicjalizowana następująco:

    int len = 5;
    char arr[len] = {};

VLA jest podobne tablicy statycznej. Długość podana jest zmienną, ale nadal - sama tablica ma wielkość zadaną przez ilość elementów. Ten typ tablic został wprowadzony w standardzie... nie pamiętam którym, ale w starszych kompilatorach go nie ma.

### Tablice dynamicznie alokowane
Jak już wiemy tablica to po prostu pewna przestrzeń w pamięci zarezerwowana na kolejne zmienne. Dlatego tablicę możemy zadeklarować bezpośrednio podając wskaźnik na określone miejsce i zajętość pamięci, za pomocą funkcji `malloc` lub `calloc` z biblioteki `<stdlib.h>`. 

    int max = 11;
    int *Arr = (int *)malloc(max * sizeof(int)); //bierze 1 argument - wielkosc tablicy
    for(int i = 0; i <max; ++i)
    {
        printf("%d\n", Arr[i]);
    }

    int max = 11;
    int *Arr = (int *)calloc(max, sizeof(int) ); //bierze dwa argumenty - ilosc elementow i rozmiar 1 elementu
    for(int i = 0; i <max; ++i)
    {
        printf("%d\n", Arr[i]);
    }
-------
W budowie

https://stackoverflow.com/questions/63825293/why-do-we-use-malloc-or-calloc-when-we-have-a-simpler-code-in-c

realloc

free
-------