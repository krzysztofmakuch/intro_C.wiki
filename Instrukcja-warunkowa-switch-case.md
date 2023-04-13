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
    }

Jak widać switch case case ... default to instrukcja wyboru. Tutaj wybieramy operator wczytany pod zmienną `add`. Jeżeli operator nie zostanie znaleziony w dostępnych "opcjach" to uruchomi się domyślny `default`. `switch` działa trochę jak pętla idąca po kolejnych przypadkach - dlatego każdy `case` powinien być zakończony `break` gwarantującym przerwanie sprawdzania warunków w `switch`. Jeżeli nie ma `break` to sprawdzanie pójdzie dalej - np. do `default`. 