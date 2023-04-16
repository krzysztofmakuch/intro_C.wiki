# Warunki `if` `else if` `else`
Warunek `if`/`else if`/`else` wygląda podobnie jak fukcja. To co ma się stać po pozytywnym zweryfikowaniu warunku znajduje się w klamrach. oczywiście spacje i entery nie mają znaczenia poza czytelnością kodu.

    if (a%2 == 0 & a != 0) 
        { printf("parzysta!\n"); }
    else if (a == 0)
        { printf("zero"); }
    else 
        { printf("nieparzysta\n"); };
    return 0;


# Pętle
W C mamy 3 rodzaje pętli wymienione poniżej. Proszę zauważyć, że w każdej z pętli wykorzystuję iterator. Iterator można powiększać np. przez podstawienie liczby o 1 większej `i = i+1`, albo zapisując skrótowo `++i`. Istnieje też iterator i++, --i oraz i--. Kolejność plusów/minusów ma znaczenie - niżej wyjaśniam różnice, warto je zrozumieć żeby nie zdziwić się dlaczego nasz kod nie działa.


## while
Pętla 'Gdy' - gdy warunek jest spełniony wykonaj to co w klamrach. Najpierw sprawdza warunek, potem wykonuje.

    int iter = 0;
    while(iter <= 5)
    {
        printf("%d", iter);
        iter = iter + 1;
    }

## do while
Pętla 'Wykonaj gdy' -  wykonaj to co w nawiasach gdy warunek jest spełniony. Odwrotnie niż pętla `while`: najpierw wykonuje, potem sprawdza warunek. Mało popularna.
    
    int iter = 0;
    do
    {
        printf("%d", iter);
        iter ++;
    }
    while(iter <= 9);

## for
Pętla o strukturze: for( `zaczynając od`; `dopóki prawda`; `zmieniając iterator`) {wykonaj}. Jak w przykładzie poniżej można (ale nie trzeba) w pętli zainicjować wartość początkową.

    for(int i = 0; i <= 5; i++)
    {
        printf("%d\n", i);
    }

    
## Iteratory i operatory inkrementacji
`++i` to operator pre-inkrementacji - czyli 1 najpierw jest dodawana i zwiększa `i`, a potem wartość wyrażenia jest zwracana. `i++` to operator post-inkrementacji - czyli najpierw jest zwracana wartość `i`, a potem dopiero dodawane jest 1 do wartości `i`. Opis jest zawikłany, proszę spojrzeć w tabelę poniżej.

| początkowe int i = 0 | i | j |
|------|---|---|
| j = i++| 1 | 0 |
| j = ++i| 1 | 1 |

Teraz proszę pomyśleć o tym w kontekście pętli `for`. To `for(i=0, i<4, i = i+1)` jest równoważne temu `for(i=0, i<4, i = ++i)`. Co więcej oba są równoważne temu `for(i=0, i<4, ++i)` oraz temu `for(i=0, i<4, i++)`.

Ale `for(i=0, i<4, i = ++i)` zawiesi pętlę w nieskończoność, bo za `i` podstawiamy cały czas tą samą wartość przed zmianą - a więc wartość `i = 0` i nie ulega zmianie mimo zastosowania operatora (tabela).

`--i` oraz `i--` działają analogicznie, ale zmniejszają wartość iteratora o 1.
