Wskaźniki (ang. pointers) to nic innego jak zmienne zawierające adresy w pamięci. Adresy zapisywane są w systemie szesnastkowym ze względu na bardzo duże wartości.

Przykładowo:

    //mamy zmienna x typu int
    int x = 6;
    //zeby zobaczyc jaki ma adres w pamieci zadeklarujemy wskaznik na zmienna typu calkowitego na_x:
    int* na_x; //do przypisania adresu zmiennej x uzyjemy &:
    na_x = &x; 
    /*mozna tez w jednej linijce: 
    int* na_x = &x; //czyli pod wskaznik na_x przypisz wartosc adresu w pamieci zmiennej x
    */
    //Wypiszmy wartosci:
    printf("Wartosc x: %d\n", x);
    printf("Wartosc pod adresem pamieci: %d\n", *na_x); //gwiazdka jest wazna
    printf("Adres w pamieci: %p\n", na_x);
    printf("Adres wskaznika %p\n", &na_x);

Jak opakujemy to w funkcję to dostaniemy coś w tym rodzaju (oczywiście adresy w pamięci mogą być inne):

    Wartosc x: 6
    Wartosc pod adresem pamieci: 6
    Adres w pamieci: 0x7ffc101398bc
    Adres wskaznika 0x7ffc101398c0

Wyjaśnienie:

`printf("Wartosc x: %d\n", x)` - po prostu wartość `x`

`printf("Wartosc pod adresem pamieci: %d\n", *na_x)` - to należy czytać jako wypisz liczbę całkowitą (`%d`) o wartości wskazanej przez wskaźnik `na_x` (`*na_x`). 
Gdyby nie było gwiazdki, czyli `("%d\n", na_x)` to znaczyłoby: wypisz wartość całkowitą (system dziesiętny)(`%d`) we wskaźniku `na_x`. **Podana wartość będzie błędna**!

`printf("Adres w pamieci: %p\n", na_x)` - wypisz adres (system szesnastkowy) we wskaźniku `na_x`

`printf("Adres wskaznika %p\n", &na_x)` - wypisz adres (`&`) wskaźnika `na_x`


***


Proste? Proste. A przynajmniej nietrudne. Pora zacząć wykorzystywać wskaźniki.
