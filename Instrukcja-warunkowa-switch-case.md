Instrukcja switch case może do pewnego stopnia zastąpić warunki if else. Załóżmy, ze wczytujemy dodawanie lub odejmowanie dwóch liczb za pomocą scanf w postaci `2 - 5` `2 + 5` `2 / 5` etc.
   
    scanf("%f %c %f", &x1, &add, &x2);
    switch(add)
    {
        case '+': 
        printf("wynik dodawania wynosi %f", x1+x2);
        break;
        
        case '-': 
        printf("wynik odejmowania wynosi %f", x1-x2);
        break;
        
        default: 
        printf("co to za dzialanie?");
        break;
    }