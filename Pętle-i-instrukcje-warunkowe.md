# Warunki if else if else
Warunek `if`/`else if`/`else` wygląda podobnie jak fukcja. To co ma się stać po pozytywnym zweryfikowaniu warunku znajduje się w klamrach. oczywiście spacje i entery nie mają znaczenia poza czytelnością kodu.

    if (a%2 == 0 & a != 0) 
        { printf("parzysta!\n"); }
    else if (a == 0)
        { printf("zero"); }
    else 
        { printf("nieparzysta\n"); };
    return 0;


# Pętle
W C mamy 3 rodzaje pętli wymienione poniżej. Proszę zauważyć, że w każdej z pętli wykorzystuję iterator. Iterator można powiększać np. przez podstawienie liczby o 1 większej `i = i+1`, albo zapisując skrótowo `i++`. Istnieje też iterator i--, ++i oraz --i. Niżej wyjaśniam różnice.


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
    
## Iteratory

---------
| j = i++| j
--------
| j = ++i|
