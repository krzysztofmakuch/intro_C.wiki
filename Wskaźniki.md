Wskaźniki (ang. pointers) to nic innego jak zmienne zawierające adresy w pamięci. Przykładowo:

    //mamy zmienna x typu int
    int x = 6;
    //zeby zobaczyc jaki ma adres w pamieci zadeklarujemy wskaznik na zmienna typu calkowitego na_x:
    int* na_x; //do przypisania adresu zmiennej x uzyjemy &:
    na_x = &x; //mozna tez po prostu int* na_x = &x;
    //Wypiszmy wartosci:
    printf("Wartosc x: %d\n", x);
    printf("Wartosc pod adresem pamieci: %d\n", na_x);
    printf("Adres w pamieci: %p\n", na_x);
    printf("Adres wskaznika %p\n", &na_x);
