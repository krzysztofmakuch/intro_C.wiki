# Po co te funkcje?
Osoby, które pracowały w Pythonie przywykły, że kod można zapisać kompletnie bez funkcji - jako skrypty. W C oczywiście nie ma takiej możliwości, o czym dowiedzieliście się na samym początku - w rozdziale poświęconym funkcji main. Funkcje w programowaniu służą do:
* 'automatyzacji' powtarzających się zadań
* organizacji kodu w czytelne bloki
* łatwego debugowania - czyli znajdywania błędów w mniejszych kawałkach kodu, którego zachowanie łatwo przewidzieć

### Automatyzacja
Praktycznym przykładem są funkcje wbudowane, np `printf` - wielokrotnie w tekście chcecie wypisać jakieś dane. Inny przykład - w ćwiczeniach piszecie funkcję wypisującą wszystkie elementy tablicy o wielkości n, a następnie kilkukrotnie używacie tej funkcji do wypisywania tablic nieposortowanych  i posortowanych.

### Organizacja kodu
Powiedzmy, że mamy taki pseudokod:

    function bubble_sort:
        i_stop = 0
        while i_stop < len(array):
            i = 0
            while i < len(array)-i_stop:
                if array[i] < array[i+1]:
                    temporary = array[i]
                    array[i] = array[i+1]
                    array[i+1] = temporary
                i = i + 1
            i_stop = i_stop + 1

Powyższy pseudokod przedstawia naiwne sortowanie bąbelkowe jakiejś tablicy do kolejności rosnącej. Występują w nim aż 3 piętra: while, while, if, co czyni kod trudnym do zrozumienia. W rzeczywistości sortowanie bąbelkowe jest bardzo proste i polega na:
1. weź pierwszy i drugi element, porównaj - jeżeli pierwszy jest większy to zamień kolejnością.
1. powtórz dla drugiego i trzeciego, trzeciego i czwartego itd.
1. zauważmy, że po taki jednym przebiegu na końcu znajduje się element największy, więc nie ma potrzeby już sortować tego elementu
1. powtórz powyższe len(array)-1 razy żeby zagwarantować, że podmiana może zajść dla wszystkich elementów.

Żeby poprawić czytelność kod możemy podzielić na etapy takie jak w w/w punktach:

    bubble_sort(array):
        i_stop = 0
        while i_stop < len(array):
            max_last_ele(array, len_array - i_stop)
            i_stop = i_stop + 1

    max_last_ele(array, last_id):
        while i < last_id):
            swap(array, i])
            i = i+1

    swap(array, i):
        if array[i] < array[i+1]:
            temporary = array[i]
            array[i] = array[i+1]
            array[i+1] = temporary

Oczywiście tutaj mamy rozbity stosunkowo prosty kod. Żeby porównać tablicę przed i po sortowaniu przydałoby się ją wypisać. Nie ma funkcji wypisującej tablice - trzeba sobie samemu taką napisać. Tutaj musielibyśmy wypisać tablicę 2 razy, więc nie ma sensu pisanie kodu dwa razy - funkcja pozwala na powtórzenie tego zadania tyle razy ile trzeba.

### Łatwe debugowanie
Jeżeli pomylicie się np. w iteratorze, w kodzie wyżej może być trudno zidentyfikować który to iterator. Jeżeli macie gotowe funkcje to możecie sprawdzić działanie każdej z nich z osobna.