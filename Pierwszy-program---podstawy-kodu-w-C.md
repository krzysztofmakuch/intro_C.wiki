Najprostszy kod jaki można napisać w C wygląda mniej więcej tak:

    int main(void) 
    {return 0}

Taki kod nie zrobi w zasadzie nic:
1. Mamy tutaj zdefiniowaną funkcję `main` która zwraca coś typu `int` i nie przyjmuje żadnych argumentów bo `void`. 
1. Poniżej deklaracji funkcji, w nawiasach klamrowych `{}` znajduje się ciało funkcji - w tym wypadku `return 0` czyli zwróć liczbę 0.


    #include <stdio.h>
    
    int main(void)
    {
            int age = 0;
            printf("how old are you? ");
            scanf("%d", &age);
            printf("you are %d\n", age);
    }
