Dotychczas zajmowaliśmy się tablicami statycznymi o z góry zadanej wielkości `int A[4] = {1,2,3,4}`. Teraz wprowadzimy dwa dodatkowe sposoby tworzenia tablic:
1. VLA - variable length array
1. Tablice z dynamicznie alokowaną pamięcią

### VLA
Możliwe, że niektórzy z Was nieświadomie użyli już tablic w ten sposób. VLA to nic innego jak tablica zainicjalizowana następująco:

    int len = 5;
    char arr[len] = {};

VLA jest podobne do tablicy statycznej. Długość podana jest zmienną, ale nadal - sama tablica ma wielkość zadaną przez ilość elementów. Ten typ tablic został wprowadzony w standardzie... nie pamiętam którym, ale w starszych kompilatorach go nie ma.

### Tablice dynamicznie alokowane
Jak już wiemy tablica to po prostu pewna przestrzeń w pamięci zarezerwowana na kolejne zmienne. Dlatego tablicę możemy zadeklarować bezpośrednio podając wskaźnik na określone miejsce i zajętość pamięci, za pomocą funkcji `malloc` lub `calloc` z biblioteki `<stdlib.h>`. 

    int max = 11;
    int* Arr = (int*)malloc(max * sizeof(int)); //bierze 1 argument - wielkosc tablicy
    for(int i = 0; i <max; ++i)
    {
        printf("%d\n", Arr[i]);
    }

    int max = 11;
    int*Arr = (int*)calloc(max, sizeof(int) ); //bierze dwa argumenty - ilosc elementow i rozmiar 1 elementu
    for(int i = 0; i <max; ++i)
    {
        printf("%d\n", Arr[i]);
    }

Nie będę tutaj pochylał się nad wyższością dynamicznej alokacji nad VLA. Zainteresowanych odsyłam do dyskusji na stacku:
https://stackoverflow.com/questions/63825293/why-do-we-use-malloc-or-calloc-when-we-have-a-simpler-code-in-c

### realloc
Powiedzmy, że mamy kod jak poniżej. Na początku na imię przewidzieliśmy 15 pozycji. Z jakiegoś powodu chcielibyśmy jednak aby program w czasie pracy zwiększył maksymalną długość imion do 30 znaków. Użyjemy do tego funkcji realloc, która pozwala na zmianę wielkości tablicy alokowanej dynamicznie.


    #include  <stdio.h>
    #include <stdlib.h>
    
    
    int main(void)
    {
        int str_len = 15;
        char* word = (char*)malloc((str_len+1)*sizeof(char));  //str_len+1 bo powinno byc miejsce na znak konca lini \0
        
        //Gdybysmy teraz chcieli wczytaj jakis tekst do naszej tablicy charow to mozemy:
        /*
        printf("What's your name?\n");
        scanf("%s",word); 
        
        //zeby zwiekszyc ilosc pamieci przypisanej dla zmiennej str:
        int new_len = 30;
        word = (char*)realloc(word, (new_len+1)*sizeof(char));
        
        //zeby zwolnic miejsce w pamieci - ale nie wyczyscic - dealokujemy:
        free(word);
       
        return 0;
    }

W napisanym powyżej kodzie, konkretnie w `scanf `kryje się pułapka opisana w następnym rozdziale instrukcji. 

### free
C nie zwalnia automatycznie pamięci po wykorzystaniu. Do tego celu musimy sami zdealokować pamięć korzystając z funkcji free, użytej powyżej, na końcu programu. Jest to niezmiernie istotne, ponieważ jeżeli nie zwolnimy pamięci to w czasie działania programu, w pewnym momencie może nam jej zwyczajnie zabraknąć.


