Wróćmy na chwilę do kodu z rozdziału o dynamicznej alokacji pamięci. Poszerzymy go nieco o wypisywanie tego co wprowadzimy do scanf.


    #include  <stdio.h>
    #include <stdlib.h>
    
    
    int main(void)
    {
        int str_len = 15;
        char* word = (char*)malloc((str_len+1)*sizeof(char));  //str_len+1 bo powinno byc miejsce na znak konca linii \0
        
        printf("What's your name?\n");
        scanf("%s",word); //tutaj kryje sie pulapka zwiazana ze stosowaniem scanf
        //prawidlowo powinno byc scanf("%15s",str)
        
        //trudniej:
        printf("Hello ");
        for(int i =0; i<str_len; ++i)
        {
            printf("%c",word[i]);
        }
        printf("\n");
        
        //lub prosciej
        printf("Hello %s\n", word);
        

        //fragment do odkomentowania - patrz tekst ponizej
        /*
        int new_len = 30;
        word = (char*)realloc(word, (new_len+1)*sizeof(char));
        */
        
        //zeby zwolnic miejsce w pamieci - ale nie wyczyscic - dealokujemy:
        free(word);


       
        return 0;
    }

Najpierw zauważmy, że `scanf `przeczyta to co wpiszemy, ale tylko do pierwszej spacji. Czyli jeżeli wpiszemy `nie lubie programowania` to `scanf `przyjmie jedynie słowo `nie`.

Wpiszcie:
- `abrakadabra `- string o długości 11 znaków
- `abrakadabrahokuspokusczarymary `- string o długości 30 znaków

Pętla rzecz jasna urywa słowo po 15 znakach. Niezależnie co wpiszemy `printf `dla stringa wypisuje całe słowo. Zaraz - ale przecież zadeklarowaliśmy długość tablicy charów na 15...? Żeby było ciekawie odkomentujcie kod z `realloc` i spróbujcie podać za długiego stringa.

Wniosek jest prosty - `scanf `potrafi wczytać za długiego stringa, zapisując miejsce w pamięci, którego nie powinien ruszać. Wykracza to poza ramy tego kursu, ale należy o tym pamiętać.


