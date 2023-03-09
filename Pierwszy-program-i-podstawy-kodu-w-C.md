# Hello World!
Najprostszy kod jaki można napisać w C wygląda mniej więcej tak:

    int main(void) 
    {return 0;}

Taki kod nie zrobi w zasadzie nic:
1. Mamy zdefiniowaną funkcję `main` która zwraca coś typu `int` i nie przyjmuje żadnych argumentów bo `void`.
1. Poniżej deklaracji funkcji, w nawiasach klamrowych `{}` znajduje się ciało funkcji - w tym wypadku `return 0` czyli zwróć liczbę 0. Kluczowy jest `;` kończący polecenie o czym niżej.

Żeby napisać kod, który cokolwiek robi potrzebne będą jakieś podstawowe instrukcje. Do tego użyjemy biblioteki `stdio.h` - **ST**an**D**ard **I**nput **O**utput. Taką bibliotekę znajdziecie zaimportowaną na początku każdego kodu w C:

    #include <stdio.h>
    
    int main(void)
    {return 0;}

Dzięki bibliotece standardowej możemy np. wypisać coś na ekran:

    #include <stdio.h>
    
    int main(void)
    {
            printf("Hello there!");
            return 0;
    }

# Organizacja kodu w C
## Funkcja main
Każdy program w C **musi** mieć funkcję, która nazywa się `main` i zwraca liczbę całkowitą `int`. Funkcja `main` to funkcja specjalna, Wasza pierwsza którą program wykona podczas uruchamiania. Po wykonaniu funkcja `main` zawsze zwróci jakąś liczbę dlatego można pominąć `return` na końcu funkcji `main` - **tylko** na końcu funkcji main. Na Unixach jeżeli funkcja wykonała się poprawnie to zwraca 0, jeżeli nie to -1.

Istnieje kilka sposobów pisania funkcji `main`:
### Poprawne funkcje main
1. `main` zwraca typ całkowity i przyjmuje nic.

        int main(void)
        {}

1. `main` zwraca typ całkowity i przyjmuje nic, standard C11 i wyższy - dlatego unikamy takiej składni

        int main()
        {}

1. `main` zwraca typ całkowity i przyjmuje jakieś argumenty (rozwinięcie w dalszej części kursu)

        int main(int argc, char *argv[]) 
        {}
    

### Niepoprawne funkcje main
1. `main` zwraca nic i przyjmuje nic - w niektórych kompilatorach to zadziała, zachowanie trudne do przewidzenia niezgodne ze standardem

        void main()
        {}

1. `main` zwraca nie wiadomo co i nie/przyjmuje coś - to zadziała w C89, ale obecnie nie powinno

        main()
        {}

## Średnik `;`
Jak widzieliśmy punkt wyżej każda linia/polecenie musi w C kończyć się średnikiem. Jeżeli ktoś programuje w Pythonie to wie, że koniec linii oznacza tam koniec polecenia - w C tą właśnie rolę pełni średnik. Absolutnie możliwe jest napisanie całego programu w C w jednej linijce, jednak program taki byłby kompletnie nieczytelny. O dobrych praktykach programowania piszę w osobnym rozdziale.
## Bloki wykonawcze
Jak widzimy blok wykonawczy w C musi być zorganizowany w nawiasie klamrowym `{}`. To będzie dotyczyło nie tylko ciała funkcji, ale też np. warunków i pętli. Tutaj znowu przez analogię - w języku Python tą samą funkcję pełnią wcięcia. Jak ustaliliśmy punkt wyżej **wcięcia w C nie mają żadnego znaczenie dla kompilatora** i olbrzymie dla czytelności kodu.